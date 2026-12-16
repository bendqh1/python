## Python Execution and Compilation

Python is both a scripting language and a general-purpose programming language.<br>
Compilation is optional for distribution, not a requirement for normal execution.

- Python scripts (`.py`) can run directly from source code on Windows using the Python interpreter. No prior compilation is required.
- Like Bash, PowerShell, AutoHotkey, and JavaScript, Python supports a scripting-style workflow.
- Python automatically compiles source code into **Bytecode** (`.pyc`) during execution. This is not native **machine code**.
- Python also supports compilation and packaging into standalone executables (`.exe`) using tools such as `PyInstaller` and `Nuitka`.
- **Most Python programs are distributed as source code rather than precompiled executables.**
- Unlike **C** and **C++**, Python does not normally require compilation into machine code before execution.
- Java typically requires compilation into Bytecode, which is then executed by the **JVM**.

## Installation fundamentals

Download and install Python.

### Windows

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
