# Conciliación bancaria — Siegfried Colombia

**Estado:** levantamiento técnico y funcional para estimación, 14 de diciembre de 2026. Columnas y tipos físicos verificados el 31 de diciembre de 2026. No constituye un diseño aprobado ni una implementación productiva.

## 1. Resumen ejecutivo

El objetivo es automatizar la identificación, aplicación y conciliación de pagos de clientes, reduciendo la operación manual de Cartera. El levantamiento identificó cuatro fuentes SAP replicadas en Databricks que cubren la base de lectura. La integración nueva principal propuesta es una interfaz SAP equivalente a F-28, sujeta a confirmar la compensación bancaria y la validación de saldos vigentes. No se presupone el desarrollo de nuevas extracciones SAP.

## 2. Proceso actual y solución propuesta

1. Tesorería obtiene el extracto bancario y lo incorpora a SAP mediante el proceso existente MultiCash; no se propone reemplazarlo.
2. Cartera consulta movimientos bancarios (FBL3N), identifica el NIT en el texto y busca los códigos SAP del cliente.
3. El KAM (Key Account Manager) recibe del cliente el soporte de pago (PDF/Excel), con referencias de facturas, importes y descuentos, devoluciones o retenciones declarados. Actualmente se intercambia por correo.
4. Cartera selecciona partidas abiertas (equivalente a FBL5N / selección en F-28), contrasta el soporte y determina diferencias.
5. Se contabiliza el recibo DZ y se aplican/compensan partidas. Las diferencias justificadas pueden permanecer abiertas; los cruces posteriores con notas de crédito deben delimitarse.
6. Se generan reportes de recaudo y se compara con la proyección.

La aplicación propuesta recupera pagos y clientes automáticamente, permite al KAM cargar y validar soportes, extrae datos del documento (IA/OCR opcional), propone el matching por referencia, aplica reglas autorizadas, permite revisión/aprobación de Cartera y envía la contabilización a SAP. El comprobante sigue siendo necesario para conocer la intención de pago: el movimiento bancario y las partidas abiertas no indican por sí solos qué facturas quiso pagar el cliente. La carga directa por el cliente es una alternativa no aprobada.

## 3. Fuentes Databricks

Catálogo y esquema de las fuentes base: `devl_siegfried_col.devl_col`. Los campos a continuación corresponden al levantamiento de esquemas y muestras realizado en conversación; la equivalencia funcional completa con SAP requiere pruebas.

| Tabla | Necesidad | Estado |
|---|---|---|
| sap_p1a_bsis | Movimientos de cuentas contables, importe, asignación, texto bancario | Estructura y muestras disponibles |
| sap_p1a_bsid | Partidas abiertas, referencias, importes y condiciones de pronto pago | Estructura y muestras disponibles |
| sap_p1a_kna1 | Maestro general SAP, NIT y múltiples códigos de cliente | Estructura y relación NIT–códigos observadas |
| sap_p1a_knb1 | Datos del cliente por sociedad, condiciones y restricciones contables | Estructura, contenido e historial revisados; complementaria |
| maestros.mae_clientes | Maestro comercial complementario: responsable, canal y región | Cruce normalizado 408/421; responsable único 236/421; ver sección 11 |

### Campos relevantes

| Fuente | Campos |
|---|---|
| BSIS | BUKRS, HKONT, BELNR, GJAHR, BUZEI, BLDAT, BUDAT, VALUT, WRBTR, WAERS, ZUONR, BLART, SGTXT, SHKZG, AUGBL, AUGDT |
| BSID | BUKRS, KUNNR, BELNR, GJAHR, BUZEI, XBLNR, BLART, WRBTR, WAERS, BLDAT, BUDAT, ZFBDT, ZTERM, ZBD1P, ZBD2P, ZBD1T, ZBD2T, SHKZG, SGTXT, ZUONR, AUGBL |
| KNA1 | KUNNR, STCD1, STCD2, NAME1, NAME2, ORT01, REGIO, LOEVM |
| KNB1 | KUNNR, BUKRS, ZTERM, ZWELS, AKONT, ZAHLS, LOEVM, SPERR |

