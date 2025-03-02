Ah, I see now! For non-abcde tar files, you want the function to stop fetching headers after the first empty line (i.e., after the first \n\n) following the first occurrence of a boundary. This means that for non-abcde tar files, the function should:

Start fetching headers after the first boundary.

Stop fetching headers after the first empty line (\n\n) following the first boundary.

Ignore all subsequent headers and boundaries.

For abcde tar files, the function should continue fetching headers as before.

Updated Code:
Here’s the updated code to implement this behavior:

python
Copy
import os
import tarfile
from collections import OrderedDict

def fetch_headers_from_eml(eml_content, is_special_case):
    headers = OrderedDict()  # To preserve the order of headers
    lines = eml_content.splitlines()
    boundary = None
    in_headers = False  # Start fetching headers only after the first boundary
    header_count = {}
    first_boundary_seen = False  # Track the first boundary
    stop_fetching = False  # Stop fetching headers after the first empty line for non-abcde files

    for line in lines:
        if line.startswith('--'):
            # It's a boundary
            if boundary is None:
                boundary = line
                first_boundary_seen = True
                in_headers = True  # Start fetching headers after the first boundary
            continue

        if in_headers:
            if line.strip() == '':
                # Empty line means stop fetching headers for non-abcde files
                if not is_special_case:
                    stop_fetching = True
                continue

            if stop_fetching:
                # Skip further processing for non-abcde files
                continue

            if ':' in line:
                key, value = line.split(':', 1)
                key = key.strip().lower()
                value = value.strip()

                # Special handling for "abcde" tar files
                if is_special_case and ',' in value:
                    # Split the value into sub-fields
                    sub_fields = [v.strip() for v in value.split(',')]
                    for sub_field in sub_fields:
                        if ':' in sub_field:
                            # If the sub-field contains a key-value pair, split it
                            sub_key, sub_value = sub_field.split(':', 1)
                            sub_key = sub_key.strip().lower()
                            sub_value = sub_value.strip()

                            # Handle duplicate headers by appending a suffix
                            if sub_key in header_count:
                                header_count[sub_key] += 1
                                sub_key = f"{sub_key}_{header_count[sub_key]}"
                            else:
                                header_count[sub_key] = 1

                            headers[sub_key] = sub_value
                        else:
                            # If the sub-field is just a value, treat it as part of the original key
                            if key in header_count:
                                header_count[key] += 1
                                key = f"{key}_{header_count[key]}"
                            else:
                                header_count[key] = 1

                            headers[key] = sub_field
                else:
                    # Normal handling for non-"abcde" files
                    if key in header_count:
                        header_count[key] += 1
                        key = f"{key}_{header_count[key]}"
                    else:
                        header_count[key] = 1

                    headers[key] = value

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
Key Changes:
Stop Fetching Headers for Non-abcde Files:

After the first boundary, headers are fetched until the first empty line (\n\n).

After the first empty line, further headers are ignored for non-abcde files.

Special Handling for abcde Files:

Headers are fetched as before, including splitting values at commas and handling sub-fields.

Tracking Boundaries and Empty Lines:

The first_boundary_seen flag ensures headers are only fetched after the first boundary.

The stop_fetching flag ensures headers are only fetched until the first empty line for non-abcde files.