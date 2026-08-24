# LightMSVC-x64

A stripped-down, ultra-lightweight distribution of the official Microsoft MSVC x64 compiler tools. Perfect for most low-level x86_64 linking / C, UEFI development, and win32 programming ***without the ginormous Visual Studio 40GB+ bloatware.***

## Contents
* `ml64.exe` - Microsoft Macro Assembler
* `link.exe` - Microsoft Linker
* `cl.exe` - Microsoft C Compiler
* `link.exe` - Microsoft Linker
* *Additional Essential DLL dependencies*. .etc.

## Usage
You can call the binaries directly relative to your project folder, or add it to your path:
```cmd
.\LightMSVC\ml64.exe /c /Cp hello.asm
.\LightMSVC\link.exe /entry:EfiMain /subsystem:efi_application hello.obj /out:hello.efi
```
Path version:
```cmd
ml64.exe /c /Cp hello.asm
link.exe /entry:EfiMain /subsystem:efi_application hello.obj /out:hello.efi
```
