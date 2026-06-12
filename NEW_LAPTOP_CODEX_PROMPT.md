# New Laptop Codex Prompt

Copy and paste this into Codex on the new TUF A16:

```text
Pull the old laptop files from \\169.254.26.166\OldUserFiles into C:\OldLaptopBackup using robocopy.

Copy these folders:
- Desktop
- Documents
- Downloads
- Pictures
- Videos
- Music

Then copy these shares into C:\OldLaptopBackup:
- \\169.254.26.166\OldGames
- \\169.254.26.166\OldXampp
- \\169.254.26.166\OldXboxGames
- \\169.254.26.166\OldWebSites

Use resume mode, create logs, and do not delete anything from either laptop.
If a file is locked or fails, skip it and continue, then summarize what failed at the end.
```

## If It Asks For Login

Username:

```text
LAPTOP-QMFA80AM\kiman
```

Password:

```text
Use the old laptop Windows/Microsoft account password, not the PIN.
```
