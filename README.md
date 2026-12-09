# 🏥 OSPeCon – Tablero de Control y Data Warehouse para Gestión de Salud

![Looker Studio](https://img.shields.io/badge/Looker%20Studio-4285F4?logo=looker&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![Data Warehouse](https://img.shields.io/badge/Data%20Warehouse-6B7280?logo=databricks&logoColor=white)

Tablero interactivo en **Looker Studio** respaldado por consultas **SQL (MySQL / MariaDB)** y un **Modelo Dimensional (Data Warehouse)** diseñado bajo metodología Kimball para el seguimiento operativo de centros de atención médica, turnos, recetas digitales con validación QR y afiliados.

Proyecto académico grupal desarrollado para la materia **Análisis y Exploración de Datos** de la Tecnicatura Superior en Ciencias de Datos e Inteligencia Artificial (**IFTS N°33**).

---

## 🔗 Acceso Rápido

* 🌐 **[Explorar Dashboard Interactivo en Looker Studio](https://datastudio.google.com/reporting/436d9771-f5bd-4a58-85e5-0e81d2ac7f9f)**
* 📄 **[Ver Informe Técnico Completo (PDF)](./docs/TP_Integrador_OSPeCon.pdf)**

---

## 🎯 Objetivo del Proyecto

Transformar una base de datos transaccional normalizada (`db_ospecon`) en un modelo analítico eficiente (`dw_ospecon`) que permita monitorear el cumplimiento de metas operativas de la obra social (simulando el caso de **OSPeCon**):

* **Meta Turnos:** Reducir en un **40%** el tiempo de espera promedio inicial (de 30,0 días estimados antes de la plataforma a menos de 18 días).
* **Meta Recetas:** Digitalizar el **100%** de las recetas emitidas mediante validación por código QR.

---

## 🏗️ Arquitectura y Modelado de Datos

### 1. Modelo Transaccional (`db_ospecon` - OLTP)
Base relacional normalizada en 3FN compuesta por 9 tablas (`AFILIADOS`, `EMPRESAS`, `TURNOS`, `MEDICOS`, `ESPECIALIDADES`, `CENTROS_ATENCION`, `RECETAS`, `DETALLE_RECETA`, `MEDICAMENTOS`) con datos operativos simulados entre febrero y octubre de 2026.

![Modelo Transaccional](./img/diagramas/modelo_transaccional.png)

### 2. Modelo Dimensional (`dw_ospecon` - OLAP)
Para optimizar las consultas analíticas sin sobrecargar el sistema transaccional, se diseñó un **Esquema en Constelación** (dos tablas de hechos que comparten dimensiones conformadas):

* **Tablas de Hechos (`FACT`):**
  * `FACT_TURNOS`: Granularidad por turno solicitado (métricas: `cantidad_turnos`, `dias_espera`).
  * `FACT_DETALLE_RECETA`: Granularidad por medicamento recetado (métricas: `cantidad_medicamento`, `dias_validacion_retiro`, `es_validada_qr`).
* **Dimensiones Conformadas (`DIM`):** `DIM_FECHA` (rol múltiple), `DIM_AFILIADOS`, `DIM_MEDICOS`, `DIM_CENTRO_ATENCION`, `DIM_ESTADO`, `DIM_CANAL` y `DIM_MEDICAMENTOS`.

![Modelo Dimensional](./img/diagramas/modelo_dimensional.png)

*(Nota: Se aplicaron criterios de privacidad por diseño en cumplimiento con la Ley N° 26.529 de Derechos del Paciente y la Ley N° 25.326 de Protección de Datos Personales, omitiendo DNI, nombres, correos y teléfonos en el Data Warehouse y en el tablero).*

---

## 📊 Estructura del Dashboard (5 Páginas + Anexo)

1. **Visión General:** Resumen ejecutivo de KPIs principales contra meta, mapa de turnos por ciudad y evolución mensual de adopción digital.
2. **Turnos y Esperas:** Análisis de demoras por especialidad, evolución mensual de solicitudes, turnos pendientes de asignación y espera por canal.
3. **Sedes y Médicos:** Carga operativa por centro de atención, distribución de médicos por especialidad y estado de turnos por área médica.
4. **Recetas y Medicamentos:** Top 10 medicamentos más recetados, tiempo promedio de validación a retiro y porcentaje de validación QR por sede y especialidad.
5. **Afiliados y Ausentismo:** Tasa de ausentismo global, altas históricas de afiliados por año (2019–2026), distribución por ciudad y por empresa constructora.
6. **Anexo de Datos:** Tablas base de respaldo del modelo.

### Vista Previa del Tablero

| Visión General | Turnos y Esperas |
| :---: | :---: |
| ![Visión General](./img/dashboard/01_vision_general.png) | ![Turnos y Esperas](./img/dashboard/02_turnos_esperas.jpg) |

| Sedes y Médicos | Recetas y Medicamentos |
| :---: | :---: |
| ![Sedes y Médicos](./img/dashboard/03_sedes_medicos.jpg) | ![Recetas y Medicamentos](./img/dashboard/04_recetas_medicamentos.jpg) |

| Afiliados y Ausentismo | Anexo de Datos |
| :---: | :---: |
| ![Afiliados y Ausentismo](./img/dashboard/05_afiliados_ausentismo.jpg) | ![Anexo de Datos](./img/dashboard/06_anexo_datos.jpg) |

---

## 💡 Principales Hallazgos e Indicadores

* **Meta de espera superada:** El tiempo promedio de espera bajó de 30,0 a **14,45 días**, logrando una **reducción real del 51,83%** (superando ampliamente la meta del 40%).
* **Adopción digital en fuerte crecimiento:** El pedido de turnos por App móvil o Web pasó del **23,33%** en febrero al **85,0%** en octubre, reduciendo la espera a 11,87 días frente a los 18,42 días del canal presencial.
* **Digitalización de recetas:** Se alcanzó un **85,81%** de recetas validadas mediante QR sobre el total emitido (520 de 606 recetas), con un tiempo promedio de retiro en farmacia de **3,20 días**.
* **Concentración de demanda:** La sede de **CABA** concentra el **39,2%** de los turnos (588) y presenta la mayor saturación (17,3 turnos por médico y 16,22 días de espera promedio).

---

## 📁 Estructura del Repositorio

```text
ospecon-healthcare-bi-dashboard/
├── LICENSE                            # Licencia MIT del proyecto
├── README.md                          # Documentación principal del proyecto
├── docs/
│   └── TP_Integrador_OSPeCon.pdf      # Informe técnico completo (diccionario de datos, KPIs y sentencias SQL)
├── img/
│   ├── dashboard/                     # Capturas en alta resolución de las 6 páginas del tablero
│   │   ├── 01_vision_general.png
│   │   ├── 02_turnos_esperas.jpg
│   │   ├── 03_sedes_medicos.jpg
│   │   ├── 04_recetas_medicamentos.jpg
│   │   ├── 05_afiliados_ausentismo.jpg
│   │   └── 06_anexo_datos.jpg
│   └── diagramas/                     # Diagramas Entidad-Relación (OLTP) y Constelación (OLAP)
│       ├── modelo_dimensional.png
│       └── modelo_transaccional.png
└── sql/
    ├── db_ospecon.sql                 # Script DDL + DML de la base transaccional (MySQL / MariaDB)
    └── dw_ospecon.sql                 # Script DDL + ETL de carga del Data Warehouse
```

---

## 🚀 Cómo Reproducir la Base de Datos Localmente

1. Clonar este repositorio:
   ```bash
   git clone https://github.com/bentadev/ospecon-healthcare-bi-dashboard
   ```
2. Abrir tu gestor de base de datos **MySQL** o **MariaDB** (Workbench, DBeaver, phpMyAdmin, etc.).
3. Ejecutar primero el archivo `sql/db_ospecon.sql` para crear y poblar la base transaccional.
4. Ejecutar luego `sql/dw_ospecon.sql` para crear y cargar el Data Warehouse dimensional.

---

## 👥 Equipo de Desarrollo

* **Martin Bentancor** ([@bentadev](https://github.com/bentadev))
* **Rosmery Ramírez** ([@ros-arango](https://github.com/ros-arango))
* **María Mammani** ([@yanin-dev](https://github.com/yanin-dev))
* **Emmanuel Flores** ([@Emmaflores94](https://github.com/Emmaflores94))

**Docente:** María del Carmen Acri — *IFTS N°33 (Tecnicatura Superior en Ciencias de Datos e IA)*

---

## 📄 Licencia

Este proyecto se distribuye bajo la **Licencia MIT**. Consultá el archivo [`LICENSE`](./LICENSE) para más detalles.

---

## ⚠️ Aviso Legal sobre los Datos

Los datos utilizados en este proyecto corresponden a un **escenario 100% simulado con fines estrictamente académicos**. No contienen información real ni confidencial de afiliados, profesionales médicos o de la obra social OSPeCon.
