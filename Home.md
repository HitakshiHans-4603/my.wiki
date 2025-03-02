import os
import tarfile
from collections import OrderedDict

def fetch_headers_from_eml(eml_content, is_special_case):
    headers = OrderedDict()  # To preserve the order of headers
    lines = eml_content.splitlines()
    boundary = None
    in_headers = True
    header_count = {}

    for line in lines:
        if line.startswith('--') and boundary is None:
            boundary = line
            in_headers = False
            continue

        if in_headers:
            if ':' in line:
                key, value = line.split(':', 1)
                key = key.strip().lower()
                value = value.strip()

                # Handle duplicate headers by appending a suffix
                if key in header_count:
                    header_count[key] += 1
                    key = f"{key}_{header_count[key]}"
                else:
                    header_count[key] = 1

                # Special handling for tar files with "abcde" in their names
                if is_special_case and ',' in value:
                    # Split values at commas and handle them as separate headers
                    values = [v.strip() for v in value.split(',')]
                    for i, v in enumerate(values):
                        headers[f"{key}_{i + 1}"] = v
                else:
                    # Normal handling for non-"abcde" files
                    headers[key] = value
        else:
            if line.strip() == '':
                in_headers = True

    return headers

def process_tar_file(tar_path):
    # Check if the tar file name contains "abcde"
    is_special_case = 'abcde' in tar_path

    with tarfile.open(tar_path, 'r:*') as tar:
        for member in tar.getmembers():
            if member.isfile() and member.name.endswith('.eml'):
                eml_file = tar.extractfile(member)
                eml_content = eml_file.read().decode('utf-8')
                headers = fetch_headers_from_eml(eml_content, is_special_case)
                print(f"Headers from {member.name}:")
                for key, value in headers.items():
                    print(f"{key}: {value}")

def process_directory(directory):
    for root, _, files in os.walk(directory):
        for file in files:
            if file.endswith('.tar'):
                tar_path = os.path.join(root, file)
                process_tar_file(tar_path)

# Example usage
directory_path = '/path/to/your/directory'
process_directory(directory_path)