QSSKZ no existe en KNB1, pero sí en BSIS y BSID. Falta confirmar si llega con datos y verificar el contrato de API con el equipo SAP.

### Tipos físicos verificados (31 de diciembre de 2026)

Obtenidos de `information_schema.columns`. Todas las columnas admiten nulos: la réplica no declara llaves obligatorias.

| Tabla | Columnas totales | Tipos de los campos relevantes |
|---|---:|---|
| sap_p1a_bsis | 108 | `string`: MANDT, BUKRS, HKONT, GJAHR, BUZEI, BLDAT, BUDAT, VALUT, WRBTR, DMBTR, WAERS, ZUONR, BLART, SGTXT, SHKZG, AUGBL, AUGDT, QSSKZ; `bigint`: BELNR |
| sap_p1a_bsid | 208 | `int`: MANDT, BELNR, GJAHR, BUZEI, ZBD1P, ZBD2P, ZBD1T, ZBD2T, HKONT; `string`: BUKRS, KUNNR, XBLNR, BLART, WAERS, ZTERM, SHKZG, SGTXT, ZUONR, AUGBL, AUGDT, QSSKZ; `double`: WRBTR, DMBTR; `date`: BLDAT, BUDAT, ZFBDT |
| sap_p1a_kna1 | 165 | `string`: MANDT, KUNNR, STCD1, STCD2, NAME1, NAME2, ORT01, REGIO, LOEVM |
| sap_p1a_knb1 | 82 | `int`: MANDT; `string`: KUNNR, BUKRS, ZTERM, ZWELS, AKONT, ZAHLS, LOEVM, SPERR |
| mae_clientes | 23 | `string`: id_cliente, nit_sap, NIT, ENCARGADO_COMERCIAL, PAGADOR, ID_DESTINATARIO, RAZON_SOCIAL |

Consecuencias para quien lea estas tablas:

- **Importes.** En BSIS, `WRBTR` y `DMBTR` son texto: convertir a decimal exacto y rechazar lo que no convierta; confirmar antes el formato (separadores y signo). En BSID son `double`: convertir a decimal con la escala de la moneda y no sumar en punto flotante.
- **Fechas.** En BSIS son texto; en BSID, `BLDAT`, `BUDAT` y `ZFBDT` son `date`. Confirmar el formato del texto y tratar `00000000` y vacío como nulo.
- **Número de documento.** `BELNR` es numérico en ambas tablas, así que la réplica ya no conserva los ceros iniciales. Para mostrarlo o enviarlo a SAP, completar a 10 dígitos. En BSID es `int`, que llega solo hasta 2.147.483.647: comprobar que no falten documentos con numeración mayor.
- **Uniones entre BSIS y BSID.** `MANDT`, `HKONT`, `GJAHR` y `BUZEI` son texto en BSIS y enteros en BSID; normalizar ambos lados.
- **Pronto pago.** `ZBD1P` y `ZBD2P` son enteros. Un porcentaje con decimales (por ejemplo, 2,5) no cabe en ese tipo: contrastar con SAP antes de calcular descuentos.
- **Llave candidata.** `MANDT + BUKRS + GJAHR + BELNR + BUZEI`. Falta comprobar en los datos que no se repita ni traiga nulos.

### Capa intermedia prevista

Entre estas tablas y la aplicación habrá un datalake alimentado por jobs propios. Su esquema aún no está definido. La aplicación debe depender de un contrato propio, con catálogo, esquema, tabla y columnas configurables, y no directamente de las tablas replicadas. Conviene resolver las conversiones anteriores en esos jobs. Los jobs y las tablas actuales no se modifican.

### ERD lógico de las fuentes

Los tipos de este diagrama son los lógicos esperados; los físicos están en la tabla anterior.

