# Deleted File Recovery – Autopsy

## Objective

The objective of this exercise was to perform a controlled file recovery experiment using Autopsy and a virtual disk image.

## Environment

- Operating system: Windows 11 Home
- Forensic tool: Autopsy 4.23.1
- Disk image: VHDX
- File system: NTFS
- Hash algorithm: SHA-256

## Methodology

1. Created a virtual VHDX disk image.
2. Initialized the virtual disk and formatted it with NTFS.
3. Copied three test files to the virtual disk.
4. Calculated SHA-256 hashes of the original files.
5. Deliberately deleted one test file.
6. Detached the virtual disk and added its image to Autopsy.
7. Examined the file system and identified the deleted file.
8. Exported the recovered file.
9. Compared its SHA-256 hash with the original hash.

## Results

Autopsy identified the deleted file `document_B.txt`.

The file was successfully exported from the disk image. Its contents were readable, and the SHA-256 comparison confirmed that the recovered file was identical to the original test file.

## Limitations

- This was a controlled educational experiment.
- The disk image was created specifically for this exercise.
- The results do not imply that every deleted file can be recovered.
- The experiment does not represent a real-world forensic investigation.

## Conclusion

The exercise demonstrated a basic workflow for examining an NTFS disk image and recovering a deliberately deleted file using Autopsy. It also demonstrated the importance of hash verification when checking the integrity of recovered evidence.
