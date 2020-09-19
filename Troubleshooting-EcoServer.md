# Server doesn't start
> When: server window disappears immediately after launching, you see System.BadImageFormatException

* Try opening `%TEMP%\.net\` in windows explorer, and delete the `EcoServer` and `EcoServer32` folders
* Install latest Visual C++ runtime: https://aka.ms/vs/16/release/vc_redist.x64.exe 
* Install dotnet runtime: https://download.visualstudio.microsoft.com/download/pr/add2ffbe-a288-4d47-8b09-a39c8645f505/8516700dd5bd85fe07e8010e55d8f653/windowsdesktop-runtime-3.1.8-win-x64.exe