```mermaid
erDiagram
    BSIS {
        string BUKRS
        string HKONT
        string BELNR
        string GJAHR
        string BUZEI
        string ZUONR
        string SGTXT
        decimal WRBTR
        string WAERS
        string BLART
    }
    KNA1 {
        string KUNNR
        string STCD1
        string NAME1
    }
    BSID {
        string BUKRS
        string KUNNR
        string BELNR
        string GJAHR
        string BUZEI
        string XBLNR
        decimal WRBTR
        string WAERS
        string ZTERM
        string ZFBDT
        decimal ZBD1P
        decimal ZBD2P
        int ZBD1T
        int ZBD2T
    }
    KNB1 {
        string KUNNR
        string BUKRS
        string ZTERM
        string AKONT
        string SPERR
    }
    MAE_CLIENTES {
        string id_cliente
        string nit_sap
        string ENCARGADO_COMERCIAL
    }
    KNA1 }o..o{ MAE_CLIENTES : "codigo normalizado"
    KNA1 ||--o{ BSID : "KUNNR"
    KNA1 ||--o{ KNB1 : "KUNNR"
    KNB1 o|--o{ BSID : "KUNNR + BUKRS"
    BSIS }o..o{ KNA1 : "NIT extraido de SGTXT"
```

Relaciones lógicas propuestas, no FK físicas verificadas. El NIT no es único por código SAP; normalizar sin perder ceros ni dígito de verificación. MANDT existe en las cuatro tablas SAP; incluirlo en la llave. La identidad documental debe conservar mandante, sociedad, ejercicio, documento y posición.

## 4. Evidencia de los procesos existentes

- Se observó actualización diaria en los historiales Delta. BSID y KNB1 se actualizan mediante un proceso de carga masiva de datos SAP; las tablas consolidadas de Cartera y Bancos tienen sus propios Jobs.
- En las cinco fechas revisadas, BSID y dm_cartera presentaron igual cantidad de filas; la última muestra contenía 17.068 partidas abiertas. Los notebooks revisados muestran el uso de datos SAP replicados en ambas consolidaciones.
- Los movimientos incluyen clases EB, AT y DZ. La clase por sí sola no identifica un pago válido: se observó un AT asociado a IVA. Aplicar cuentas autorizadas, sociedad, signo, estado y reglas de negocio.
- Se observaron facturas RV y otras clases de partidas abiertas. Confirmar tratamiento de RN, KY, DG, DZ y demás con Cartera/SAP.
- Existen porcentajes y plazos de pronto pago por partida. Priorizar BSID sobre el valor maestro KNB1; validar fecha base, elegibilidad, moneda, base de descuento y reglas de SAP.
- El notebook de bancos utiliza un Excel de SharePoint para configuración; no se observó que este archivo aporte los movimientos bancarios. El origen técnico de la réplica SAP y su autonomía siguen por confirmar. El historial indica ejecuciones recurrentes, no prueba programación autónoma.
- Las tablas consolidadas tesoreria.dm_cartera y tesoreria.estado_bancos son útiles para reportes, pero no exponen todos los identificadores y campos de la réplica original. Se propone leer las tablas base.
- No se pudo consultar el linaje de system.access por permisos; un Job de Cartera no fue accesible directamente. Se usaron historiales y notebooks exportados. La búsqueda de rutinas SQL relacionadas con F-28 no devolvió filas; no demuestra inexistencia de una API.

## 5. Arquitectura propuesta

```mermaid
flowchart TD
    T[Tesoreria / MultiCash existente] --> SAP[SAP]
    SAP --> R[Replica existente en Databricks]
    R --> B[BSIS - movimientos]
    R --> C[KNA1 - identidad]
    R --> P[BSID - partidas]
    R --> K[KNB1 - condiciones]
    B --> M[Motor de conciliacion]
    C --> M
    P --> M
    K --> M
    R --> MC[mae_clientes - maestro comercial]
    MC --> M
    S[KAM - soporte PDF o Excel] --> M
    G[Reglas autorizadas] --> M
    M --> A[Revision y aprobacion de Cartera]
    A --> V[Validacion vigente en SAP]
    V --> F[Interfaz equivalente a F-28]
    F --> SAP
    R --> D[Consolidaciones y reportes existentes]
```

Databricks como lectura masiva (SQL Warehouse, identidad de servicio, mínimo privilegio); persistencia operativa propuesta en PostgreSQL o Lakebase según infraestructura aprobada; SAP permanece sistema oficial contable. No se propone escribir en tablas replicadas ni reemplazar los Jobs existentes. No se ha identificado necesidad de escritura en SharePoint para los dos flujos analizados; confirmar consumidores y dependencias.

