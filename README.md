<img width="1182" height="772" alt="python_BgMX9eTUZs" src="https://github.com/user-attachments/assets/cf91a38a-6c14-4957-9097-6a7b46a1b401" />

GOOGLE DRIVE MANAGER — 1.0
Windows desktop application

INSTALL
1. Install Python 3.11 or 3.12 for Windows, including Tcl/Tk and the py launcher.
2. Extract the entire ZIP. Run Install.bat, then Launch.bat.
3. Optionally run Build_EXE.bat to create dist\DriveManager.exe.

ONE-TIME GOOGLE CONNECTION
1. Visit https://console.cloud.google.com/ and create/select a project.
2. Enable Google Drive API: https://console.cloud.google.com/apis/library/drive.googleapis.com
3. Configure Google Auth Platform (branding, audience, data access). For an external app in testing, add your own Google account as a test user.
4. Create an OAuth client of type Desktop app under Clients. Download its JSON.
5. In the program, click Import credentials, choose the downloaded JSON, then Connect. Sign in and authorize in the browser.
The app requests full Drive scope because it lists existing files and uploads to existing folders. Google may show an unverified-app warning or block authorization depending on project/account policies. External testing refresh tokens may expire after seven days; reconnect as needed. Never share the credential or token files.

USAGE
- First connection builds a metadata index. Subsequent launches display the cache immediately and request changes in the background. Sync changes refreshes it manually; periodic sync runs every five minutes while open.
- Browse folders on the left; double-click folders or files. Search all indexed names or the current folder. Sort columns by clicking headings. Browse results in pages of 500.
- Drag Windows Explorer files/folders onto the drop area, a folder row, or the directory tree. Confirm the target before uploading. Upload creates new files (duplicates are possible), never overwrites or deletes originals.
- Account quota includes other Google services where applicable. Counts are accessible non-trashed indexed items, not necessarily quota-consuming files. Date uploaded is approximated by Drive createdTime, not a separately recorded upload timestamp.
- All indexed items may include shared-with-me files. Shared drives are not exhaustively indexed in this version.
- Data is saved under %LOCALAPPDATA%\DriveManager (SQLite metadata index, OAuth credentials and token). File content is not cached. Offline browsing/search is supported; uploads require a connection. Disconnect clears local token and index, not cloud files.
- The source is included. Windows GUI, EXE build, and real-account OAuth/upload require testing on your computer; no account credentials are bundled.
