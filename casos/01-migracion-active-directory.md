# Caso 01 — Migración de Active Directory entre bosques y AD Migration Studio

**Periodo:** 2026 · **Papel:** diseño, desarrollo, pruebas, ejecución de la migración y
validación posterior · **Estado:** herramienta publicada (v2.5.0); migración real ejecutada con
la v2.4.0 el 16/12/2026

**Repositorio:** <https://github.com/ricardmbh/ad-object-migrator> (MIT) ·
**Caso de estudio público:** <https://github.com/ricardmbh/ad-object-migrator/blob/main/docs/caso-de-estudio.md> ·
**Release v2.5.0:** <https://github.com/ricardmbh/ad-object-migrator/releases/tag/v2.5.0>

## Contexto y restricciones

La organización tenía que pasar a un bosque nuevo de Active Directory. En ese escenario no
viajan los SID, los perfiles de usuario ni las ACL de NTFS; lo que sí se puede reconstruir es la
estructura lógica: unidades organizativas, contactos, grupos de seguridad y distribución,
usuarios y sus membresías.

- **Escala:** estructura amplia de OU, contactos (incluidas listas de distribución y terceros),
  grupos, usuarios y membresías en origen.
- **Herramientas:** sin presupuesto para una suite comercial; destino Windows Server con
  PowerShell 5.1 y el módulo `ActiveDirectory` de RSAT.
- **Alcance:** solo estructura lógica. No se migran perfiles, contraseñas de origen, SIDHistory,
  GPO, ACL de recursos compartidos, buzones ni equipos unidos al dominio.
- **Seguridad y trazabilidad:** sin credenciales guardadas en scripts; verificación previa en
  solo lectura, informe por objeto y posibilidad de deshacer lo creado.

## Problema

Recrear a mano toda esa estructura de OU, contactos, usuarios, grupos y membresías era
inviable en el tiempo disponible y, sobre todo, propenso a errores silenciosos. Los casos de
mayor riesgo eran los nombres con caracteres especiales o comas escapadas en los DN, los
`sAMAccountName` que chocan al truncarse a 20 caracteres, los contactos que son miembros de
grupos de distribución, los grupos integrados cuyo nombre cambia con el idioma del servidor, las
OU protegidas contra borrado accidental, los objetos heredados de Exchange/IIS que no deben
viajar y la ausencia de un informe claro de qué se creó, qué se omitió y por qué.

## Decisiones

| Alternativa | Decisión |
|---|---|
| **ADMT u otra herramienta con confianza entre bosques** | Aporta SIDHistory, pero añade confianza, más configuración y un alcance mayor del necesario. |
| **Recreación manual con ADUC o scripts sueltos** | No es repetible, no deja evidencia homogénea y multiplica los errores silenciosos. |
| **Suite comercial de migración** | Coste y licenciamiento no asumibles. |
| **Script propio en PowerShell (elegido)** | Control total del alcance, coste cero de licencias, salida auditable y repetible; el precio fue asumir el esfuerzo de diseño y pruebas. |

Decisiones de diseño clave:

- **Un único `ps1` con lógica pura separada:** se copia, se lee y se audita; las reglas de
  negocio se prueban sin dominio ni módulo AD.
- **Caché CSV intermedia:** se extrae una vez y se puede simular o importar varias veces con la
  misma foto.
- **Saneado de SAM, CN y DN:** respeta límites de Active Directory y registra cada cambio.
- **Dos pasadas (objetos y después membresías):** evita depender del orden con grupos anidados,
  contactos o referencias cruzadas.
- **`-WhatIf` real, informe por objeto y transcript:** cada objeto termina en `OK`, `Omitido`,
  `Simulado` o `Error`, con motivo.
- **Rollback de lo creado:** si la importación se aborta, se desprotegen las OU creadas y se
  borran en orden inverso.
- **Contraseña solo en memoria:** se pide como `SecureString`, se valida contra la política real
  del destino y se obliga a cambiarla en el siguiente inicio de sesión.
- **Exclusiones y grupos integrados por SID:** se excluyen objetos de sistema, de Exchange/IIS y
  grupos críticos; los grupos integrados se resuelven por RID/SID para no depender del idioma.
- **Un CN por OU:** contactos, grupos y usuarios comparten espacio de nombres.

## Ejecución y validación

| Fase | Qué se hizo |
|---|---|
| 0. Inventario y auditoría | Extracción en solo lectura de OU, contactos, grupos, usuarios y membresías; inventario de objetos de rol heredados. |
| 1. Desarrollo y pruebas | Script único, funciones puras, 143 pruebas Pester con mocks de AD, PSScriptAnalyzer y CI en GitHub Actions. |
| 2. Laboratorio aislado | Dos bosques sintéticos (`origen.test` / `destino.test`) en Proxmox con red aislada; fase base y fase enriquecida con integrados por SID, colisión de CN y señuelos Exchange/IIS. |
| 3. Migración real (v2.4.0) | Extracción, simulación e importación; informe por objeto y validación en destino. |
| 4. Limpieza controlada | Respaldo JSON, plan, confirmación, borrado por DN exacto y verificación posterior de los objetos obsoletos retirados (grupos y cuentas), con 0 errores. |
| 5. Validación y mejora | Verificación de solo lectura del destino; conversión de hallazgos en la v2.5.0; comprobación de solo lectura en el origen real. |

**Resultados:**

- Migración real del 16/12/2026 con la v2.4.0: **la mayoría de los objetos en `OK`**, omisiones esperadas y
  **un `Error`**, identificado como un objeto de sistema de Exchange y excluido en la v2.5.0.
- Verificación posterior: **sin fallos y con 2 avisos explicados**.
- v2.5.0: 143 pruebas Pester, CI en verde, laboratorio sintético con 64 `OK` + 2 `Omitido`,
  rollback 42/42; comprobación de solo lectura en el origen real (todas las membresías con
  `MemberSid` resuelto), sin objetos Exchange/IIS restantes ni membresías huérfanas.

## Límites declarados

- La v2.5.0 **no se ha probado de extremo a extremo en producción**: se validó en laboratorio
  sintético y con una comprobación de solo lectura frente al origen real.
- No migra perfiles, contraseñas, SIDHistory, ACL, GPO ni buzones.
- El mapeo `builtin:RID` está cubierto con pruebas y mocks porque AD rechaza anidar un grupo
  `Builtin` en un grupo `DomainLocal`.

## Qué haría distinto

1. Hacer la comprobación de solo lectura en el origen real **antes** de la migración, no
   después.
2. Filtrar desde el primer día los objetos de sistema y grupos integrados que no deben viajar, y
   resolver los integrados por SID desde el diseño inicial.
3. Reservar CN por OU y comprobar colisiones entre clases antes de crear objetos.
4. Evitar cuentas habilitadas con contraseña compartida: habilitar por lotes o generar una
   contraseña por usuario.
5. Detectar cuentas de servicio y privilegiadas por `servicePrincipalName` o delegación y
   tratarlas aparte.
6. Cifrar o restringir la caché local desde el inicio.

## Enlaces

- Repositorio: <https://github.com/ricardmbh/ad-object-migrator>
- Caso de estudio público: <https://github.com/ricardmbh/ad-object-migrator/blob/main/docs/caso-de-estudio.md>
- Release v2.5.0: <https://github.com/ricardmbh/ad-object-migrator/releases/tag/v2.5.0>
- Arquitectura: <https://github.com/ricardmbh/ad-object-migrator/blob/main/docs/arquitectura.md>
- Auditoría: <https://github.com/ricardmbh/ad-object-migrator/blob/main/docs/auditoria.md>