## 6. Modelo operativo preliminar

```mermaid
erDiagram
    PAGO_BANCARIO ||--o{ CONCILIACION : origina
    CONCILIACION ||--o{ CONCILIACION_CLIENTE : incluye
    CLIENTE_SAP ||--o{ CONCILIACION_CLIENTE : identifica
    CONCILIACION ||--o{ SOPORTE_PAGO : respalda
    SOPORTE_PAGO ||--o{ SOPORTE_DETALLE : declara
    CONCILIACION ||--o{ CONCILIACION_DETALLE : aplica
    PARTIDA_ABIERTA ||--o{ CONCILIACION_DETALLE : referencia
    CONCILIACION_DETALLE ||--o{ AJUSTE : desglosa
    CODIGO_RESIDUAL o|--o{ AJUSTE : clasifica
    REGLA_VERSION o|--o{ AJUSTE : justifica
    CONCILIACION ||--o{ INTENTO_CONTABILIZACION : registra
    CONCILIACION ||--o{ EVENTO_AUDITORIA : traza
```

| Entidad propuesta | Responsabilidad |
|---|---|
| PAGO_BANCARIO | Identidad SAP, cuenta, asignación, monto, moneda, fecha, texto y estado |
| CLIENTE_SAP | Referencia a código SAP y NIT |
| CONCILIACION_CLIENTE | Permitir varios códigos de un mismo cliente dentro del proceso |
| SOPORTE_PAGO / SOPORTE_DETALLE | Archivo, hash, origen, referencias y valores declarados |
| PARTIDA_ABIERTA | Referencia documental SAP y snapshot al momento de decidir |
| CONCILIACION / DETALLE | Estado, importe, partidas seleccionadas y aplicación |
| AJUSTE / CODIGO_RESIDUAL / REGLA_VERSION | Descuentos, retenciones, devoluciones, acuerdos y diferencias con trazabilidad de reglas |
| INTENTO_CONTABILIZACION | Clave de idempotencia, solicitud, respuesta, documento SAP y estado |
| EVENTO_AUDITORIA | Usuario, fecha, acción, versiones y aprobaciones |

Modelo conceptual, no obliga a replicar físicamente maestros ni partidas completas. La cardinalidad de pagos y soportes debe validarse; impedir doble aplicación concurrente. Usar decimales exactos y moneda, no floats.

## 7. Contrato SAP pendiente (equivalente a F-28)

Solicitar al equipo SAP una interfaz soportada para contabilización de pago con aplicación/compensación, no únicamente creación de documento contable. REST/OData preferible si disponible; RFC/BAPI u otra alternativa soportada por SAP sujeto a evaluación.

- Cabecera: sociedad, fechas documento/contabilización/valor, clase DZ, moneda, referencia, texto, cuenta bancaria, importe, asignación.
- Partidas: código cliente, sociedad, ejercicio, documento, posición, importe aplicado, descuentos, retenciones y residual con código/texto según corresponda.
- Resultado: estado, número de documento, sociedad, ejercicio, documentos de compensación, mensajes estructurados.
- Confirmar si la compensación banco–DZ requiere una operación separada y si SAP valida/recalcula descuentos y retenciones.
- Validación de partidas vigentes antes de contabilizar, prevención de doble envío, idempotencia, consulta de resultado tras timeout, reversión y auditoría.
- Ambientes QA, identidad técnica, autenticación, conectividad, permisos y contrato de errores.
- No se ha confirmado una API existente. La ausencia de rutinas SQL no demuestra que no exista fuera de Databricks.

## 8. Pendientes de negocio e integración

