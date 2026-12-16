<img width="1182" height="772" alt="python_BgMX9eTUZs" src="https://github.com/user-attachments/assets/cf91a38a-6c14-4957-9097-6a7b46a1b401" />


Installation
1. Download and extract the ZIP.
2. Run Install.bat.
3. Run Launch.bat.
4. Import your Google OAuth credentials.
5. Click Connect.
Instructions for enabling the Google Drive API and obtaining credentials are included in README.txt.
Directory indexing
The application uses a persistent SQLite database stored in:

%LOCALAPPDATA%\DriveManager\index.sqlite3
- First launch: Builds the complete accessible file metadata index.
- Future launches: Immediately displays previously indexed files.
- Automatic updates: Checks for changes every five minutes while running.
- Sync changes: Retrieves changes without rescanning everything.
- Rebuild index: Forces a complete directory rescan.
Standalone EXE
Run Build_EXE.bat to generate:

dist\DriveManager.exe

This creates a standalone executable using PyInstaller.

Verification: Python syntax, database persistence, file searching, folder filtering, item counting and ZIP integrity tests passed. Live Google authentication, uploads and the Windows executable still require testing on your computer. The upload date column uses Google's file creation timestamp as an approximation.
