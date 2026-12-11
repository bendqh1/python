Download and install Python.

## Windows

Windows traditionally limits file paths to 260 characters.<br>
When running Python on Windows for the first time, you may be asked to allow `Windows Long Path support option`.<br>
Enabling this option allows Python and other applications to work with longer file paths.

If you chose `No` or gave a wrong input — Open Windows PowerShell as Administrator and run:

```powershell
New-ItemProperty `
    -Path "HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem" `
    -Name "LongPathsEnabled" `
    -Value 1 `
    -PropertyType DWORD `
    -Force
```

Then, restart Windows