| Pendiente | Criterio de cierre |
|---|---|
| API F-28 | Contrato probado en QA con pago, aplicación, residual y compensación |
| Vigencia de saldos | SLA de réplica acordado; validación en tiempo real si necesaria |
| Filtros de movimientos | Cuentas, clases, sociedad, signo y estado aprobados; comparar contra FBL3N |
| Partidas | Comparar casos reales contra FBL5N/F-28; verificar signos, escalas monetarias, fechas y claves |
| Maestro comercial | Cruce normalizado validado; confirmar rol KAM, identidad, periodicidad y gestión de excepciones (sección 11) |
| Acuerdos comerciales | Fuente oficial, vigencia, prioridad, autorizaciones; parametrizar solo si corresponde |
| Retenciones | Fuente oficial, tipos, bases, umbrales, tasas y responsable de cálculo |
| Códigos residuales | Catálogo oficial; notebook interpreta prefijos 01–14 y otros como 99; 02 devoluciones y 04 acuerdos mencionados, confirmar definición completa |
| Ingesta y SharePoint | Confirmar origen, automatización y continuidad sin intervención de Cartera |
| Reportes | Alcance de recibos, recaudo diario, proyección mensual y cruces posteriores |
| Seguridad | Gestionar secretos fuera del código, rotar credenciales expuestas, permisos mínimos y auditoría |

## 9. Consultas de verificación de solo lectura

Ejecutar en Databricks SQL o notebook SQL (agregar %sql solo cuando corresponda).

```sql
DESCRIBE TABLE devl_siegfried_col.maestros.mae_clientes;
DESCRIBE HISTORY devl_siegfried_col.maestros.mae_clientes LIMIT 5;

DESCRIBE TABLE devl_siegfried_col.devl_col.sap_p1a_bsis;
DESCRIBE TABLE devl_siegfried_col.devl_col.sap_p1a_bsid;
DESCRIBE TABLE devl_siegfried_col.devl_col.sap_p1a_kna1;
DESCRIBE TABLE devl_siegfried_col.devl_col.sap_p1a_knb1;

SELECT BLART, COUNT(*) AS cantidad
FROM devl_siegfried_col.devl_col.sap_p1a_bsis
GROUP BY BLART;

SELECT BLART, COUNT(*) AS cantidad
FROM devl_siegfried_col.devl_col.sap_p1a_bsid
GROUP BY BLART;

SELECT ZTERM, ZBD1P, ZBD2P, ZBD1T, ZBD2T, COUNT(*) AS cantidad
FROM devl_siegfried_col.devl_col.sap_p1a_bsid
WHERE BLART = 'RV'
GROUP BY ZTERM, ZBD1P, ZBD2P, ZBD1T, ZBD2T;

SELECT routine_schema, routine_name, routine_type
FROM devl_siegfried_col.information_schema.routines
WHERE LOWER(routine_name) RLIKE
  'sap|f28|f_28|bapi|payment|pago|recaudo|clearing|compens|contabil';
```

## 10. Conclusión para estimación

Cuatro fuentes SAP base disponibles; KNB1 es complementaria. Se incorpora mae_clientes como quinta fuente comercial, con cobertura parcial de responsables (sección 11). Presupuestar una integración principal de escritura SAP, con contingencia para consulta vigente y compensación separada si el contrato lo exige. Mantener explícitos los pendientes funcionales y no asumir que los datos replicados son suficientes para contabilizar sin controles de vigencia.

Documento consolidado a partir del levantamiento de diciembre de 2026, inventario de tablas, historiales Delta, notebooks y resultados de consultas compartidos durante el análisis. Por tratarse de un repositorio público, no se incluyen archivos originales, credenciales, datos individuales de clientes, identificadores de infraestructura ni enlaces internos. Las decisiones de arquitectura y modelo operativo son propuestas para revisión.


## 11. Validación del maestro comercial (14 de diciembre de 2026)

Se incorpora `devl_siegfried_col.maestros.mae_clientes` como quinta fuente complementaria, con cobertura parcial para asignación comercial.

### Relación y cobertura

El cruce directo de `BSID.KUNNR` con `mae_clientes.id_cliente` encontró solo 1 de 421 códigos de clientes con partidas abiertas en CO1B/CO1E. Al normalizar espacios y ceros iniciales, se obtuvieron 408 coincidencias (96,91%) y 13 sin coincidencia. Conservar los códigos originales para las operaciones SAP; utilizar la normalización solo como clave de comparación y comprobar colisiones.

