# Caso 02 — Sistema de backups para Proxmox y XCP-ng

**Periodo:** 2024–2026 · **Papel:** diseño, implantación y operación; liderazgo de un equipo
reducido de soporte · **Estado:** en producción; lo mantiene el equipo actual

**Herramientas:** backup nativo de Proxmox (no PBM), backup de Xen Orchestra, NFS sobre Windows
Server 2022, `rsync` sobre Ubuntu 26.04, scripts propios de retención, Uptime Kuma.

## 1. Contexto y restricciones

- **Infraestructura a respaldar:** todos los servicios de los dos hipervisores, XCP-ng y
  Proxmox: archivo, DNS, proxy, ADDC, correo, servidor de base de datos, proxy inverso y
  servicios asociados de las distintas empresas. Como referencia, decenas de VMs en XCP-ng y
  decenas de VMs y contenedores en varios nodos Proxmox. Además se salvan configuraciones de
  algunos servicios y copias adicionales de correo y de datos de archivo. Tamaños por elemento:
  desde contenedores de decenas de GB hasta VMs de archivo de varios cientos de GB.
- **Almacenamiento:** sin NAS, sin SAN y sin presupuesto para almacenamiento dedicado. El
  destino de las copias es un disco duro en red compartido por NFS montado en un PC con Windows
  Server 2022.
- **Seguridad del acceso:** las exportaciones NFS solo admiten las IPs de los hosts Proxmox y
  XCP-ng; ningún equipo de usuario accede directamente.
- **Volumen:** varios TB en el servidor principal y una cifra similar en el espejo. El principal
  guarda además material redundante que no se copia al espejo.
- **Ubicación:** el servidor de backups está en el mismo local que los servidores.
- **Eléctrica:** problemas de corriente en la zona (apagones) que pueden corromper cadenas de
  copias incrementales.
- **Equipo:** el equipo de soporte era reducido; había que dejar el proceso automatizado y
  comprensible para no depender de una sola persona.

## 2. Problema

No existía un sistema de backups fiable para todos los servicios: sin copias íntegras y
retención controlada, un fallo de disco, un borrado accidental o un apagón prolongado podía
dejar servicios sin recuperación. Las restricciones (sin NAS/SAN, cortes de corriente) impedían
aplicar la receta habitual de «incrementales frecuentes + almacenamiento dedicado».

## 3. Decisiones y alternativas

| Decisión | Por qué |
|---|---|
| **Backup nativo de Proxmox (no PBM)** | Ya estaba disponible y cubre lo necesario sin añadir otro componente. |
| **Backup de Xen Orchestra para XCP-ng** | Es la herramienta de backup del propio entorno. |
| **NFS sobre un PC con Windows Server 2022** | Único almacenamiento disponible; sin NAS/SAN ni presupuesto. Se limita el acceso por IP a los hipervisores. |
| **Copias completas semanales en los hipervisores** (no incrementales) | Los cortes de corriente pueden dañar las cadenas incrementales; una copia completa es recuperable por sí sola. |
| **Compresión ZSTD en ambos sistemas** | Buen equilibrio entre velocidad y tamaño («fast and good»). |
| **Una copia semanal por servicio, repartida en la semana** | Balancea la carga: de lunes a jueves las copias de XCP-ng (las más pesadas); los domingos las de Proxmox (las más ligeras). |
| **Retención común a ambos hipervisores** (últimas copias de los últimos 3 meses y dos semanales del mes en curso) | El mismo criterio se aplica en Proxmox y en XCP-ng. En Proxmox se configura con su retención nativa, más profunda (último, diario, semanal, mensual, anual); en XCP-ng se completa con scripts propios. |
| **Scripts propios para la retención de XCP-ng** | La retención de Xen Orchestra es más sencilla: solo conserva N copias seguidas (p. ej. 3 o 5) y elimina las antiguas. Los scripts crean una carpeta por mes y mueven a ella la última copia del mes anterior, mes a mes, para conservar el histórico sin hacerlo a mano. Se ejecutan con cron en la VM que contiene Xen Orchestra. |
| **Espejo semanal diferencial con `rsync` desde Ubuntu 26.04** | Segunda copia en otro servidor. El servidor Ubuntu *tira* de la copia del Windows (copia diferencial), así solo viaja la diferencia y la carga extra cae en el Ubuntu, no en el servidor principal; el espejo mantiene exactamente el mismo contenido que el directorio principal. |
| **Notificaciones con Uptime Kuma + correo + ntfy/Gotify** | Aviso inmediato de si la copia se ejecutó o falló, sin revisar a mano. |

