# Portafolio técnico — Casos de infraestructura, sistemas y migración

**Ricard Miguel Barzaga Herrera**

Selección de casos técnicos reales sobre administración de infraestructura, migraciones,
backups, correo, DNS, proxy inverso y diseño de una propuesta de SIEM/HIDS.

Todos los documentos están saneados: no incluyen nombres de empresas ni clientes, dominios,
IPs, hostnames, usuarios ni correos reales. Las cifras son agregadas o de referencia (escalas,
volúmenes y recuentos redondeados). El caso 04 (red corporativa) es una nota privada para
entrevistas y no forma parte de este repositorio.

## Casos

| # | Caso | Periodo | Estado | Documento | PDF |
|---|---|---|---|---|---|
| 01 | Migración de Active Directory entre bosques y AD Migration Studio | 2026 | Herramienta publicada (v2.5.0); migración real ejecutada con la v2.4.0 | [Resumen](casos/01-migracion-active-directory.md) · [Repositorio](https://github.com/ricardmbh/ad-object-migrator) · [Caso de estudio](https://github.com/ricardmbh/ad-object-migrator/blob/main/docs/caso-de-estudio.md) | — |
| 02 | Sistema de backups para Proxmox y XCP-ng | 2024–2026 | En producción; lo mantiene el equipo actual | [Markdown](casos/02-backups-proxmox-xcpng.md) | [PDF](pdf/02-backups-proxmox-xcpng.pdf) |
| 03 | Migración de 8 servidores de XCP-ng a Proxmox VE | 2024–2026 | Migración completada; los servicios vivos siguen en producción | [Markdown](casos/03-migracion-xcpng-proxmox.md) | [PDF](pdf/03-migracion-xcpng-proxmox.pdf) |
| 05 | Correo Exchange → Kerio Connect, DNS Technitium y Nginx Proxy Manager | 2025–2026 (aprox.) | Implantado; no confirmo el estado actual de todo el conjunto | [Markdown](casos/05-correo-kerio-dns-npm.md) | [PDF](pdf/05-correo-kerio-dns-npm.pdf) |
| 06 | Propuesta SIEM/HIDS con Wazuh (Cybershield Analytics) | 2025 | Propuesta presentada; no desplegada por falta de recursos | [Markdown](casos/06-propuesta-wazuh.md) | [PDF](pdf/06-propuesta-wazuh.pdf) |

> El caso 04 (red corporativa) es una nota privada para entrevistas y no se incluye aquí.

## Cómo leerlos

- **01** enlaza al repositorio público de la herramienta, con código, pruebas, release y caso de
  estudio. El resumen de `casos/` sirve de entrada.
- **02, 03 y 05** describen sistemas y migraciones que llegué a implantar. Cada uno tiene versión
  Markdown y PDF.
- **06** es una **propuesta**, no un despliegue: no hubo instalación, agentes ni métricas
  reales. La alta disponibilidad se completa con una arquitectura de referencia adaptada y no
  probada.

## Método

Cada caso sigue una estructura común: contexto y restricciones, problema, decisiones y
alternativas descartadas, ejecución, resultado y estado, y un cierre de «qué haría distinto».
El objetivo es mostrar criterio de ingeniería y no solo herramientas utilizadas.

## English summary

A selection of infrastructure case studies. All documents are written in Spanish and have been
sanitized: no real company or client names, domains, IP addresses, hostnames, usernames or
emails are included.

| # | Case | Period | Status | Format |
|---|---|---|---|---|
| 01 | Active Directory forest migration and AD Migration Studio | 2026 | Tool released (v2.5.0); real migration executed with v2.4.0 | Summary + [GitHub repo](https://github.com/ricardmbh/ad-object-migrator) |
| 02 | Backup system for Proxmox and XCP-ng | 2024–2026 | In production | Markdown + PDF |
| 03 | Migration of 8 servers from XCP-ng to Proxmox VE | 2024–2026 | Completed; live services remain in production | Markdown + PDF |
| 05 | Exchange → Kerio Connect, Technitium DNS and Nginx Proxy Manager | 2025–2026 (approx.) | Implemented | Markdown + PDF |
| 06 | SIEM/HIDS proposal with Wazuh (Cybershield Analytics) | 2025 | Proposal submitted; not deployed due to lack of resources | Markdown + PDF |

## Licencia

© 2026 Ricard Miguel Barzaga Herrera. Textos para lectura y evaluación profesional; no se
permite su reproducción ni publicación sin permiso.
