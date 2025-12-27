# Python Code for the password strength check
This is a production ready code to check the Heath &amp; Performance of Servers
<p>
import string

def check_password_strength(password: str) -> bool:
    # Criteria checks
    has_min_length = len(password) >= 8
    has_upper = any(char.isupper() for char in password)
    has_lower = any(char.islower() for char in password)
    has_digit = any(char.isdigit() for char in password)
    has_special = any(char in string.punctuation for char in password)

    # Evaluate overall strength
    if has_min_length and has_upper and has_lower and has_digit and has_special:
        return True
    else:
        return False


# Main script to take user input
if __name__ == "__main__":
    user_password = input("Enter a password to check its strength: ")

    if check_password_strength(user_password):
        print("✅ Strong password! Your password meets all security criteria.")
    else:
        print("❌ Weak password! Please ensure the following:")
        print("- At least 8 characters long")
        print("- Contains both uppercase and lowercase letters")
        print("- Includes at least one digit")
        print("- Includes at least one special character (!, @, #, $, %, etc.)")

</p>

# Python code to take regular backup.

<p>
import os
import shutil
from datetime import datetime

def backup_files(source_dir, dest_dir):
    # Check if source directory exists
    if not os.path.exists(source_dir):
        print(f"Error: Source directory '{source_dir}' does not exist.")
        return

    # Check if destination directory exists
    if not os.path.exists(dest_dir):
        print(f"Error: Destination directory '{dest_dir}' does not exist.")
        return

    # Iterate through files in source directory
    for file_name in os.listdir(source_dir):
        source_path = os.path.join(source_dir, file_name)

        # Only back up files (not directories)
        if not os.path.isfile(source_path):
            continue

        dest_path = os.path.join(dest_dir, file_name)

        # CASE 1: File does not exist → copy new file
        if not os.path.exists(dest_path):
            shutil.copy2(source_path, dest_path)
            print(f"New file copied: {file_name}")
            continue

        # CASE 2: File exists → check modification time
        src_mtime = os.path.getmtime(source_path)
        dest_mtime = os.path.getmtime(dest_path)

        # If source file is newer → overwrite
        if src_mtime > dest_mtime:
            shutil.copy2(source_path, dest_path)
            print(f"Updated file copied: {file_name}")
        else:
            print(f"No changes: {file_name}")


# Python code to check Health & Performance of sever.

if __name__ == "__main__":
    source_directory = r"C:\Users\Dell\Desktop\Notes"
    destination_directory = r"C:\Users\Dell\Desktop\Backup"

    backup_files(source_directory, destination_directory)
</p>

<p>
import psutil
import time

# Threshold for CPU usage
THRESHOLD = 80  # percentage

print("Monitoring CPU usage...")

try:
    # Run forever until interrupted manually
    while True:
        cpu_usage = psutil.cpu_percent(interval=1)  # measure CPU usage every 1 sec
        
        if cpu_usage > THRESHOLD:
            print(f"Alert! CPU usage exceeds threshold: {cpu_usage}%")
        
        time.sleep(1)  # delay avoids continuous rapid looping

except KeyboardInterrupt:
    print("\nMonitoring stopped by user.")

except Exception as e:
    print(f"An error occurred: {e}")
</p>
