### Find Visual Studio

```powershell
Install-Module vssetup
```

```powershell
Get-VSSetupInstance
```

## Enter dev shell

```powershell
& 'C:\Program Files\Microsoft Visual Studio\2022\Community\Common7\Tools\Launch-VsDevShell.ps1' -SkipAutomaticLocation -Arch amd64
```

## Compile

```powershell
csc Program.cs
```

## Disassemble

```powershell
ildasm Program.exe /text > Program.il
```

## Assemble

```powershell
ilasm /output=Program.il.exe Program.il
```
