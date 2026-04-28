# Setup en Windows

Guía paso a paso para preparar las máquinas Windows estudiantes con el paquete `AD-Tools-Class.zip`.

> ⚠️ **CRÍTICO:** ejecuta los pasos **en orden**. Si extraes el zip antes de excluir Defender, los binarios serán cuarentenados y la carpeta quedará incompleta.

---

## Requisitos previos

- Windows 10/11 con .NET Framework 4.7.2 o superior (incluido por defecto)
- Permisos de **administrador local** en la máquina
- Acceso a PowerShell (no CMD)

---

## Paso 1 — Crear carpeta destino

```powershell
New-Item -ItemType Directory -Path C:\Tools -Force
```

## Paso 2 — Excluir Defender (CRÍTICO)

Abrir **PowerShell como administrador** y ejecutar:

```powershell
Add-MpPreference -ExclusionPath "C:\Tools"
Set-MpPreference -DisableRealtimeMonitoring $true
```

Verificar que se aplicó:

```powershell
Get-MpPreference | Select-Object ExclusionPath, DisableRealtimeMonitoring
```

## Paso 3 — Descargar y extraer el zip

Descargar `AD-Tools-Class.zip` desde la carpeta `tools/` del repo y extraerlo en `C:\Tools\`:

```powershell
# Asumiendo que descargaste el zip a C:\Users\<user>\Downloads\
Expand-Archive -Path "$env:USERPROFILE\Downloads\AD-Tools-Class.zip" -DestinationPath C:\Tools\ -Force
```

Verificar contenido:

```powershell
dir C:\Tools\AD-Tools-Class\
```

Deberías ver:
```
mimikatz_trunk.zip
PowerView.ps1
README.txt
Rubeus.exe
SharpHound.zip
```

## Paso 4 — Quitar marca "downloaded from internet"

```powershell
Get-ChildItem -Path C:\Tools -Recurse | Unblock-File
```

## Paso 5 — Descomprimir los zips internos

```powershell
Expand-Archive C:\Tools\AD-Tools-Class\SharpHound.zip      -DestinationPath C:\Tools\AD-Tools-Class\SharpHound
Expand-Archive C:\Tools\AD-Tools-Class\mimikatz_trunk.zip  -DestinationPath C:\Tools\AD-Tools-Class\mimikatz_trunk
```

## Paso 6 — Bypass de execution policy (solo proceso actual)

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

## Paso 7 — Smoke test

PowerShell **no** ejecuta binarios del directorio actual sin `.\`:

```powershell
cd C:\Tools\AD-Tools-Class

# Rubeus
.\Rubeus.exe help

# SharpHound
.\SharpHound\SharpHound.exe --help

# Mimikatz
.\mimikatz_trunk\x64\mimikatz.exe "exit"

# PowerView
Import-Module .\PowerView.ps1
Get-Command -Module PowerView | Select-Object -First 5
```

Si los 4 imprimen banner / ayuda → setup correcto.

---

## Configuración DNS (si la máquina no resuelve el dominio)

```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses <IP_DEL_DC>

# Verificar
nslookup <fqdn-del-dc>
nltest /dsgetdc:<dominio>
```

---

## Autenticación contra el dominio

Si tu Windows **no está joineado al dominio**, necesitas abrir una shell con credenciales de dominio para que las herramientas puedan consultar LDAP:

```powershell
runas /netonly /user:<DOMINIO>\<usuario> powershell
```

En la nueva ventana, las llamadas de red usarán esas credenciales aunque internamente sigas siendo tu usuario local.

Verificar que las creds funcionan:

```powershell
nltest /sc_verify:<dominio>
# o
dir \\<fqdn-del-dc>\sysvol
```

---

## Troubleshooting

### "Rubeus.exe is not recognized as the name of a cmdlet"

PowerShell no carga binarios del directorio actual. Usa `.\Rubeus.exe`.

### "No results returned by LDAP"

No estás autenticado al dominio. Usar `runas /netonly` (paso de arriba) o iniciar sesión como usuario del dominio.

### Los archivos desaparecen de C:\Tools después de extraer

Defender los cuarentenó. Verifica que el paso 2 se aplicó **antes** del paso 3.

### Rubeus.exe crashea en Windows

El binario fue compilado en Linux con mono-msbuild. Si crashea, recompilar en Windows con Visual Studio Build Tools desde la fuente oficial:

```powershell
git clone https://github.com/GhostPack/Rubeus
cd Rubeus
msbuild Rubeus.sln /p:Configuration=Release
# Resultado: Rubeus\bin\Release\Rubeus.exe
```
