1. Download ProcDump from https://learn.microsoft.com/en-us/sysinternals/downloads/procdump
1. Decompress the zip file someplace on your machine. You can either create a directory someplace (e.g., `c:\procdump`) or extract it into your `Downloads` directory.
1. Find your `xemu.exe` file, right click and say "Copy as path" (the shortcut for this is likely `control+shift+C`)
1. Open Command Prompt (or PowerShell). To do this you can go to the start menu and type "cmd"
1. Within the Command Prompt, `cd` to the directory containing ProcDump (e.g., `cd %USERPROFILE%\Downloads\Procdump`)
1. Within the Command Prompt, type "procdump.exe -e -ma -x %USERPROFILE%\Desktop " and then paste the xemu.exe path. An example would be `procdump.exe -e -ma -x %USERPROFILE%\Desktop "D:\emu\xemu\xemu.exe"`)
1. Press enter/return to run the command. xemu will start up (you may need to agree to the license terms before it starts xemu)
1. Reproduce the crash. A `.dmp` dump file will be created on your desktop and can be compressed/zipped and submitted to the xemu developers.