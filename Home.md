Welcome to the my wiki!
import os
import tarfile
import time
import fcntl
from datetime import datetime

class TarFileLock:
    def __init__(self, tar_path):
        self.tar_path = tar_path
        self.lock_file = tar_path + ".lock"
        self.lock_fd = None
    
    def acquire_lock(self):
        """Create a lock using fcntl to prevent multiple processes from accessing the same tar file."""
        if os.path.exists(self.lock_file):
            print(f"Lock already exists for {self.tar_path}, skipping...")
            return False
        
        self.lock_fd = open(self.lock_file, 'w')
        fcntl.flock(self.lock_fd, fcntl.LOCK_EX | fcntl.LOCK_NB)
        print(f"Lock acquired for {self.tar_path}")
        return True
    
    def release_lock(self):
        """Remove the lock file after processing."""
        if self.lock_fd:
            fcntl.flock(self.lock_fd, fcntl.LOCK_UN)
            self.lock_fd.close()
            os.remove(self.lock_file)
            print(f"Lock released for {self.tar_path}")

class TarFileProcessor:
    def __init__(self, tar_path, extract_dir):
        self.tar_path = tar_path
        self.extract_dir = extract_dir
    
    def is_tar_valid(self):
        """Check if the tar file is not empty and contains files."""
        if not tarfile.is_tarfile(self.tar_path):
            print(f"{self.tar_path} is not a valid tar.gz file.")
            return False
        
        with tarfile.open(self.tar_path, "r:gz") as tar:
            if len(tar.getnames()) == 0:
                print(f"{self.tar_path} is empty, skipping...")
                return False
        
        return True
    
    def extract_tar(self):
        """Extract the tar.gz file into a directory."""
        with tarfile.open(self.tar_path, "r:gz") as tar:
            tar.extractall(path=self.extract_dir)
        print(f"Extracted {self.tar_path} to {self.extract_dir}")
    
    def create_tar(self):
        """Recreate the tar.gz file from the extracted contents."""
        with tarfile.open(self.tar_path, "w:gz") as tar:
            tar.add(self.extract_dir, arcname=".")
        print(f"Recreated {self.tar_path} from {self.extract_dir}")

class MetadataWriter:
    def __init__(self, tar_path, server_name):
        self.tar_path = tar_path
        self.server_name = server_name
    
    def write_metadata(self):
        """Create a .list file with metadata about processing."""
        list_file = self.tar_path + ".list"
        with open(list_file, "w") as f:
            f.write(f"server: {self.server_name}\n")
            f.write(f"timestamp: {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}\n")
            f.write("status: processed\n")
        print(f"Metadata written to {list_file}")


b
import os
import subprocess
from util.lock import TarFileLock
from util.tar_processor import TarFileProcessor
from util.metadata import MetadataWriter

def process_tar_file(tar_path, extract_dir, server_name):
    """Orchestrates the process of locking, extracting, processing, re-tarring, and unlocking."""
    
    lock = TarFileLock(tar_path)
    processor = TarFileProcessor(tar_path, extract_dir)
    metadata = MetadataWriter(tar_path, server_name)
    
    if not processor.is_tar_valid():
        return
    
    if not lock.acquire_lock():
        return
    
    try:
        processor.extract_tar()
        
        # Call the processing script
        subprocess.run(["python", "processing.py", extract_dir], check=True)
        
        processor.create_tar()
        metadata.write_metadata()
    finally:
        lock.release_lock()

if __name__ == "__main__":
    TAR_PATH = "path/to/tarfile.tar.gz"
    EXTRACT_DIR = "path/to/extracted/files"
    SERVER_NAME = "Server1"
    
    process_tar_file(TAR_PATH, EXTRACT_DIR, SERVER_NAME)