**Alternativas descartadas:** almacenamiento NAS/SAN (no disponible), incrementales en los
hipervisores (riesgo eléctrico), retención manual en XCP-ng (se perdía el histórico en cuanto
Xen Orchestra rotaba sus N copias), copia desde el servidor Windows hacia el espejo (más carga
en el origen; se prefirió el *pull* con `rsync` desde Ubuntu).

## 4. Ejecución

1. **Almacenamiento:** compartido NFS en el PC Windows Server 2022, accesible solo desde las IPs
   de Proxmox y XCP-ng.
2. **Jobs de backup:**
   - Proxmox: backup nativo, copias completas los domingos, compresión ZSTD, retención nativa.
   - XCP-ng: backup de Xen Orchestra, copias completas de lunes a jueves en días distintos según
     el servicio, compresión ZSTD.
3. **Retención XCP-ng:** script mensual que crea la carpeta del mes recién terminado y mueve a
   ella la última copia del mes anterior; se ejecuta con cron en la VM que contiene Xen
   Orchestra. El histórico queda fuera del alcance de la rotación de Xen Orchestra y se cumple
   la retención común de ambos hipervisores (últimos 3 meses y dos semanales del mes en curso).
4. **Espejo secundario:** cada viernes, copia desde el servidor principal (Windows) al servidor
   secundario Ubuntu 26.04 con `rsync` lanzado desde el propio Ubuntu (copia diferencial: solo
   la diferencia). El espejo mantiene exactamente el mismo contenido que el directorio de
   salvas principal.
5. **Comprobación:**
   - **Pruebas de restauración una vez al mes:** se restauraban VMs completas (que es lo que se
     salva) y también contenedores de Proxmox.
   - Las copias se usaron además para **migrar entre servidores del mismo hipervisor**
     (Proxmox→Proxmox y XCP-ng→XCP-ng): cuando llegaba un servidor nuevo y se iba a sustituir al
     viejo, restaurar el backup y levantar el servicio era más rápido que una migración en
     caliente, porque no había recursos para hacerla así.
   - Notificaciones por correo y por ntfy/Gotify a través de Uptime Kuma para confirmar la
     ejecución y avisar de fallos.

## 5. Resultado y estado

- Copias semanales completas de los servicios de ambos hipervisores, con la retención común de
  3 meses y dos semanales del mes en curso; histórico mensual de XCP-ng automatizado con
  scripts propios lanzados por cron en la VM de Xen Orchestra.
- Segunda copia (espejo diferencial) en Ubuntu, actualizada cada viernes con solo la diferencia
  y con exactamente el mismo contenido que el directorio principal.
- Aviso automático de ejecución/fallo mediante Uptime Kuma y correo/ntfy/Gotify.
- **Pruebas de restauración:** una vez al mes, de VMs completas y contenedores; las copias se
  usaron también para migrar servidores del mismo hipervisor (Proxmox→Proxmox y
  XCP-ng→XCP-ng).
- **Volumen y tiempos (cifras de referencia de los paneles):** varios TB en el principal y una
  cifra similar en el espejo; copias desde unos minutos hasta varias horas según el elemento
  (en el ejemplo de Xen Orchestra, desde minutos hasta horas; un job de nodo Proxmox de ejemplo,
  alrededor de media hora). En el registro de Xen Orchestra la mayoría de los jobs acaba con
  éxito, con algún fallo puntual.
- **Estado:** en producción; ya no formo parte de la empresa y lo mantiene el equipo actual.

## 6. Qué haría distinto / próximos pasos

1. **Dejar documentadas las pruebas mensuales de restauración** (fecha, elemento restaurado,
   resultado y responsable): ya se hacen cada mes; registrarlas da evidencia y continuidad.
2. **Copia fuera del local o fuera de línea**, aunque sea rotando discos: hoy el principal y el
   espejo están en el mismo local.
3. **SAI/UPS y apagado ordenado** para reducir el riesgo que ya obligó a usar copias completas.
4. **Monitorizar la antigüedad de la última copia** por servicio (no solo la notificación de
   ejecución) y alertar si un job no se ejecuta.
5. **Hardware de almacenamiento dedicado** (o al menos discos en espejo) en el servidor de
   backups; un PC con Windows Server 2022 y un disco es un punto único de fallo.
6. **Documentar la retención y los scripts** para que el equipo de soporte pueda operarlos sin
   depender de una sola persona.