| Indicador | Cantidad | % sobre 421 |
|---|---:|---:|
| Códigos de cliente en cartera | 421 | 100% |
| Encontrados en maestro comercial | 408 | 96,91% |
| Sin coincidencia en maestro | 13 | 3,09% |
| Responsable comercial único | 236 | 56,06% |
| Múltiples responsables | 4 | 0,95% |
| Sin responsable válido (incluye los 13 sin coincidencia) | 181 | 42,99% |

Los conteos corresponden a códigos de cliente distintos normalizados, no necesariamente a NIT únicos ni a pagos. Entre los 408 códigos encontrados, 168 carecen de responsable válido. Se excluyeron valores vacíos, VENTAS DE GERENCIA y CLIENTES INACTIVOS; confirmar otros valores genéricos con negocio.

### Campos y responsabilidad

- `id_cliente`: relación lógica con KUNNR.
- `nit_sap`, `NIT`: identificación tributaria; verificar equivalencia y normalización.
- `ENCARGADO_COMERCIAL`: candidato a KAM; equivalencia funcional y mapeo a identidad de usuario pendientes.
- `PAGADOR`, `ID_DESTINATARIO`, `RAZON_SOCIAL`, `ENCARGADO_REGIONAL`, `COORDINADOR`, `DES_CANAL`, `REGION`, `GRUPO`, `CLASIFICACION_DE_CLIENTE`: contexto comercial.
- Última escritura observada en la revisión del historial: 7 de diciembre de 2026; no se identificó un Job automático ni se confirmó su periodicidad.

### Asignación propuesta

- Responsable único: candidato a asignación automática, previa confirmación del rol KAM y su identidad.
- Múltiples responsables: resolución manual por Cartera o mediante reglas comerciales aprobadas.
- Sin responsable: cola de asignación manual o matriz complementaria administrada por Cartera.
- Si un NIT agrupa varios códigos SAP con responsables distintos, resolver la asignación a nivel de pago y soporte antes de notificar. No asumir que 56,06% de los pagos se asignarán automáticamente.

```mermaid
flowchart LR
    B[BSIS - pago bancario] -->|NIT extraido| K[KNA1 - cliente SAP]
    K -->|KUNNR| P[BSID - partidas abiertas]
    K -->|KUNNR| C[KNB1 - condiciones por sociedad]
    K -->|Codigo normalizado| M[maestros.mae_clientes - responsable comercial]
    M --> U{Responsable unico y validado}
    U -->|Si| A[Asignacion automatica candidata]
    U -->|No| R[Revision y asignacion por Cartera]
```

### Consulta reproducible de cobertura

```sql
WITH cartera AS (
    SELECT DISTINCT
        REGEXP_REPLACE(TRIM(CAST(KUNNR AS STRING)), '^0+', '') AS codigo
    FROM devl_siegfried_col.devl_col.sap_p1a_bsid
    WHERE BUKRS IN ('CO1B', 'CO1E')
),
maestro AS (
    SELECT
        REGEXP_REPLACE(TRIM(CAST(id_cliente AS STRING)), '^0+', '') AS codigo,
        COUNT(DISTINCT CASE
            WHEN TRIM(ENCARGADO_COMERCIAL) <> ''
             AND UPPER(TRIM(ENCARGADO_COMERCIAL)) NOT IN (
                 'VENTAS DE GERENCIA', 'CLIENTES INACTIVOS'
             )
            THEN UPPER(TRIM(ENCARGADO_COMERCIAL))
        END) AS responsables
    FROM devl_siegfried_col.maestros.mae_clientes
    GROUP BY 1
)
SELECT COUNT(*) AS total_clientes,
       COUNT_IF(m.codigo IS NOT NULL) AS en_maestro,
       COUNT_IF(m.responsables = 1) AS con_responsable,
       COUNT_IF(m.responsables > 1) AS multiples_responsables,
       COUNT_IF(COALESCE(m.responsables, 0) = 0) AS sin_responsable
FROM cartera c
LEFT JOIN maestro m ON c.codigo = m.codigo;
```

Pendientes: confirmar que ENCARGADO_COMERCIAL corresponde al KAM, frecuencia y origen del maestro, reglas para pagadores/destinatarios, identidad de usuarios y tratamiento de excepciones. La quinta fuente complementa, no sustituye, KNA1.
