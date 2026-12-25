# Caso 05 — Correo Exchange → Kerio Connect, DNS Technitium y Nginx Proxy Manager

**Periodo:** entre agosto de 2025 y julio de 2026 (aproximado) · **Papel:** coordiné y tutoré la
migración de correo (la ejecutó otra persona); ejecuté directamente la unificación DNS
(Technitium) y la DMZ (DHCP en Juniper y Nginx Proxy Manager) · **Estado:** implantado; ya no
formo parte de la empresa y no confirmo si todo el conjunto sigue en producción

**Escala del correo:** empresa de varios centenares de usuarios.

## 1. Contexto y restricciones

- **Correo:** entorno Exchange en una empresa de varios centenares de usuarios; las listas de distribución,
  los registros MX y los contactos se gestionan en el ADDC y en el DNS de la empresa, no dentro
  de Exchange.
- **DNS:** 3 servidores DNS centrales, cada uno con una tecnología distinta (AdGuard entre
  ellos; también NXFilter), sin unificar.
- **DMZ / servicios publicados:** NethServer 6 hacía dos funciones: proxy inverso y servidor
  DHCP de la DMZ.
- **Restricciones:** preferencia por software libre y gratuito, sin presupuesto para nuevas
  licencias; soluciones **manejables, visuales y sencillas** para que quien venga detrás pueda
  mantenerlas sin ser experto en Linux; reducir carga operativa y simplificar el mantenimiento.

## 2. Problema

- Correo en Exchange que había que sustituir en una empresa de varios centenares de usuarios sin perder
  buzones, listas, MX ni contactos.
- Tres servidores DNS centrales heterogéneos (AdGuard, NXFilter y otros) difíciles de mantener
  y sin criterio único; además hacía falta bloqueo de anuncios y gestión cómoda de zonas.
- Un NethServer 6 que concentraba proxy inverso y DHCP de la DMZ, con certificados TLS
  gestionados a mano; era necesario aliviar su carga y simplificar la gestión.
- Rotación de personal: las soluciones tenían que quedar fáciles de operar para los que venían
  detrás.

## 3. Decisiones y alternativas

| Decisión | Motivo |
|---|---|
| **Kerio Connect con su herramienta de migración** | Herramienta del fabricante para pasar el correo de Exchange a Kerio en una empresa de varios centenares de usuarios; la migración la ejecutó otra persona bajo mi coordinación y tutoría. Se eligió Kerio sobre Postfix para que quedara «masticado» y fácil para los que venían detrás, no tan cómodos con Linux. La herramienta cubrió **solo los correos**; contactos y lista global siguen en el ADDC. |
| **Listas, MX y contactos se quedan en el ADDC y el DNS de la empresa** | Ya vivían ahí, no en Exchange; no hacía falta moverlos ni recrearlos. El MX quedó configurado en los DNS Technitium y en los DNS de los ADDC. |
| **Technitium DNS como DNS central único** | Open source y gratuito; permite manejar y crear zonas y bloquear anuncios: cubre lo que daban AdGuard y NXFilter, con migración sencilla y sin una curva de aprendizaje empinada. Queda visual y manejable para quien venga detrás. Había 3 servidores DNS centrales con tecnologías distintas; se unifican en Technitium y se migran las zonas existentes. Ejecutado por mí. |
| **DHCP de la DMZ al gateway Juniper** | El gateway ya estaba en el camino de la DMZ; libera a NethServer de esa función. |
| **Nginx Proxy Manager en lugar de NethServer como proxy inverso** | NethServer 6 quedaba solo como proxy inverso; NPM reduce carga y facilita la gestión. Certificados con **Let's Encrypt** (automáticos; con NethServer había que hacerlos a mano). Publica servicios de correo, nube, web y FTP (web). NethServer se retiró por completo. Ejecutado por mí. |

**Alternativas valoradas y descartadas:**

- **MailAD** (solución libre sobre Linux con Postfix + Dovecot): era mi preferencia personal;
  se descartó por dejar el correo menos manejable para los administradores siguientes.
