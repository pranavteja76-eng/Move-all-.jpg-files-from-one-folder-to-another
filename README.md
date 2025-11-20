import os
import shutil

# Source and destination folders
source_folder = r"C:\Users\YourName\Downloads"
destination_folder = r"C:\Users\YourName\Pictures\JPG_Files"

# Create destination folder if it doesn't exist
if not os.path.exists(destination_folder):
    os.makedirs(destination_folder)

# Move all .jpg files
for file in os.listdir(source_folder):
    if file.lower().endswith(".jpg"):
        src_path = os.path.join(source_folder, file)
        dst_path = os.path.join(destination_folder, file)
        shutil.move(src_path, dst_path)
        print(f"Moved: {file}")

print("✅ All JPG files moved successfully!")
