# AD Class Tools

Material educativo para clases prácticas de **Active Directory pentesting**. Contiene un paquete de herramientas estándar de la industria y documentación de setup para entornos Windows.

> **⚠️ Repositorio con fines exclusivamente educativos.** Ver [DISCLAIMER.md](DISCLAIMER.md) antes de usar.

---

## Contenido

```
ad-class-tools/
├── README.md              Este archivo
├── DISCLAIMER.md          Términos de uso y advertencia legal
├── LICENSE                Licencia (CC-BY-4.0 para material didáctico)
├── tools/
│   └── AD-Tools-Class.zip Paquete de herramientas + setup
└── docs/
    └── setup-windows.md   Guía de instalación en Windows
```

## Herramientas incluidas

Todas provienen de fuentes oficiales:

| Herramienta | Origen | Versión |
|-------------|--------|---------|
| Rubeus | [GhostPack/Rubeus](https://github.com/GhostPack/Rubeus) | Compilado desde fuente, commit `74215f6` |
| PowerView | [PowerShellMafia/PowerSploit](https://github.com/PowerShellMafia/PowerSploit) | master |
| SharpHound | [SpecterOps/SharpHound](https://github.com/SpecterOps/SharpHound) | v2.12.0 |
| Mimikatz | [gentilkiwi/mimikatz](https://github.com/gentilkiwi/mimikatz) | 2.2.0-20220919 |

## Quick start

1. Descarga `tools/AD-Tools-Class.zip`
2. **ANTES de extraer**, configura las exclusiones de Defender (ver [`docs/setup-windows.md`](docs/setup-windows.md))
3. Extrae el zip en `C:\Tools\`
4. Sigue el README incluido en el zip para los comandos de la clase

## Requisitos

- Windows 10/11 con .NET Framework 4.7.2+ (incluido por defecto)
- Permisos de administrador local (para excluir Defender)
- Conectividad al Domain Controller del lab

## Topics

`active-directory` `pentesting` `cybersecurity-training` `educational` `red-team` `kerberos`

## Licencia

- **Material didáctico** (READMEs, scripts, docs): [CC-BY-4.0](LICENSE)
- **Herramientas incluidas**: cada una mantiene su licencia original (ver repos oficiales linkeados arriba)