- **Mantener Postfix u otro correo Linux** por el mismo motivo de continuidad.
- **Seguir con AdGuard/NXFilter o mantener los 3 DNS por separado**: Technitium los sustituye
  y unifica sin perder funciones.
- **Seguir con NethServer 6 como proxy inverso** y con certificados manuales.

## 4. Ejecución

1. **Correo:** migración de Exchange a Kerio Connect en una empresa de varios centenares de usuarios con la
   herramienta de migración de Kerio Connect (solo buzones), coordinada y tutoriada por mí y
   ejecutada por otra persona. Listas, contactos y MX siguen en el ADDC y el DNS de la empresa;
   el MX quedó configurado en los DNS Technitium y en los DNS de los ADDC.
2. **DNS:** implantación de Technitium DNS y migración de las zonas desde los 3 servidores
   anteriores (cada uno con una tecnología distinta) para unificar el DNS central. Ejecutado
   por mí.
3. **DMZ:** instalación del DHCP en la puerta de enlace Juniper y sustitución de NethServer por
   Nginx Proxy Manager como proxy inverso, con certificados Let's Encrypt; NethServer se retiró
   por completo. Ejecutado por mí.
4. **Sin cortes:** las migraciones se hicieron manteniendo los servicios activos en paralelo y
   apagando el antiguo solo cuando el nuevo estaba funcionando correctamente. No hubo corte en
   ningún servicio.
5. **Verificación:** SPF, DKIM y DMARC se mantuvieron después de la migración sin problemas.
   No recuerdo con exactitud el orden ni la duración de cada parte, y no hubo formación formal
   a usuarios.

## 5. Resultado y estado

- **Correo:** varios centenares de usuarios migrados de Exchange a Kerio Connect con la herramienta del
  fabricante (mi coordinación y tutoría); listas, contactos y MX siguen gestionándose en el
  ADDC y el DNS, con el MX configurado en los DNS Technitium y en los de los ADDC.
- **DNS:** los 3 servidores DNS centrales (tecnologías distintas) quedaron unificados en
  Technitium DNS, con las zonas migradas; ejecutado por mí.
- **DMZ:** DHCP en el gateway Juniper y proxy inverso en Nginx Proxy Manager con certificados
  Let's Encrypt automáticos; NethServer retirado por completo; ejecutado por mí. Servicios
  publicados: correo, nube, web y FTP (web).
- **Mejoras observadas:**
  - se actualizaron servicios que llevaban años sin actualizarse y se introdujeron sistemas
    modernos;
  - mejora en ciberseguridad y en el manejo de los servicios;
  - automatización de los certificados TLS (con NethServer se hacía a mano);
  - eliminación de errores provocados por servicios antiguos no documentados;
  - más rapidez en la toma de decisiones y resolución de problemas, y menos tiempo de gestión.
- **Continuidad en mi empresa actual:** aplico el mismo enfoque (migración de servicios a un
  dominio nuevo y actualización de sistemas).
- **Estado actual en la empresa donde se implantó:** ya no formo parte de ella y no confirmo si
  todo el conjunto sigue en producción.

## 6. Qué haría distinto / próximos pasos

1. **Dejar documentado el procedimiento en paralelo** (orden, comprobaciones antes de apagar lo
   antiguo y fechas): funcionó bien y es la mejor defensa ante una incidencia.
2. **Verificar antes de migrar** qué datos viajan con la herramienta de Kerio (solo buzones) y
   confirmar que contactos, lista global y alias quedan bien en ADDC/DNS.
3. **Formación breve a usuarios** sobre webmail/cliente y cambios visibles.
4. **Incluir SPF/DKIM/DMARC y antispam en la lista de verificación post-migración**, aunque se
   mantuvieron sin problemas.
5. **Diagrama y runbook** de Technitium (zonas, bloqueo de anuncios), NPM (certificados Let's
   Encrypt, servicios publicados) y gateway, para que no dependa de una persona.
6. **Dejar documentado el antes/después de la DMZ** (DHCP en Juniper, proxy en NPM, retirada de
   NethServer) y del DNS (zonas y MX en Technitium y ADDC).
