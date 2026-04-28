# DISCLAIMER

## Propósito educativo

Este repositorio es **material didáctico** para enseñanza de seguridad ofensiva en entornos de Active Directory. Está diseñado para ser usado en:

- Clases prácticas de pentesting con autorización institucional
- Laboratorios personales o académicos
- Competiciones CTF (Capture The Flag)
- Engagements de pentesting con autorización por escrito del cliente

## Uso autorizado únicamente

El uso de las herramientas incluidas (Rubeus, PowerView, SharpHound, mimikatz) **contra sistemas, redes o cuentas sin autorización explícita y por escrito es ILEGAL** en la mayoría de jurisdicciones, incluyendo:

- **Perú**: Ley N° 30096 (Delitos Informáticos)
- **EEUU**: Computer Fraud and Abuse Act (CFAA, 18 U.S.C. § 1030)
- **EU**: Directive 2013/40/EU on attacks against information systems
- **España**: Código Penal art. 197-201 y 264

## Responsabilidad del usuario

Al descargar, clonar o usar este material, el usuario acepta que:

1. Tiene autorización explícita para usar estas herramientas en los sistemas objetivo
2. Es el único responsable legal del uso que dé al material
3. Los autores y mantenedores de este repositorio **no se hacen responsables** del mal uso de las herramientas distribuidas
4. El material se distribuye "AS IS", sin garantías de ningún tipo

## Origen y trazabilidad de las herramientas

Todas las herramientas provienen de repositorios oficiales públicos (ver README.md). No se han añadido modificaciones, payloads custom, ni backdoors. El binario de Rubeus fue compilado desde la fuente oficial de GhostPack en commit `74215f6` (2025-11-14).

## Detección por antivirus

Las herramientas son **detectadas por Microsoft Defender y la mayoría de EDRs** porque son tooling de seguridad ofensiva conocido. Esto es esperado y no indica que los binarios estén comprometidos. Para uso en lab, se requiere configurar exclusiones explícitas (ver `docs/setup-windows.md`).

## Reporte de uso indebido

Si tienes evidencia de que este material se está usando para actividades no autorizadas, contacta al maintainer del repositorio o reporta vía GitHub Abuse Report.
