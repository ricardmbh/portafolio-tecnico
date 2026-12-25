# Caso 03 — Migración de 8 servidores de XCP-ng a Proxmox VE

**Periodo:** 2024–2026 · **Papel:** migración de los servidores y de los servicios; despliegue
del sistema de backups; liderazgo de un equipo reducido de soporte · **Estado:** 8
servidores migrados sin caída de servicio; XCP-ng vaciado; los servicios vivos siguen en
producción

**Método:** reinstalación de los hosts con Proxmox y migración de cada servicio: AD con AD
Migration Studio, export/import de configuraciones, copia manual o herramienta del fabricante,
reconfiguración desde cero en algunos casos.

## 1. Contexto y restricciones

- **Punto de partida:** 8 servidores físicos con XCP-ng que alojaban los servicios necesarios
  de la empresa y de varias entidades del grupo: correo, AD/DNS, web, archivos, bases de datos,
  proxy y otros. Como referencia, en el entorno XCP-ng había decenas de VMs.
- **Licencias:** sin presupuesto para licencias; se usaban las versiones gratuitas. Proxmox
  permite usar todas sus características en producción sin coste.
- **Operación:** equipo reducido de soporte y necesidad de que el
  manejo diario y las copias fueran sencillos.
- **Continuidad:** los servicios eran necesarios para la empresa y no podía haber caída; la
  migración se hizo de forma progresiva en días de descanso.
- **Red:** interconexión a 1 Gbps con equipos antiguos y saturados, lo que alargaba cada copia
  y cada traslado de datos.
- **Eléctrica:** cortes de corriente frecuentes que podían interrumpir una migración a medias.
- **Técnica:** una copia de VM guardada por Xen Orchestra (XCP-ng) no se podía importar
  directamente en Proxmox. Las restauraciones desde backup solo servían dentro del mismo
  hipervisor (Proxmox→Proxmox o XCP-ng→XCP-ng).

## 2. Problema

Había que sacar los servicios de XCP-ng y pasarlos a Proxmox sin corte de servicio y sin una vía
de conversión directa: no se encontró ni aplicó con éxito un método documentado para importar
las VMs de XCP-ng en Proxmox, y la red y los cortes eléctricos hacían inviable un traslado
rápido. La plataforma XCP-ng resultaba además menos cómoda de administrar en este contexto,
sobre todo para backups y servicios.

## 3. Decisiones y alternativas

| Alternativa | Decisión |
|---|---|
| **Permanecer en XCP-ng** | Descartada tras haber usado ambos hipervisores: Proxmox consume menos recursos, es más rápido, da menos errores, es más fácil de administrar, tiene una comunidad mayor y maneja los backups de forma más sencilla. |
| **Importar la VM guardada por Xen Orchestra en Proxmox** | Descartada: no se encontró un método aplicable en ese entorno; una copia guardada por Xen Orchestra no se podía importar directamente en Proxmox y restaurar el backup solo servía en el mismo hipervisor. |
| **Reinstalación en Proxmox y migración servicio a servicio (elegida)** | Predecible y repetible, aunque implica más trabajo manual: reinstalar hosts con Proxmox y reconstruir cada servicio en el nuevo entorno. |
| **Proxmox VE sin licencia** | Todas sus características se pueden usar en producción sin coste; el proyecto está en crecimiento y, según mi experiencia con ambos hipervisores, no tiene nada que envidiar a las mejores opciones del mercado. |

Decisiones de proceso:

- **Orden:** primero ADDC y servicios complementarios; después el resto de servicios.
- **Sin corte:** mantener el servicio original funcionando en paralelo y apagar el antiguo solo
  cuando el nuevo está migrado, levantado y correctamente comprobado. Es más lento, pero más
  seguro; así se iba vaciando cada servidor antiguo.
- **Ventanas:** migrar varios servicios por fin de semana en días de descanso.
- **Rollback:** no hizo falta volver atrás en ningún servicio; el servicio original seguía vivo
  hasta confirmar el nuevo.
- **Backups:** aprovechar el proceso para desplegar el sistema de backups en el nuevo entorno
  (caso 02).
- **Restauraciones:** en los traslados Proxmox→Proxmox y XCP-ng→XCP-ng se restauraba el backup
  de la VM o contenedor en el hipervisor del mismo tipo; para XCP-ng→Proxmox no aplica.

## 4. Ejecución

1. **Hosts:** reinstalación de los 8 servidores con Proxmox VE, en sustitución de XCP-ng.
2. **ADDC:** migración de los objetos del dominio con **AD Migration Studio** (en sus versiones
   principales), dentro del proyecto del caso 01.
3. **Servicios complementarios y resto de servicios** (correo, AD/DNS, web, archivos, bases de
   datos, proxy, etc.), según el caso:
   - exportación de la configuración desde el servidor antiguo e importación en el nuevo;
   - copia manual de correo de Kerio Connect a Kerio Connect, o herramienta de migración de
     Kerio Connect para el paso de Exchange a Kerio;
   - reconfiguración desde cero en algunos servicios;
   - restauración del backup de la VM/contenedor cuando el traslado era entre servidores del
     mismo hipervisor (Proxmox→Proxmox o XCP-ng→XCP-ng).
4. **Verificación y apagado:** se comprobaba el servicio nuevo, se dejaba de usar el antiguo y
   se apagaba; se repitió hasta vaciar cada servidor XCP-ng.
5. **Backups:** copias configuradas para todos los servicios en el nuevo entorno (caso 02).

**Duración e incidencias:** varios servicios por fin de semana a lo largo de varios fines de
semana (no dispongo de una cifra exacta). Las incidencias principales fueron fallos eléctricos;
se resolvían manteniendo el origen en marcha y repitiendo o continuando la migración cuando
volvía la corriente. Sin rollback.

## 5. Resultado y estado

- **8 servidores** migrados de XCP-ng a Proxmox, sin caída de servicio (servicios en paralelo;
  el antiguo se apagaba solo cuando el nuevo estaba funcionando). XCP-ng quedó vaciado.
- ADDC migrado con AD Migration Studio; correo, web, archivos, bases de datos y proxy migrados
  por export/import, copia manual, herramienta del fabricante o reconfiguración.
- Sistema de backups desplegado para todos los servicios (ver caso 02).
- **En producción** lo que sigue vivo; lo mantiene el equipo actual. Ya no formo parte de la
  empresa.
- **Lo que no se hizo o no consta:** migración directa de discos ni importación de backups de
  Xen Orchestra en Proxmox (no se encontró un método aplicable); documentación formal del
  procedimiento (mi aplicación práctica no quedó documentada).

## 6. Qué haría distinto / próximos pasos

1. **Documentar el procedimiento** por servicio (pasos, datos a copiar, dependencias, pruebas
   de aceptación) para que no dependa de una persona y sea repetible.
2. **Probar antes un piloto de importación/conversión** (un servicio no crítico) por si alguna
   versión de Proxmox permite importar la VM y ahorrar reinstalaciones.
3. **Definir por escrito el rollback por servicio** antes de tocar cada servidor, aunque luego
   no se use: el origen en paralelo fue el rollback real.
4. **Registrar por escrito** el orden, el tiempo dedicado por servicio y las comprobaciones
   hechas en cada uno, para tener evidencia real.
5. **Mejorar la red de interconexión** (10G) antes de una migración de este tipo: la red a
   1 Gbps saturada fue el principal límite de velocidad.
