![Portada Reporte Impacto 360](recursos/portada_impacto_360.png)

# 📊 Reporte Impacto 360 — Analítica de Clientes, Pareto ABC, Logística & Rentabilidad

[![Power BI](https://img.shields.io/badge/Power%20BI-PBIP%20%7C%20PBIR%20%7C%20TMDL-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)]() [![SQL Server](https://img.shields.io/badge/SQL%20Server-Star%20Schema%20%26%20Views-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)]() [![DAX](https://img.shields.io/badge/DAX-96%20Medidas%20Enterprise-2563EB?style=for-the-badge)]() [![Zero-Frown](https://img.shields.io/badge/Quality%20Gate-100%25%20Zero--Frown-10B981?style=for-the-badge)]()

> **Manual Técnico y Tutorial End-to-End** • Diseñado y desarrollado por **Ing. Juancito Peña Vizcaíno** (`@JuancitoDevV`).
>
> 🌐 **[![Ver Dashboard Interactivo en Vivo](https://img.shields.io/badge/▶_VER_DASHBOARD_INTERACTIVO_EN_VIVO-Power_BI_Service-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://app.powerbi.com/view?r=eyJrIjoiZjVlNWYxODMtYjc2ZS00OWQzLWJjZGMtNjA0MzcyYzRhODg5IiwidCI6IjMwOTE4NjllLTFiNWMtNDlhNy1iZWQwLTA1ODJiMjBlYzg0NSIsImMiOjJ9)**

---

## 🤖 Ingeniería Aumentada con IA: Google Gemini + Antigravity CLI

![Google Gemini + Antigravity CLI](recursos/powered_by_gemini_antigravity.png)

Este proyecto es una demostración práctica del poder de la **Inteligencia Artificial aplicada al Business Intelligence moderno**. Gran parte de la arquitectura avanzada de **Reporte Impacto 360** —incluyendo sus **96 medidas DAX**, los **11 Report Page Tooltips Storytelling en `HTML Content` + CSS + gráficos SVG**, las **25 KPI Cards HTML**, la sincronización de segmentadores, la vista móvil (`mobile.json`) y la automatización del formato modular **PBIP / PBIR / TMDL** conectado a **SQL Server**— fue diseñada, generada y auditada con **Google Gemini y Antigravity CLI**.

> 🎬 **¡No te pierdas el tutorial completo paso a paso!**  
> Muy pronto en mi canal de YouTube **[`@JuancitoDevV`](https://www.youtube.com/@JuancitoDevV)** estaremos creando **este mismo dashboard desde cero utilizando Inteligencia Artificial (Google Gemini + Antigravity CLI + Power BI + SQL Server)**.  
> 👉 **[Suscríbete ahora al canal `@JuancitoDevV` y activa la campanita 🔔](https://www.youtube.com/@JuancitoDevV)** para que no te pierdas el estreno ni los próximos proyectos de Datos, Power BI, SQL e IA Generativa.

---

## 🧭 Índice del Manual

1. [Introducción y Planteamiento del Problema](#-1-introducción-y-planteamiento-del-problema)
2. [Solución Arquitectónica e Impacto en el Negocio](#-2-solución-arquitectónica-e-impacto-en-el-negocio)
3. [Capa de Datos en SQL Server (Diagrama ERD y Vistas)](#-3-capa-de-datos-en-sql-server-diagrama-erd-y-vistas)
4. [Catálogo Completo de las 96 Medidas DAX](#-4-catálogo-completo-de-las-96-medidas-dax)
5. [Guía de Visuales, Menú Interactivo, Slicers y Vista Móvil](#-5-guía-de-visuales-menú-interactivo-slicers-y-vista-móvil)
6. [Recorrido Completo por las 6 Páginas del Dashboard](#-6-recorrido-completo-por-las-6-páginas-del-dashboard)
7. [Los 11 Report Page Tooltips de Storytelling (HTML + SVG)](#-7-los-11-report-page-tooltips-de-storytelling-html--svg)
8. [Cómo Ejecutar el Proyecto Paso a Paso](#-8-cómo-ejecutar-el-proyecto-paso-a-paso)
9. [Conclusión y Autoría Oficial](#-9-conclusión-y-autoría-oficial)

---

## 🎯 1. Introducción y Planteamiento del Problema

Las organizaciones comerciales modernas enfrentan un reto crítico: **tienen datos dispersos de ventas, clientes, entregas e inventario, pero carecen de una visión unificada 360°** que permita responder en segundos:
- **¿Qué clientes generan el 80% de los ingresos (Pareto ABC) y quiénes están en riesgo o nunca han comprado?**
- **¿Qué segmentos (`Enterprise`, `Corporativo`, `Gobierno`, `PyME`, `Retail`) tienen mayor frecuencia y ticket promedio?**
- **¿Dónde se concentra la erosión de margen por descuentos excesivos o incidencias logísticas (cancelados, devueltos, averiados)?**
- **¿Qué productos están en stock crítico (`<20` unidades) poniendo en riesgo la facturación?**

---

## 🏗️ 2. Solución Arquitectónica e Impacto en el Negocio

**Reporte Impacto 360** resuelve este desafío mediante una arquitectura **End-to-End** lista para producción:
- **Base de Datos Relacional en SQL Server (`VentasAnalitica360`):** Esquema en Estrella (Kimball) con 4 dimensiones, 1 tabla de hechos (`5,200` ventas, `2,000` clientes, `2024–2026`) y **2 vistas analíticas optimizadas** (`vw_ReporteImpacto360` y `vw_Clientes360_ABC`).
- **Modelo Semántico Modular (PBIP / TMDL):** `4` tablas, `96` medidas DAX protegidas con `COALESCE(..., 0)` y formateo `RD$`.
- **Experiencia Ejecutiva PBIR:** `6` páginas principales (`1280×720`) + `11` Report Page Tooltips (`460×340` y `520×380`) + **Vista Móvil (`324px`)** para las 6 páginas.

### 💼 Valor que aporta a la organización
| Área | Decisión habilitada | Impacto directo |
|---|---|---|
| **Dirección General** | Visibilidad instantánea de Ingresos, Utilidad, Margen y YoY | Decisiones basadas en datos en <10 segundos |
| **Comercial / CRM** | Segmentación RFM + Pareto ABC + rescate de 100 clientes sin compras | Mayor retención y foco en el 33% de clientes que genera el 80% |
| **Logística y Operaciones** | Control de SLA por ciudad/vendedor e impacto económico de incidencias | Reducción de pérdidas por cancelaciones y devoluciones |
| **Compras e Inventario** | Alertas semafóricas de stock (`<20` crítico) y elasticidad de descuentos | Cero quiebres de stock y protección del margen neto |

---

## 🗄️ 3. Capa de Datos en SQL Server (Diagrama ERD y Vistas)

El script completo y autocontenido se encuentra en [`sql/VentasAnalitica360_Completo_360.sql`](sql/VentasAnalitica360_Completo_360.sql).

### 📐 Diagrama del Modelo Relacional (Star Schema)
![Diagrama SQL Server VentasAnalitica360](recursos/diagrama_sql_ventas_analitica_360.png)

### 🔍 Vistas Analíticas Clave
1. **`dbo.vw_ReporteImpacto360` (`5,200` filas):** Consolida `Fact_Ventas` con `Dim_Clientes`, `Dim_Productos`, `Dim_Vendedores` (incluyendo jerarquía de `Supervisor`) y `Dim_Tiempo`, calculando `VentaNeta`, `CostoTotal` y `UtilidadNeta` con diferenciación realista por segmento (`Enterprise`, `Corporativo`, `Gobierno`, `PyME`, `Retail`).
2. **`dbo.vw_Clientes360_ABC` (`2,000` filas):** Parte de `Dim_Clientes` con `LEFT JOIN Fact_Ventas` para incluir tanto a los clientes vitales como a los **100 clientes que nunca han comprado (`0` pedidos)**. Calcula `PctAcumuladoPareto`, `SegmentoABC` (`A - Vitales 80%`, `B - Intermedios 15%`, `C - Cola Larga 5%`, `D - Sin Compras 0%`), `AntiguedadDias`, `DiasRecencia` y `EstatusActividad`.

### 📊 Vista Ilustrada de los Datos Reales
![Auditoría Visual de Datos SQL Server](recursos/datos_vistas_sql_preview.png)

---

## 📐 4. Catálogo Individual Completo de las 96 Medidas DAX

Cada medida de `_Medidas.tmdl` se documenta a continuación de forma **individual**, incluyendo su **fórmula DAX real**, su **intención de negocio** y **cómo aplicarla**.


### 📂 `01. Finanzas` (10 medidas)

#### 1. `Ingresos Netos`
- **Intención y qué logra:** Cuantifica la facturación neta después de descuentos aplicados.
- **Cómo aplicarla:** Base para comparativas YoY, Pareto ABC y participación por segmento.
```dax
Ingresos Netos =
COALESCE(SUM(vw_ReporteImpacto360[VentaNeta]), 0)
```

#### 2. `Costo Total`
- **Intención y qué logra:** Totaliza el costo directo de los productos vendidos para auditar márgenes.
- **Cómo aplicarla:** Comparar contra Ingresos Netos en análisis de rentabilidad.
```dax
Costo Total =
COALESCE(SUM(vw_ReporteImpacto360[CostoTotal]), 0)
```

#### 3. `Utilidad Neta`
- **Intención y qué logra:** Mide la ganancia neta real (`VentaNeta - CostoTotal`) generada por la operación.
- **Cómo aplicarla:** Clave para priorizar clientes VIP y productos más rentables.
```dax
Utilidad Neta =
COALESCE(SUM(vw_ReporteImpacto360[UtilidadNeta]), 0)
```

#### 4. `Margen Neto %`
- **Intención y qué logra:** Evalúa la rentabilidad porcentual (`Utilidad / Ingresos`) para controlar erosión de precios.
- **Cómo aplicarla:** Usar en gráficos combinados (línea) y tarjetas de salud financiera.
```dax
Margen Neto % =
COALESCE(DIVIDE([Utilidad Neta], [Ingresos Netos], 0), 0)
```

#### 5. `Descuento Promedio %`
- **Intención y qué logra:** Controla el nivel de descuento otorgado en campañas y negociaciones.
- **Cómo aplicarla:** Cruzar contra Margen Neto % para medir elasticidad de pricing.
```dax
Descuento Promedio % =
COALESCE(AVERAGE(vw_ReporteImpacto360[Descuento]), 0)
```

#### 6. `Pedidos Totales`
- **Intención y qué logra:** Cuantifica el volumen operativo de transacciones o unidades despachadas.
- **Cómo aplicarla:** Usar en evolución temporal, logística y frecuencia de compra.
```dax
Pedidos Totales =
COALESCE(DISTINCTCOUNT(vw_ReporteImpacto360[VentaID]), 0)
```

#### 7. `Unidades Vendidas`
- **Intención y qué logra:** Cuantifica el volumen operativo de transacciones o unidades despachadas.
- **Cómo aplicarla:** Usar en evolución temporal, logística y frecuencia de compra.
```dax
Unidades Vendidas =
COALESCE(SUM(vw_ReporteImpacto360[Cantidad]), 0)
```

#### 8. `Ingresos Netos RD$`
- **Intención y qué logra:** Versión formateada en moneda dominicana (`RD$ #,##0`) protegida con `COALESCE`.
- **Cómo aplicarla:** Ideal para tablas ejecutivas, etiquetas de datos y tarjetas.
```dax
Ingresos Netos RD$ =
"RD$ " & FORMAT(COALESCE([Ingresos Netos], 0), "#,##0")
```

#### 9. `Costo Total RD$`
- **Intención y qué logra:** Versión formateada en moneda dominicana (`RD$ #,##0`) protegida con `COALESCE`.
- **Cómo aplicarla:** Ideal para tablas ejecutivas, etiquetas de datos y tarjetas.
```dax
Costo Total RD$ =
"RD$ " & FORMAT(COALESCE([Costo Total], 0), "#,##0")
```

#### 10. `Utilidad Neta RD$`
- **Intención y qué logra:** Versión formateada en moneda dominicana (`RD$ #,##0`) protegida con `COALESCE`.
- **Cómo aplicarla:** Ideal para tablas ejecutivas, etiquetas de datos y tarjetas.
```dax
Utilidad Neta RD$ =
"RD$ " & FORMAT(COALESCE([Utilidad Neta], 0), "#,##0")
```


### 📂 `02. Tiempo` (10 medidas)

#### 11. `Ingresos AA`
- **Intención y qué logra:** Cuantifica la facturación neta después de descuentos aplicados.
- **Cómo aplicarla:** Base para comparativas YoY, Pareto ABC y participación por segmento.
```dax
Ingresos AA =
COALESCE(CALCULATE([Ingresos Netos], SAMEPERIODLASTYEAR(Dim_Calendario[Fecha])), 0)
```

#### 12. `Var Ingresos YoY %`
- **Intención y qué logra:** Cuantifica la facturación neta después de descuentos aplicados.
- **Cómo aplicarla:** Base para comparativas YoY, Pareto ABC y participación por segmento.
```dax
Var Ingresos YoY % =
COALESCE(DIVIDE([Ingresos Netos] - [Ingresos AA], [Ingresos AA], 0), 0)
```

#### 13. `Utilidad AA`
- **Intención y qué logra:** Mide la ganancia neta real (`VentaNeta - CostoTotal`) generada por la operación.
- **Cómo aplicarla:** Clave para priorizar clientes VIP y productos más rentables.
```dax
Utilidad AA =
COALESCE(CALCULATE([Utilidad Neta], SAMEPERIODLASTYEAR(Dim_Calendario[Fecha])), 0)
```

#### 14. `Var Utilidad YoY %`
- **Intención y qué logra:** Mide la ganancia neta real (`VentaNeta - CostoTotal`) generada por la operación.
- **Cómo aplicarla:** Clave para priorizar clientes VIP y productos más rentables.
```dax
Var Utilidad YoY % =
COALESCE(DIVIDE([Utilidad Neta] - [Utilidad AA], [Utilidad AA], 0), 0)
```

#### 15. `Margen AA %`
- **Intención y qué logra:** Evalúa la rentabilidad porcentual (`Utilidad / Ingresos`) para controlar erosión de precios.
- **Cómo aplicarla:** Usar en gráficos combinados (línea) y tarjetas de salud financiera.
```dax
Margen AA % =
COALESCE(CALCULATE([Margen Neto %], SAMEPERIODLASTYEAR(Dim_Calendario[Fecha])), 0)
```

#### 16. `Var Margen YoY pts`
- **Intención y qué logra:** Evalúa la rentabilidad porcentual (`Utilidad / Ingresos`) para controlar erosión de precios.
- **Cómo aplicarla:** Usar en gráficos combinados (línea) y tarjetas de salud financiera.
```dax
Var Margen YoY pts =
COALESCE([Margen Neto %] - [Margen AA %], 0)
```

#### 17. `Descuento AA %`
- **Intención y qué logra:** Controla el nivel de descuento otorgado en campañas y negociaciones.
- **Cómo aplicarla:** Cruzar contra Margen Neto % para medir elasticidad de pricing.
```dax
Descuento AA % =
COALESCE(CALCULATE([Descuento Promedio %], SAMEPERIODLASTYEAR(Dim_Calendario[Fecha])), 0)
```

#### 18. `Var Descuento YoY pts`
- **Intención y qué logra:** Controla el nivel de descuento otorgado en campañas y negociaciones.
- **Cómo aplicarla:** Cruzar contra Margen Neto % para medir elasticidad de pricing.
```dax
Var Descuento YoY pts =
COALESCE([Descuento Promedio %] - [Descuento AA %], 0)
```

#### 19. `Unidades AA`
- **Intención y qué logra:** Cuantifica el volumen operativo de transacciones o unidades despachadas.
- **Cómo aplicarla:** Usar en evolución temporal, logística y frecuencia de compra.
```dax
Unidades AA =
COALESCE(CALCULATE([Unidades Vendidas], SAMEPERIODLASTYEAR(Dim_Calendario[Fecha])), 0)
```

#### 20. `Var Unidades YoY %`
- **Intención y qué logra:** Cuantifica el volumen operativo de transacciones o unidades despachadas.
- **Cómo aplicarla:** Usar en evolución temporal, logística y frecuencia de compra.
```dax
Var Unidades YoY % =
COALESCE(DIVIDE([Unidades Vendidas] - [Unidades AA], [Unidades AA], 0), 0)
```


### 📂 `03. Clientes` (9 medidas)

#### 21. `Clientes Activos`
- **Intención y qué logra:** Indicador de ciclo de vida, Pareto ABC (80/20) y retención de cartera de clientes.
- **Cómo aplicarla:** Usar en la Página #5 (`Clientes ABC & Pareto`) para estrategias CRM.
```dax
Clientes Activos =
COALESCE(CALCULATE(DISTINCTCOUNT(vw_ReporteImpacto360[Cliente]), vw_ReporteImpacto360[Cliente] <> "Cliente Pendiente"), 0)
```

#### 22. `Clientes Recurrentes`
- **Intención y qué logra:** Indicador de ciclo de vida, Pareto ABC (80/20) y retención de cartera de clientes.
- **Cómo aplicarla:** Usar en la Página #5 (`Clientes ABC & Pareto`) para estrategias CRM.
```dax
Clientes Recurrentes =
COALESCE(COUNTROWS(FILTER(VALUES(vw_ReporteImpacto360[Cliente]), vw_ReporteImpacto360[Cliente] <> "Cliente Pendiente" && CALCULATE(DISTINCTCOUNT(vw_ReporteImpacto360[VentaID])) > 1)), 0)
```

#### 23. `Tasa Recurrencia %`
- **Intención y qué logra:** Indicador relativo (%) que mide desempeño, cumplimiento o crecimiento interanual.
- **Cómo aplicarla:** Usar en KPIs de control, líneas de tendencia y semáforos SLA.
```dax
Tasa Recurrencia % =
COALESCE(DIVIDE([Clientes Recurrentes], [Clientes Activos], 0), 0)
```

#### 24. `Ticket Promedio Cliente`
- **Intención y qué logra:** Mide el valor promedio y la recurrencia de compra por cliente o pedido.
- **Cómo aplicarla:** Ejes principales de la Matriz RFM para segmentación comercial.
```dax
Ticket Promedio Cliente =
COALESCE(DIVIDE([Ingresos Netos], [Clientes Activos], 0), 0)
```

#### 25. `Frecuencia Promedio`
- **Intención y qué logra:** Mide el valor promedio y la recurrencia de compra por cliente o pedido.
- **Cómo aplicarla:** Ejes principales de la Matriz RFM para segmentación comercial.
```dax
Frecuencia Promedio =
COALESCE(DIVIDE([Pedidos Totales], [Clientes Activos], 0), 0)
```

#### 26. `Ventas con Campaña`
- **Intención y qué logra:** Cuantifica la facturación neta después de descuentos aplicados.
- **Cómo aplicarla:** Base para comparativas YoY, Pareto ABC y participación por segmento.
```dax
Ventas con Campaña =
COALESCE(CALCULATE([Ingresos Netos], vw_ReporteImpacto360[Descuento] > 0), 0)
```

#### 27. `Participacion Campaña %`
- **Intención y qué logra:** Indicador relativo (%) que mide desempeño, cumplimiento o crecimiento interanual.
- **Cómo aplicarla:** Usar en KPIs de control, líneas de tendencia y semáforos SLA.
```dax
Participacion Campaña % =
COALESCE(DIVIDE([Ventas con Campaña], [Ingresos Netos], 0), 0)
```

#### 28. `Clientes Sin Asignar`
- **Intención y qué logra:** Indicador de ciclo de vida, Pareto ABC (80/20) y retención de cartera de clientes.
- **Cómo aplicarla:** Usar en la Página #5 (`Clientes ABC & Pareto`) para estrategias CRM.
```dax
Clientes Sin Asignar =
COALESCE(CALCULATE([Pedidos Totales], vw_ReporteImpacto360[Cliente] = "Cliente Pendiente"), 0)
```

#### 29. `Pct Sin Asignar %`
- **Intención y qué logra:** Indicador relativo (%) que mide desempeño, cumplimiento o crecimiento interanual.
- **Cómo aplicarla:** Usar en KPIs de control, líneas de tendencia y semáforos SLA.
```dax
Pct Sin Asignar % =
COALESCE(DIVIDE([Clientes Sin Asignar], [Pedidos Totales], 0), 0)
```


### 📂 `04. Logística` (11 medidas)

#### 30. `Pedidos Entregados`
- **Intención y qué logra:** Cuantifica el volumen operativo de transacciones o unidades despachadas.
- **Cómo aplicarla:** Usar en evolución temporal, logística y frecuencia de compra.
```dax
Pedidos Entregados =
COALESCE(CALCULATE([Pedidos Totales], vw_ReporteImpacto360[EstatusEntrega] = "Entregado"), 0)
```

#### 31. `Tasa Entrega Exitosa %`
- **Intención y qué logra:** Indicador relativo (%) que mide desempeño, cumplimiento o crecimiento interanual.
- **Cómo aplicarla:** Usar en KPIs de control, líneas de tendencia y semáforos SLA.
```dax
Tasa Entrega Exitosa % =
COALESCE(DIVIDE([Pedidos Entregados], [Pedidos Totales], 0), 0)
```

#### 32. `Pedidos Cancelados`
- **Intención y qué logra:** Cuantifica el volumen operativo de transacciones o unidades despachadas.
- **Cómo aplicarla:** Usar en evolución temporal, logística y frecuencia de compra.
```dax
Pedidos Cancelados =
COALESCE(CALCULATE([Pedidos Totales], vw_ReporteImpacto360[EstatusEntrega] = "Cancelado"), 0)
```

#### 33. `Impacto Cancelados`
- **Intención y qué logra:** Métrica analítica protegida con `COALESCE(..., 0)` para evitar valores en blanco.
- **Cómo aplicarla:** Integrada en los visuales ejecutivos y tooltips del modelo.
```dax
Impacto Cancelados =
COALESCE(CALCULATE([Ingresos Netos], vw_ReporteImpacto360[EstatusEntrega] = "Cancelado"), 0)
```

#### 34. `Pedidos Devueltos`
- **Intención y qué logra:** Cuantifica el volumen operativo de transacciones o unidades despachadas.
- **Cómo aplicarla:** Usar en evolución temporal, logística y frecuencia de compra.
```dax
Pedidos Devueltos =
COALESCE(CALCULATE([Pedidos Totales], vw_ReporteImpacto360[EstatusEntrega] = "Devuelto"), 0)
```

#### 35. `Impacto Devueltos`
- **Intención y qué logra:** Métrica analítica protegida con `COALESCE(..., 0)` para evitar valores en blanco.
- **Cómo aplicarla:** Integrada en los visuales ejecutivos y tooltips del modelo.
```dax
Impacto Devueltos =
COALESCE(CALCULATE([Ingresos Netos], vw_ReporteImpacto360[EstatusEntrega] = "Devuelto"), 0)
```

#### 36. `Pedidos Averiados`
- **Intención y qué logra:** Cuantifica el volumen operativo de transacciones o unidades despachadas.
- **Cómo aplicarla:** Usar en evolución temporal, logística y frecuencia de compra.
```dax
Pedidos Averiados =
COALESCE(CALCULATE([Pedidos Totales], vw_ReporteImpacto360[EstatusEntrega] = "Producto Averiado"), 0)
```

#### 37. `Impacto Averiados`
- **Intención y qué logra:** Métrica analítica protegida con `COALESCE(..., 0)` para evitar valores en blanco.
- **Cómo aplicarla:** Integrada en los visuales ejecutivos y tooltips del modelo.
```dax
Impacto Averiados =
COALESCE(CALCULATE([Ingresos Netos], vw_ReporteImpacto360[EstatusEntrega] = "Producto Averiado"), 0)
```

#### 38. `Venta Perdida`
- **Intención y qué logra:** Cuantifica la facturación neta después de descuentos aplicados.
- **Cómo aplicarla:** Base para comparativas YoY, Pareto ABC y participación por segmento.
```dax
Venta Perdida =
COALESCE([Impacto Cancelados] + [Impacto Devueltos] + [Impacto Averiados], 0)
```

#### 39. `Ventas a Crédito`
- **Intención y qué logra:** Cuantifica la facturación neta después de descuentos aplicados.
- **Cómo aplicarla:** Base para comparativas YoY, Pareto ABC y participación por segmento.
```dax
Ventas a Crédito =
COALESCE(CALCULATE([Ingresos Netos], vw_ReporteImpacto360[CondicionPago] <> "Contado"), 0)
```

#### 40. `Participacion Crédito %`
- **Intención y qué logra:** Indicador relativo (%) que mide desempeño, cumplimiento o crecimiento interanual.
- **Cómo aplicarla:** Usar en KPIs de control, líneas de tendencia y semáforos SLA.
```dax
Participacion Crédito % =
COALESCE(DIVIDE([Ventas a Crédito], [Ingresos Netos], 0), 0)
```


### 📂 `05. Inventario` (5 medidas)

#### 41. `Stock Actual Total`
- **Intención y qué logra:** Monitorea la disponibilidad actual de inventario para prevenir quiebres.
- **Cómo aplicarla:** Cruzar con rotación de ventas para alertas de reposición.
```dax
Stock Actual Total =
COALESCE(SUMX(SUMMARIZE(vw_ReporteImpacto360, vw_ReporteImpacto360[Producto], "StockMax", MAX(vw_ReporteImpacto360[StockActual])), [StockMax]), 0)
```

#### 42. `Productos Stock Critico`
- **Intención y qué logra:** Monitorea la disponibilidad actual de inventario para prevenir quiebres.
- **Cómo aplicarla:** Cruzar con rotación de ventas para alertas de reposición.
```dax
Productos Stock Critico =
COALESCE(COUNTROWS(FILTER(SUMMARIZE(vw_ReporteImpacto360, vw_ReporteImpacto360[Producto], "StockMax", MAX(vw_ReporteImpacto360[StockActual])), [StockMax] < 20)), 0)
```

#### 43. `SKUs Activos`
- **Intención y qué logra:** Métrica analítica protegida con `COALESCE(..., 0)` para evitar valores en blanco.
- **Cómo aplicarla:** Integrada en los visuales ejecutivos y tooltips del modelo.
```dax
SKUs Activos =
COALESCE(DISTINCTCOUNT(vw_ReporteImpacto360[Producto]), 0)
```

#### 44. `Producto Estrella Nombre`
- **Intención y qué logra:** Métrica analítica protegida con `COALESCE(..., 0)` para evitar valores en blanco.
- **Cómo aplicarla:** Integrada en los visuales ejecutivos y tooltips del modelo.
```dax
Producto Estrella Nombre =
VAR _Top = TOPN(1, VALUES(vw_ReporteImpacto360[Producto]), [Ingresos Netos], DESC) RETURN COALESCE(MAXX(_Top, vw_ReporteImpacto360[Producto]), "N/A")
```

#### 45. `Producto Estrella Ventas`
- **Intención y qué logra:** Cuantifica la facturación neta después de descuentos aplicados.
- **Cómo aplicarla:** Base para comparativas YoY, Pareto ABC y participación por segmento.
```dax
Producto Estrella Ventas =
VAR _Top = TOPN(1, VALUES(vw_ReporteImpacto360[Producto]), [Ingresos Netos], DESC) RETURN COALESCE(CALCULATE([Ingresos Netos], _Top), 0)
```


### 📂 `06. Semáforos` (4 medidas)

#### 46. `Semaforo Margen Zona`
- **Intención y qué logra:** Indicador condicional con emojis (`🟢/🟡/🔴`) según umbrales de negocio.
- **Cómo aplicarla:** Se agrega como última columna en tablas/matrices para lectura instantánea.
```dax
Semaforo Margen Zona =
VAR _M = [Margen Neto %] RETURN SWITCH(TRUE(), _M >= 0.225, "🟢 Óptimo", _M >= 0.20, "🟡 Alerta", "🔴 Riesgo")
```

#### 47. `Semaforo Fidelidad Cliente`
- **Intención y qué logra:** Indicador condicional con emojis (`🟢/🟡/🔴`) según umbrales de negocio.
- **Cómo aplicarla:** Se agrega como última columna en tablas/matrices para lectura instantánea.
```dax
Semaforo Fidelidad Cliente =
VAR _F = SELECTEDVALUE(vw_ReporteImpacto360[FrecuenciaCompra], "Ocasional") RETURN SWITCH(_F, "VIP", "🟢 VIP", "Frecuente", "🟢 Frecuente", "Ocasional", "🟡 Ocasional", "🔴 Riesgo")
```

#### 48. `Semaforo Cumplimiento Vendedor`
- **Intención y qué logra:** Indicador condicional con emojis (`🟢/🟡/🔴`) según umbrales de negocio.
- **Cómo aplicarla:** Se agrega como última columna en tablas/matrices para lectura instantánea.
```dax
Semaforo Cumplimiento Vendedor =
VAR _T = [Tasa Entrega Exitosa %] RETURN SWITCH(TRUE(), _T >= 0.95, "🟢 Cumple", _T >= 0.90, "🟡 Alerta", "🔴 Crítico")
```

#### 49. `Semaforo Stock Producto`
- **Intención y qué logra:** Indicador condicional con emojis (`🟢/🟡/🔴`) según umbrales de negocio.
- **Cómo aplicarla:** Se agrega como última columna en tablas/matrices para lectura instantánea.
```dax
Semaforo Stock Producto =
VAR _S = [Stock Actual Total] RETURN SWITCH(TRUE(), _S < 20, "🔴 Crítico (<20)", _S <= 45, "🟡 Alerta (20-45)", "🟢 Óptimo (>45)")
```


### 📂 `07. KPIs HTML P1` (5 medidas)

#### 50. `HTML KPI P1 1 Ingresos Netos`
- **Intención y qué logra:** Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual.
- **Cómo aplicarla:** Se asigna al visual `HTML Content` en la fila superior de KPIs.

![KPI Card Ingresos Netos](recursos/kpi_p1_1.png)

```dax
HTML KPI P1 1 Ingresos Netos =
VAR _Val = "RD$ " & FORMAT(DIVIDE([Ingresos Netos], 1000000, 0), "#,##0.0") & "M"
VAR _Sub = VAR _V = [Var Ingresos YoY %] VAR _Pos = _V >= 0 VAR _Bg = IF(_Pos, "#DCFCE7", "#FEE2E2") VAR _Col = IF(_Pos, "#166534", "#991B1B") VAR _Fl = IF(_Pos, "▲", "▼") RETURN "<span style='background:" & _Bg & ";color:" & _Col & ";font-weight:700;padding:1px 5px;border-radius:4px;'>" & FORMAT(_V, "+0.0%;-0.0%;0.0%") & " " & _Fl & "</span><span>vs AA</span>"
RETURN
"<div style='position:fixed;inset:0;width:100%;height:100%;box-sizing:border-box;font-family:Segoe UI,sans-serif;background:#FFFFFF;border:1px solid #E2E8F0;border-top:4px solid #1E3A8A;border-radius:8px;padding:7px 11px;display:flex;flex-direction:column;justify-content:space-between;overflow:hidden;'>"
& "<div style='font-size:11px;font-weight:600;color:#475569;display:flex;align-items:center;gap:5px;white-space:nowrap;'><span>💰</span><span>Ingresos Netos</span></div>"
& "<div style='font-size:20px;font-weight:800;color:#0F172A;line-height:1.1;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;'>" & _Val & "</div>"
& "<div style='font-size:10px;color:#64748B;display:flex;align-items:center;gap:5px;white-space:nowrap;'>" & _Sub & "</div>"
& "</div>"
```

#### 51. `HTML KPI P1 2 Utilidad Neta`
- **Intención y qué logra:** Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual.
- **Cómo aplicarla:** Se asigna al visual `HTML Content` en la fila superior de KPIs.

![KPI Card Utilidad Neta](recursos/kpi_p1_2.png)

```dax
HTML KPI P1 2 Utilidad Neta =
VAR _Val = "RD$ " & FORMAT(DIVIDE([Utilidad Neta], 1000000, 0), "#,##0.0") & "M"
VAR _Sub = VAR _V = [Var Utilidad YoY %] VAR _Pos = _V >= 0 VAR _Bg = IF(_Pos, "#DCFCE7", "#FEE2E2") VAR _Col = IF(_Pos, "#166534", "#991B1B") VAR _Fl = IF(_Pos, "▲", "▼") RETURN "<span style='background:" & _Bg & ";color:" & _Col & ";font-weight:700;padding:1px 5px;border-radius:4px;'>" & FORMAT(_V, "+0.0%;-0.0%;0.0%") & " " & _Fl & "</span><span>vs AA</span>"
RETURN
"<div style='position:fixed;inset:0;width:100%;height:100%;box-sizing:border-box;font-family:Segoe UI,sans-serif;background:#FFFFFF;border:1px solid #E2E8F0;border-top:4px solid #0EA5E9;border-radius:8px;padding:7px 11px;display:flex;flex-direction:column;justify-content:space-between;overflow:hidden;'>"
& "<div style='font-size:11px;font-weight:600;color:#475569;display:flex;align-items:center;gap:5px;white-space:nowrap;'><span>📈</span><span>Utilidad Neta</span></div>"
& "<div style='font-size:20px;font-weight:800;color:#0F172A;line-height:1.1;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;'>" & _Val & "</div>"
& "<div style='font-size:10px;color:#64748B;display:flex;align-items:center;gap:5px;white-space:nowrap;'>" & _Sub & "</div>"
& "</div>"
```

#### 52. `HTML KPI P1 3 Margen Neto`
- **Intención y qué logra:** Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual.
- **Cómo aplicarla:** Se asigna al visual `HTML Content` en la fila superior de KPIs.

![KPI Card Margen Neto %](recursos/kpi_p1_3.png)

```dax
HTML KPI P1 3 Margen Neto =
VAR _Val = FORMAT([Margen Neto %], "0.0%")
VAR _Sub = VAR _V = [Var Margen YoY pts] VAR _Pos = _V >= 0 VAR _Bg = IF(_Pos, "#DCFCE7", "#FEE2E2") VAR _Col = IF(_Pos, "#166534", "#991B1B") VAR _Fl = IF(_Pos, "▲", "▼") RETURN "<span style='background:" & _Bg & ";color:" & _Col & ";font-weight:700;padding:1px 5px;border-radius:4px;'>" & FORMAT(_V, "+0.0%;-0.0%;0.0%") & " " & _Fl & "</span><span>vs AA</span>"
RETURN
"<div style='position:fixed;inset:0;width:100%;height:100%;box-sizing:border-box;font-family:Segoe UI,sans-serif;background:#FFFFFF;border:1px solid #E2E8F0;border-top:4px solid #10B981;border-radius:8px;padding:7px 11px;display:flex;flex-direction:column;justify-content:space-between;overflow:hidden;'>"
& "<div style='font-size:11px;font-weight:600;color:#475569;display:flex;align-items:center;gap:5px;white-space:nowrap;'><span>🎯</span><span>Margen Neto %</span></div>"
& "<div style='font-size:20px;font-weight:800;color:#0F172A;line-height:1.1;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;'>" & _Val & "</div>"
& "<div style='font-size:10px;color:#64748B;display:flex;align-items:center;gap:5px;white-space:nowrap;'>" & _Sub & "</div>"
& "</div>"
```

#### 53. `HTML KPI P1 4 Descuento Promedio`
- **Intención y qué logra:** Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual.
- **Cómo aplicarla:** Se asigna al visual `HTML Content` en la fila superior de KPIs.

![KPI Card Descuento Promedio](recursos/kpi_p1_4.png)

```dax
HTML KPI P1 4 Descuento Promedio =
VAR _Val = FORMAT([Descuento Promedio %], "0.0%")
VAR _Sub = VAR _V = [Var Descuento YoY pts] VAR _Mej = _V <= 0 VAR _Bg = IF(_Mej, "#DCFCE7", "#FEE2E2") VAR _Col = IF(_Mej, "#166534", "#991B1B") VAR _Fl = IF(_V >= 0, "▲", "▼") RETURN "<span style='background:" & _Bg & ";color:" & _Col & ";font-weight:700;padding:1px 5px;border-radius:4px;'>" & FORMAT(_V, "+0.0%;-0.0%;0.0%") & " " & _Fl & "</span><span>" & IF(_Mej, "Mejora", "Alza") & "</span>"
RETURN
"<div style='position:fixed;inset:0;width:100%;height:100%;box-sizing:border-box;font-family:Segoe UI,sans-serif;background:#FFFFFF;border:1px solid #E2E8F0;border-top:4px solid #F59E0B;border-radius:8px;padding:7px 11px;display:flex;flex-direction:column;justify-content:space-between;overflow:hidden;'>"
& "<div style='font-size:11px;font-weight:600;color:#475569;display:flex;align-items:center;gap:5px;white-space:nowrap;'><span>🏷️</span><span>Descuento Promedio</span></div>"
& "<div style='font-size:20px;font-weight:800;color:#0F172A;line-height:1.1;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;'>" & _Val & "</div>"
& "<div style='font-size:10px;color:#64748B;display:flex;align-items:center;gap:5px;white-space:nowrap;'>" & _Sub & "</div>"
& "</div>"
```

#### 54. `HTML KPI P1 5 Pedidos Totales`
- **Intención y qué logra:** Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual.
- **Cómo aplicarla:** Se asigna al visual `HTML Content` en la fila superior de KPIs.

![KPI Card Pedidos Totales](recursos/kpi_p1_5.png)

```dax
HTML KPI P1 5 Pedidos Totales =
VAR _Val = FORMAT([Pedidos Totales], "#,##0")
VAR _Sub = "<span>" & FORMAT([Tasa Entrega Exitosa %], "0.0%") & " Entregados</span>"
RETURN
"<div style='position:fixed;inset:0;width:100%;height:100%;box-sizing:border-box;font-family:Segoe UI,sans-serif;background:#FFFFFF;border:1px solid #E2E8F0;border-top:4px solid #6366F1;border-radius:8px;padding:7px 11px;display:flex;flex-direction:column;justify-content:space-between;overflow:hidden;'>"
& "<div style='font-size:11px;font-weight:600;color:#475569;display:flex;align-items:center;gap:5px;white-space:nowrap;'><span>📦</span><span>Pedidos Totales</span></div>"
& "<div style='font-size:20px;font-weight:800;color:#0F172A;line-height:1.1;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;'>" & _Val & "</div>"
& "<div style='font-size:10px;color:#64748B;display:flex;align-items:center;gap:5px;white-space:nowrap;'>" & _Sub & "</div>"
& "</div>"
```


### 📂 `07. Tooltips Storytelling` (11 medidas)

> 🖼️ **Vista previa real de los Tooltips en Power BI Desktop:**
>
> ![Tooltip Categoría y Rentabilidad](recursos/tooltip_storytelling_demo_1.png)
> ![Tooltip Logística y Entregas](recursos/tooltip_storytelling_demo_2.png)
> ![Tooltip Ejecutivo Pareto ABC](recursos/tooltip_storytelling_demo_3.png)

#### 55. `HTML Tooltip 01 Evolucion Mensual`
- **Intención y qué logra:** Tooltip narrativo con KPIs grandes, gráficos SVG multi-elemento y recomendación de negocio.
- **Cómo aplicarla:** Se vincula a una página oculta tipo `Tooltip` y a los gráficos del dashboard.

![Captura Real Tooltip 01](recursos/tt_01.png)

```dax
HTML Tooltip 01 Evolucion Mensual =
VAR _Mes = SELECTEDVALUE(Dim_Calendario[Mes], "Periodo")
VAR _Anio = SELECTEDVALUE(Dim_Calendario[Anio], "")
VAR _Ing = COALESCE([Ingresos Netos], 0)
VAR _Uti = COALESCE([Utilidad Neta], 0)
VAR _Cos = COALESCE([Costo Total], 0)
VAR _Mrg = COALESCE([Margen Neto %], 0)
VAR _Ped = COALESCE([Pedidos Totales], 0)
VAR _Tkt = DIVIDE(_Ing, _Ped, 0)
VAR _CosPct = MIN(100, MAX(0, ROUND(DIVIDE(_Cos, _Ing, 0) * 100, 0)))
VAR _UtiPct = MIN(100, MAX(0, ROUND(_Mrg * 100, 0)))
VAR _Col = IF(_Mrg >= 0.30, "#10B981", IF(_Mrg >= 0.22, "#F59E0B", "#EF4444"))
VAR _Est = IF(_Mrg >= 0.30, "🟢 Rentabilidad Óptima", IF(_Mrg >= 0.22, "🟡 Margen Moderado", "🔴 Presión en Margen"))
VAR _Nar = IF(_Mrg >= 0.30, "Excelente conversión a utilidad neta (" & FORMAT(_Mrg, "0.0%") & ") con " & FORMAT(_Ped, "#,##0") & " pedidos facturados.", "Margen en " & FORMAT(_Mrg, "0.0%") & "; revisar descuentos y mix de productos de alto costo.")
RETURN
"<div style='position:fixed;inset:0;width:100%;height:100%;box-sizing:border-box;font-family:Segoe UI,sans-serif;background:#0F172A;color:#F8FAFC;border:2px solid " & _Col & ";border-radius:14px;padding:14px 16px;display:flex;flex-direction:column;justify-content:space-between;'>"
& "<div style='display:flex;justify-content:space-between;align-items:center;border-bottom:1px solid #334155;padding-bottom:8px;'>"
& "<div style='font-size:16px;font-weight:800;color:#FFFFFF;'>📈 " & _Mes & " " & _Anio & "</div>"
& "<span style='background:#1E293B;color:" & _Col & ";border:1px solid " & _Col & ";font-size:11.5px;font-weight:800;padding:3px 10px;border-radius:99px;'>" & _Est & "</span></div>"
& "<div style='display:flex;gap:8px;margin-top:8px;'>"
& "<div style='flex:1;background:#1E293B;border-radius:10px;padding:8px 10px;border-top:3px solid #38BDF8;'><div style='font-size:10.5px;color:#94A3B8;font-weight:700;'>💰 INGRESOS</div><div style='font-size:19px;font-weight:800;color:#FFFFFF;'>RD$ " & FORMAT(_Ing / 1000000, "#,##0.0") & "M</div></div>"
& "<div style='flex:1;background:#1E293B;border-radius:10px;padding:8px 10px;border-top:3px solid " & _Col & ";'><div style='font-size:10.5px;color:#94A3B8;font-weight:700;'>💵 UTILIDAD</div><div style='font-size:19px;font-weight:800;color:" & _Col & ";'>RD$ " & FORMAT(_Uti / 1000000, "#,##0.0") & "M</div></div>"
& "<div style='flex:1;background:#1E293B;border-radius:10px;padding:8px 10px;border-top:3px solid #A78BFA;'><div style='font-size:10.5px;color:#94A3B8;font-weight:700;'>🧾 TICKET/PED.</div><div style='font-size:19px;font-weight:800;color:#E2E8F0;'>RD$ " & FORMAT(_Tkt / 1000, "#,##0") & "K</div></div></div>"
& "<div style='background:#1E293B;border-radius:10px;padding:9px 12px;margin-top:8px;'>"
& "<div style='font-size:11px;font-weight:700;color:#CBD5E1;margin-bottom:6px;'>Estructura Financiera del Periodo (% sobre Ingresos)</div>"
& "<svg width='100%' height='66' viewBox='0 0 400 66'>"
& "<text x='0' y='13' fill='#CBD5E1' font-size='11' font-weight='700'>Ingresos</text><rect x='70' y='3' width='260' height='12' rx='6' fill='#38BDF8'/><text x='338' y='13' fill='#FFFFFF' font-size='11' font-weight='800'>100%</text>"
& "<text x='0' y='36' fill='#CBD5E1' font-size='11' font-weight='700'>Costos</text><rect x='70' y='26' width='260' height='12' rx='6' fill='#0F172A'/><rect x='70' y='26' width='" & ROUND(_CosPct * 2.6, 0) & "' height='12' rx='6' fill='#F59E0B'/><text x='338' y='36' fill='#F59E0B' font-size='11' font-weight='800'>" & _CosPct & "%</text>"
& "<text x='0' y='59' fill='#CBD5E1' font-size='11' font-weight='700'>Utilidad</text><rect x='70' y='49' width='260' height='12' rx='6' fill='#0F172A'/><rect x='70' y='49' width='" & ROUND(_UtiPct * 2.6, 0) & "' height='12' rx='6' fill='" & _Col & "'/><text x='338' y='59' fill='" & _Col & "' font-size='11' font-weight='800'>" & FORMAT(_Mrg, "0.0%") & "</text></svg></div>"
& "<div style='background:#1E293B;border-radius:10px;padding:8px 11px;font-size:12.5px;color:#E2E8F0;line-height:1.35;border-left:4px solid " & _Col & ";'>💡 <b>Insight:</b> " & _Nar & "</div></div>"
```

#### 56. `HTML Tooltip 02 Categoria Rentabilidad`
- **Intención y qué logra:** Tooltip narrativo con KPIs grandes, gráficos SVG multi-elemento y recomendación de negocio.
- **Cómo aplicarla:** Se vincula a una página oculta tipo `Tooltip` y a los gráficos del dashboard.

![Captura Real Tooltip 02](recursos/tt_02.png)

```dax
HTML Tooltip 02 Categoria Rentabilidad =
VAR _Cat = SELECTEDVALUE(vw_ReporteImpacto360[Categoria], "Categoría")
VAR _Ing = COALESCE([Ingresos Netos], 0)
VAR _Tot = COALESCE(CALCULATE([Ingresos Netos], ALL(vw_ReporteImpacto360[Categoria])), 1)
VAR _Part = DIVIDE(_Ing, _Tot, 0)
VAR _Mrg = COALESCE([Margen Neto %], 0)
VAR _Stk = COALESCE([Stock Actual Total], 0)
VAR _PartPct = MIN(100, MAX(0, ROUND(_Part * 100, 0)))
VAR _MrgPct = MIN(100, MAX(0, ROUND(_Mrg * 100, 0)))
VAR _Dash = ROUND(_PartPct * 1.88, 1)
VAR _Col = IF(_Mrg >= 0.30, "#10B981", IF(_Mrg >= 0.22, "#F59E0B", "#EF4444"))
VAR _Est = IF(_Mrg >= 0.30, "🟢 Categoría Estrella", IF(_Mrg >= 0.22, "🟡 Estable", "🔴 Revisar Costos"))
VAR _Nar = "Aporta " & FORMAT(_Part, "0.0%") & " de los ingresos totales con margen de " & FORMAT(_Mrg, "0.0%") & " y " & FORMAT(_Stk, "#,##0") & " uds en inventario."
RETURN
"<div style='position:fixed;inset:0;width:100%;height:100%;box-sizing:border-box;font-family:Segoe UI,sans-serif;background:#0F172A;color:#F8FAFC;border:2px solid " & _Col & ";border-radius:14px;padding:14px 16px;display:flex;flex-direction:column;justify-content:space-between;'>"
& "<div style='display:flex;justify-content:space-between;align-items:center;border-bottom:1px solid #334155;padding-bottom:8px;'>"
& "<div style='font-size:16px;font-weight:800;color:#FFFFFF;'>📦 " & _Cat & "</div>"
& "<span style='background:#1E293B;color:" & _Col & ";border:1px solid " & _Col & ";font-size:11.5px;font-weight:800;padding:3px 10px;border-radius:99px;'>" & _Est & "</span></div>"
& "<div style='display:flex;gap:8px;margin-top:8px;'>"
& "<div style='flex:1;background:#1E293B;border-radius:10px;padding:8px 10px;border-top:3px solid #38BDF8;'><div style='font-size:10.5px;color:#94A3B8;font-weight:700;'>💰 INGRESOS</div><div style='font-size:19px;font-weight:800;color:#FFFFFF;'>RD$ " & FORMAT(_Ing / 1000000, "#,##0.0") & "M</div></div>"
& "<div style='flex:1;background:#1E293B;border-radius:10px;padding:8px 10px;border-top:3px solid " & _Col & ";'><div style='font-size:10.5px;color:#94A3B8;font-weight:700;'>📊 MARGEN</div><div style='font-size:19px;font-weight:800;color:" & _Col & ";'>" & FORMAT(_Mrg, "0.0%") & "</div></div>"
& "<div style='flex:1;background:#1E293B;border-radius:10px;padding:8px 10px;border-top:3px solid #F59E0B;'><div style='font-size:10.5px;color:#94A3B8;font-weight:700;'>📦 STOCK</div><div style='font-size:19px;font-weight:800;color:#FDE68A;'>" & FORMAT(_Stk, "#,##0") & "</div></div></div>"
& "<div style='background:#1E293B;border-radius:10px;padding:8px 12px;margin-top:8px;display:flex;align-items:center;gap:14px;'>"
& "<svg width='74' height='74' viewBox='0 0 80 80'><circle cx='40' cy='40' r='30' fill='none' stroke='#0F172A' stroke-width='10'/><circle cx='40' cy='40' r='30' fill='none' stroke='#38BDF8' stroke-width='10' stroke-dasharray='" & _Dash & " 188.5' transform='rotate(-90 40 40)'/><text x='40' y='44' text-anchor='middle' fill='#FFFFFF' font-size='14' font-weight='800'>" & _PartPct & "%</text></svg>"
& "<div style='flex:1;'><div style='font-size:11px;font-weight:700;color:#CBD5E1;margin-bottom:5px;'>Margen vs Meta (30%) y Peso Cartera</div>"
& "<svg width='100%' height='44' viewBox='0 0 280 44'>"
& "<text x='0' y='12' fill='#94A3B8' font-size='10.5' font-weight='700'>Margen</text><rect x='55' y='2' width='175' height='11' rx='5' fill='#0F172A'/><rect x='55' y='2' width='" & ROUND(_MrgPct * 1.75, 0) & "' height='11' rx='5' fill='" & _Col & "'/><line x1='107' y1='0' x2='107' y2='15' stroke='#FFFFFF' stroke-width='1.5' stroke-dasharray='2,2'/><text x='236' y='12' fill='" & _Col & "' font-size='10.5' font-weight='800'>" & FORMAT(_Mrg, "0.0%") & "</text>"
& "<text x='0' y='35' fill='#94A3B8' font-size='10.5' font-weight='700'>Peso %</text><rect x='55' y='25' width='175' height='11' rx='5' fill='#0F172A'/><rect x='55' y='25' width='" & ROUND(_PartPct * 1.75, 0) & "' height='11' rx='5' fill='#38BDF8'/><text x='236' y='35' fill='#38BDF8' font-size='10.5' font-weight='800'>" & FORMAT(_Part, "0.0%") & "</text></svg></div></div>"
& "<div style='background:#1E293B;border-radius:10px;padding:8px 11px;font-size:12.5px;color:#E2E8F0;line-height:1.35;border-left:4px solid " & _Col & ";'>💡 <b>Storytelling:</b> " & _Nar & "</div></div>"
```

#### 57. `HTML Tooltip 03 Segmento Cliente RFM`
- **Intención y qué logra:** Tooltip narrativo con KPIs grandes, gráficos SVG multi-elemento y recomendación de negocio.
- **Cómo aplicarla:** Se vincula a una página oculta tipo `Tooltip` y a los gráficos del dashboard.

![Captura Real Tooltip 03](recursos/tt_03.png)

```dax
HTML Tooltip 03 Segmento Cliente RFM =
VAR _Seg = SELECTEDVALUE(vw_ReporteImpacto360[TipoCliente], "Segmento")
VAR _Ing = COALESCE([Ingresos Netos], 0)
VAR _Tot = COALESCE(CALCULATE([Ingresos Netos], ALL(vw_ReporteImpacto360[TipoCliente])), 1)
VAR _Part = DIVIDE(_Ing, _Tot, 0)
VAR _Tkt = COALESCE([Ticket Promedio Cliente], 0)
VAR _Frc = COALESCE([Frecuencia Promedio], 0)
VAR _Cli = COALESCE([Clientes Activos], 0)
VAR _Cuad = SWITCH(TRUE(), _Tkt >= 650000 && _Frc >= 2.5, "🟢 Campeón / VIP", _Tkt >= 650000 && _Frc < 2.5, "🔵 Alto Valor / Baja Frec.", _Tkt < 650000 && _Frc >= 2.5, "🟡 Frecuente / Ticket Bajo", "🔴 En Desarrollo")
VAR _Col = SWITCH(TRUE(), _Tkt >= 650000 && _Frc >= 2.5, "#10B981", _Tkt >= 650000 && _Frc < 2.5, "#38BDF8", _Tkt < 650000 && _Frc >= 2.5, "#F59E0B", "#EF4444")
VAR _Acc = SWITCH(TRUE(), _Tkt >= 650000 && _Frc >= 2.5, "Blindar cuentas clave con beneficios VIP y atención ejecutiva.", _Tkt >= 650000 && _Frc < 2.5, "Aumentar recurrencia con contratos marco y seguimiento trimestral.", _Tkt < 650000 && _Frc >= 2.5, "Aplicar bundles y cross-selling para elevar el ticket promedio.", "Activar campañas de reactivación y ofertas de entrada.")
VAR _DotX = MIN(150, MAX(14, ROUND(DIVIDE(_Tkt, 2400000, 0) * 140 + 10, 0)))
VAR _DotY = MIN(62, MAX(10, ROUND(66 - (DIVIDE(_Frc, 6.5, 0) * 58), 0)))
VAR _PartPct = MIN(100, MAX(0, ROUND(_Part * 100, 0)))
RETURN
"<div style='position:fixed;inset:0;width:100%;height:100%;box-sizing:border-box;font-family:Segoe UI,sans-serif;background:#0F172A;color:#F8FAFC;border:2px solid " & _Col & ";border-radius:14px;padding:14px 16px;display:flex;flex-direction:column;justify-content:space-between;'>"
& "<div style='display:flex;justify-content:space-between;align-items:center;border-bottom:1px solid #334155;padding-bottom:8px;'>"
& "<div style='font-size:16px;font-weight:800;color:#FFFFFF;'>🎯 " & _Seg & " (" & FORMAT(_Cli, "#,##0") & " cli.)</div>"
& "<span style='background:#1E293B;color:" & _Col & ";border:1px solid " & _Col & ";font-size:11.5px;font-weight:800;padding:3px 10px;border-radius:99px;'>" & _Cuad & "</span></div>"
& "<div style='display:flex;gap:8px;margin-top:8px;'>"
& "<div style='flex:1;background:#1E293B;border-radius:10px;padding:8px 10px;border-top:3px solid #38BDF8;'><div style='font-size:10.5px;color:#94A3B8;font-weight:700;'>💳 TICKET/CLI.</div><div style='font-size:18px;font-weight:800;color:#FFFFFF;'>RD$ " & FORMAT(_Tkt / 1000, "#,##0") & "K</div></div>"
& "<div style='flex:1;background:#1E293B;border-radius:10px;padding:8px 10px;border-top:3px solid " & _Col & ";'><div style='font-size:10.5px;color:#94A3B8;font-weight:700;'>🔁 FRECUENCIA</div><div style='font-size:18px;font-weight:800;color:" & _Col & ";'>" & FORMAT(_Frc, "0.00") & " ped.</div></div>"
& "<div style='flex:1;background:#1E293B;border-radius:10px;padding:8px 10px;border-top:3px solid #A78BFA;'><div style='font-size:10.5px;color:#94A3B8;font-weight:700;'>💰 INGRESOS</div><div style='font-size:18px;font-weight:800;color:#E2E8F0;'>RD$ " & FORMAT(_Ing / 1000000, "#,##0.0") & "M</div></div></div>"
& "<div style='background:#1E293B;border-radius:10px;padding:8px 12px;margin-top:8px;display:flex;align-items:center;gap:14px;'>"
& "<svg width='162' height='72' viewBox='0 0 162 72'><rect x='4' y='4' width='154' height='64' rx='6' fill='#0F172A' stroke='#334155'/><line x1='52' y1='4' x2='52' y2='68' stroke='#475569' stroke-dasharray='3,3'/><line x1='4' y1='44' x2='158' y2='44' stroke='#475569' stroke-dasharray='3,3'/><text x='110' y='16' fill='#10B981' font-size='8.5' font-weight='700'>VIP</text><text x='10' y='16' fill='#F59E0B' font-size='8.5' font-weight='700'>Frec.</text><text x='10' y='63' fill='#EF4444' font-size='8.5' font-weight='700'>Desarr.</text><text x='102' y='63' fill='#38BDF8' font-size='8.5' font-weight='700'>Alto Val.</text><circle cx='" & _DotX & "' cy='" & _DotY & "' r='7' fill='" & _Col & "' stroke='#FFFFFF' stroke-width='2'/></svg>"
& "<div style='flex:1;'><div style='font-size:11.5px;font-weight:700;color:#CBD5E1;margin-bottom:4px;'>Peso en Cartera Total</div><div style='font-size:22px;font-weight:800;color:" & _Col & ";'>" & FORMAT(_Part, "0.0%") & "</div>"
& "<svg width='100%' height='10' style='margin-top:4px;'><rect width='100%' height='10' rx='5' fill='#0F172A'/><rect width='" & _PartPct & "%' height='10' rx='5' fill='" & _Col & "'/></svg></div></div>"
& "<div style='background:#1E293B;border-radius:10px;padding:8px 11px;font-size:12.5px;color:#E2E8F0;line-height:1.35;border-left:4px solid " & _Col & ";'>🚀 <b>Acción RFM:</b> " & _Acc & "</div></div>"
```

#### 58. `HTML Tooltip 04 Zona Supervision`
- **Intención y qué logra:** Tooltip narrativo con KPIs grandes, gráficos SVG multi-elemento y recomendación de negocio.
- **Cómo aplicarla:** Se vincula a una página oculta tipo `Tooltip` y a los gráficos del dashboard.

![Captura Real Tooltip 04](recursos/tt_04.png)

```dax
HTML Tooltip 04 Zona Supervision =
VAR _Zon = COALESCE(SELECTEDVALUE(vw_ReporteImpacto360[Vendedor]), SELECTEDVALUE(vw_ReporteImpacto360[Supervisor]), SELECTEDVALUE(vw_ReporteImpacto360[Zona]), "Equipo Comercial")
VAR _Ing = COALESCE([Ingresos Netos], 0)
VAR _Tasa = COALESCE([Tasa Entrega Exitosa %], 0)
VAR _Ped = COALESCE([Pedidos Totales], 0)
VAR _Ent = COALESCE([Pedidos Entregados], 0)
VAR _Inc = MAX(0, _Ped - _Ent)
VAR _Mrg = COALESCE([Margen Neto %], 0)
VAR _TasaPct = MIN(100, MAX(0, ROUND(_Tasa * 100, 0)))
VAR _Arc = ROUND(_TasaPct * 1.26, 1)
VAR _Col = IF(_Tasa >= 0.92, "#10B981", IF(_Tasa >= 0.88, "#F59E0B", "#EF4444"))
VAR _Est = IF(_Tasa >= 0.92, "🟢 SLA Óptimo", IF(_Tasa >= 0.88, "🟡 Seguimiento", "🔴 Alerta SLA"))
VAR _Nar = IF(_Tasa >= 0.92, "Cumplimiento superior al objetivo (" & FORMAT(_Ent, "#,##0") & " entregas exitosas).", "Atender " & FORMAT(_Inc, "#,##0") & " incidencias registradas para elevar el nivel de servicio.")
RETURN
"<div style='position:fixed;inset:0;width:100%;height:100%;box-sizing:border-box;font-family:Segoe UI,sans-serif;background:#0F172A;color:#F8FAFC;border:2px solid " & _Col & ";border-radius:14px;padding:14px 16px;display:flex;flex-direction:column;justify-content:space-between;'>"
& "<div style='display:flex;justify-content:space-between;align-items:center;border-bottom:1px solid #334155;padding-bottom:8px;'>"
& "<div style='font-size:15.5px;font-weight:800;color:#FFFFFF;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;max-width:270px;'>🗺️ " & _Zon & "</div>"
& "<span style='background:#1E293B;color:" & _Col & ";border:1px solid " & _Col & ";font-size:11.5px;font-weight:800;padding:3px 10px;border-radius:99px;'>" & _Est & "</span></div>"
& "<div style='display:flex;gap:8px;margin-top:8px;'>"
& "<div style='flex:1;background:#1E293B;border-radius:10px;padding:8px 10px;border-top:3px solid #38BDF8;'><div style='font-size:10.5px;color:#94A3B8;font-weight:700;'>💰 INGRESOS</div><div style='font-size:19px;font-weight:800;color:#FFFFFF;'>RD$ " & FORMAT(_Ing / 1000000, "#,##0.0") & "M</div></div>"
& "<div style='flex:1;background:#1E293B;border-radius:10px;padding:8px 10px;border-top:3px solid #A78BFA;'><div style='font-size:10.5px;color:#94A3B8;font-weight:700;'>📊 MARGEN</div><div style='font-size:19px;font-weight:800;color:#E2E8F0;'>" & FORMAT(_Mrg, "0.0%") & "</div></div>"
& "<div style='flex:1;background:#1E293B;border-radius:10px;padding:8px 10px;border-top:3px solid " & _Col & ";'><div style='font-size:10.5px;color:#94A3B8;font-weight:700;'>🧾 PEDIDOS</div><div style='font-size:19px;font-weight:800;color:" & _Col & ";'>" & FORMAT(_Ped, "#,##0") & "</div></div></div>"
& "<div style='background:#1E293B;border-radius:10px;padding:8px 12px;margin-top:8px;display:flex;align-items:center;gap:14px;'>"
& "<svg width='110' height='66' viewBox='0 0 110 66'><path d='M 15 58 A 40 40 0 0 1 95 58' fill='none' stroke='#0F172A' stroke-width='11' stroke-linecap='round'/><path d='M 15 58 A 40 40 0 0 1 95 58' fill='none' stroke='" & _Col & "' stroke-width='11' stroke-linecap='round' stroke-dasharray='" & _Arc & " 130'/><text x='55' y='54' text-anchor='middle' fill='#FFFFFF' font-size='15' font-weight='800'>" & FORMAT(_Tasa, "0.0%") & "</text></svg>"
& "<div style='flex:1;'><div style='font-size:11.5px;font-weight:700;color:#CBD5E1;margin-bottom:6px;'>Desglose de Cumplimiento</div>"
& "<div style='display:flex;justify-content:space-between;font-size:12px;margin-bottom:4px;'><span style='color:#10B981;font-weight:700;'>✅ Entregados</span><span style='font-weight:800;color:#FFFFFF;'>" & FORMAT(_Ent, "#,##0") & "</span></div>"
& "<div style='display:flex;justify-content:space-between;font-size:12px;'><span style='color:#EF4444;font-weight:700;'>⚠️ Incidencias</span><span style='font-weight:800;color:#F87171;'>" & FORMAT(_Inc, "#,##0") & "</span></div></div></div>"
& "<div style='background:#1E293B;border-radius:10px;padding:8px 11px;font-size:12.5px;color:#E2E8F0;line-height:1.35;border-left:4px solid " & _Col & ";'>💡 <b>Gestión:</b> " & _Nar & "</div></div>"
```

#### 59. `HTML Tooltip 05 Campanas Descuento`
- **Intención y qué logra:** Tooltip narrativo con KPIs grandes, gráficos SVG multi-elemento y recomendación de negocio.
- **Cómo aplicarla:** Se vincula a una página oculta tipo `Tooltip` y a los gráficos del dashboard.

![Captura Real Tooltip 05](recursos/tt_05.png)

```dax
HTML Tooltip 05 Campanas Descuento =
VAR _Niv = SELECTEDVALUE(vw_ReporteImpacto360[NivelDescuento], "Nivel de Descuento")
VAR _Ing = COALESCE([Ingresos Netos], 0)
VAR _Uti = COALESCE([Utilidad Neta], 0)
VAR _Mrg = COALESCE([Margen Neto %], 0)
VAR _Desc = COALESCE([Descuento Promedio %], 0)
VAR _Ped = COALESCE([Pedidos Totales], 0)
VAR _MrgPct = MIN(100, MAX(0, ROUND(_Mrg * 100, 0)))
VAR _DescPct = MIN(100, MAX(0, ROUND(_Desc * 100, 0)))
VAR _Col = IF(_Mrg >= 0.30, "#10B981", IF(_Mrg >= 0.22, "#F59E0B", "#EF4444"))
VAR _Est = IF(_Mrg >= 0.30, "🟢 Descuento Rentable", IF(_Mrg >= 0.22, "🟡 Margen Ajustado", "🔴 Erosión de Margen"))
VAR _Nar = IF(_Mrg >= 0.30, "Nivel de descuento saludable: impulsa volumen manteniendo margen >30%.", "Evaluar límite de descuento para proteger la utilidad neta.")
RETURN
"<div style='position:fixed;inset:0;width:100%;height:100%;box-sizing:border-box;font-family:Segoe UI,sans-serif;background:#0F172A;color:#F8FAFC;border:2px solid " & _Col & ";border-radius:14px;padding:14px 16px;display:flex;flex-direction:column;justify-content:space-between;'>"
& "<div style='display:flex;justify-content:space-between;align-items:center;border-bottom:1px solid #334155;padding-bottom:8px;'>"
& "<div style='font-size:16px;font-weight:800;color:#FFFFFF;'>🏷️ " & _Niv & "</div>"
& "<span style='background:#1E293B;color:" & _Col & ";border:1px solid " & _Col & ";font-size:11.5px;font-weight:800;padding:3px 10px;border-radius:99px;'>" & _Est & "</span></div>"
& "<div style='display:flex;gap:8px;margin-top:8px;'>"
& "<div style='flex:1;background:#1E293B;border-radius:10px;padding:8px 10px;border-top:3px solid #38BDF8;'><div style='font-size:10.5px;color:#94A3B8;font-weight:700;'>💰 INGRESOS</div><div style='font-size:19px;font-weight:800;color:#FFFFFF;'>RD$ " & FORMAT(_Ing / 1000000, "#,##0.0") & "M</div></div>"
& "<div style='flex:1;background:#1E293B;border-radius:10px;padding:8px 10px;border-top:3px solid " & _Col & ";'><div style='font-size:10.5px;color:#94A3B8;font-weight:700;'>💵 UTILIDAD</div><div style='font-size:19px;font-weight:800;color:" & _Col & ";'>RD$ " & FORMAT(_Uti / 1000000, "#,##0.0") & "M</div></div>"
& "<div style='flex:1;background:#1E293B;border-radius:10px;padding:8px 10px;border-top:3px solid #F59E0B;'><div style='font-size:10.5px;color:#94A3B8;font-weight:700;'>🧾 PEDIDOS</div><div style='font-size:19px;font-weight:800;color:#FDE68A;'>" & FORMAT(_Ped, "#,##0") & "</div></div></div>"
& "<div style='background:#1E293B;border-radius:10px;padding:9px 12px;margin-top:8px;'>"
& "<div style='font-size:11px;font-weight:700;color:#CBD5E1;margin-bottom:6px;'>Comparativa: Margen Neto % vs Descuento Promedio % (Meta 30%)</div>"
& "<svg width='100%' height='48' viewBox='0 0 400 48'>"
& "<text x='0' y='14' fill='#CBD5E1' font-size='11' font-weight='700'>Margen %</text><rect x='78' y='4' width='250' height='12' rx='6' fill='#0F172A'/><rect x='78' y='4' width='" & ROUND(_MrgPct * 2.5, 0) & "' height='12' rx='6' fill='" & _Col & "'/><line x1='153' y1='1' x2='153' y2='45' stroke='#FFFFFF' stroke-width='1.5' stroke-dasharray='3,2'/><text x='336' y='14' fill='" & _Col & "' font-size='11.5' font-weight='800'>" & FORMAT(_Mrg, "0.0%") & "</text>"
& "<text x='0' y='38' fill='#CBD5E1' font-size='11' font-weight='700'>Desc. %</text><rect x='78' y='28' width='250' height='12' rx='6' fill='#0F172A'/><rect x='78' y='28' width='" & ROUND(_DescPct * 2.5, 0) & "' height='12' rx='6' fill='#F59E0B'/><text x='336' y='38' fill='#F59E0B' font-size='11.5' font-weight='800'>" & FORMAT(_Desc, "0.0%") & "</text></svg></div>"
& "<div style='background:#1E293B;border-radius:10px;padding:8px 11px;font-size:12.5px;color:#E2E8F0;line-height:1.35;border-left:4px solid " & _Col & ";'>💡 <b>Pricing:</b> " & _Nar & "</div></div>"
```

#### 60. `HTML Tooltip 06 Cliente VIP Cartera`
- **Intención y qué logra:** Tooltip narrativo con KPIs grandes, gráficos SVG multi-elemento y recomendación de negocio.
- **Cómo aplicarla:** Se vincula a una página oculta tipo `Tooltip` y a los gráficos del dashboard.

![Captura Real Tooltip 06](recursos/tt_06.png)

```dax
HTML Tooltip 06 Cliente VIP Cartera =
VAR _Cli = SELECTEDVALUE(vw_ReporteImpacto360[Cliente], "Cliente")
VAR _Tip = SELECTEDVALUE(vw_ReporteImpacto360[TipoCliente], "")
VAR _Ciu = SELECTEDVALUE(vw_ReporteImpacto360[Ciudad], "")
VAR _Ing = COALESCE([Ingresos Netos], 0)
VAR _Uti = COALESCE([Utilidad Neta], 0)
VAR _Mrg = COALESCE([Margen Neto %], 0)
VAR _Ped = COALESCE([Pedidos Totales], 0)
VAR _Fid = COALESCE([Semaforo Fidelidad Cliente], "🟡 Ocasional")
VAR _Col = IF(CONTAINSSTRING(_Fid, "VIP") || CONTAINSSTRING(_Fid, "Frecuente"), "#10B981", IF(CONTAINSSTRING(_Fid, "Ocasional"), "#F59E0B", "#EF4444"))
VAR _MrgPct = MIN(100, MAX(0, ROUND(_Mrg * 100, 0)))
VAR _Dash = ROUND(_MrgPct * 1.88, 1)
VAR _PedPct = MIN(100, MAX(10, ROUND(DIVIDE(_Ped, 6, 0) * 100, 0)))
VAR _ValPct = MIN(100, MAX(8, ROUND(DIVIDE(_Ing, 1500000, 0) * 100, 0)))
VAR _Nar = IF(CONTAINSSTRING(_Fid, "VIP"), "Cuenta clave VIP; blindar relación con ejecutivo asignado y acuerdos anuales.", IF(CONTAINSSTRING(_Fid, "Riesgo"), "Baja recurrencia detectada; activar llamada comercial de rescate.", "Buena base activa; impulsar cross-selling para escalar a categoría VIP."))
RETURN
"<div style='position:fixed;inset:0;width:100%;height:100%;box-sizing:border-box;font-family:Segoe UI,sans-serif;background:#0F172A;color:#F8FAFC;border:2px solid " & _Col & ";border-radius:14px;padding:14px 16px;display:flex;flex-direction:column;justify-content:space-between;'>"
& "<div style='display:flex;justify-content:space-between;align-items:center;border-bottom:1px solid #334155;padding-bottom:8px;'>"
& "<div><div style='font-size:15.5px;font-weight:800;color:#FFFFFF;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;max-width:270px;'>💎 " & _Cli & "</div><div style='font-size:11px;color:#94A3B8;font-weight:600;'>" & _Tip & " • " & _Ciu & "</div></div>"
& "<span style='background:#1E293B;color:" & _Col & ";border:1px solid " & _Col & ";font-size:11.5px;font-weight:800;padding:3px 10px;border-radius:99px;'>" & _Fid & "</span></div>"
& "<div style='display:flex;gap:8px;margin-top:8px;'>"
& "<div style='flex:1;background:#1E293B;border-radius:10px;padding:8px 10px;border-top:3px solid #38BDF8;'><div style='font-size:10.5px;color:#94A3B8;font-weight:700;'>💰 INGRESOS</div><div style='font-size:18px;font-weight:800;color:#FFFFFF;'>RD$ " & FORMAT(_Ing / 1000, "#,##0") & "K</div></div>"
& "<div style='flex:1;background:#1E293B;border-radius:10px;padding:8px 10px;border-top:3px solid " & _Col & ";'><div style='font-size:10.5px;color:#94A3B8;font-weight:700;'>💵 UTILIDAD</div><div style='font-size:18px;font-weight:800;color:" & _Col & ";'>RD$ " & FORMAT(_Uti / 1000, "#,##0") & "K</div></div>"
& "<div style='flex:1;background:#1E293B;border-radius:10px;padding:8px 10px;border-top:3px solid #F59E0B;'><div style='font-size:10.5px;color:#94A3B8;font-weight:700;'>🧾 PEDIDOS</div><div style='font-size:18px;font-weight:800;color:#FDE68A;'>" & FORMAT(_Ped, "#,##0") & "</div></div></div>"
& "<div style='background:#1E293B;border-radius:10px;padding:8px 12px;margin-top:8px;display:flex;align-items:center;gap:14px;'>"
& "<svg width='72' height='72' viewBox='0 0 80 80'><circle cx='40' cy='40' r='30' fill='none' stroke='#0F172A' stroke-width='10'/><circle cx='40' cy='40' r='30' fill='none' stroke='" & _Col & "' stroke-width='10' stroke-dasharray='" & _Dash & " 188.5' transform='rotate(-90 40 40)'/><text x='40' y='44' text-anchor='middle' fill='#FFFFFF' font-size='13' font-weight='800'>" & FORMAT(_Mrg, "0%") & "</text></svg>"
& "<div style='flex:1;'><div style='font-size:11px;font-weight:700;color:#CBD5E1;margin-bottom:5px;'>Scorecard de Cuenta (vs Meta VIP)</div>"
& "<svg width='100%' height='44' viewBox='0 0 280 44'>"
& "<text x='0' y='12' fill='#94A3B8' font-size='10.5' font-weight='700'>Valor</text><rect x='58' y='2' width='175' height='11' rx='5' fill='#0F172A'/><rect x='58' y='2' width='" & ROUND(_ValPct * 1.75, 0) & "' height='11' rx='5' fill='#38BDF8'/><text x='239' y='12' fill='#38BDF8' font-size='10.5' font-weight='800'>" & _ValPct & "%</text>"
& "<text x='0' y='35' fill='#94A3B8' font-size='10.5' font-weight='700'>Frec.</text><rect x='58' y='25' width='175' height='11' rx='5' fill='#0F172A'/><rect x='58' y='25' width='" & ROUND(_PedPct * 1.75, 0) & "' height='11' rx='5' fill='" & _Col & "'/><text x='239' y='35' fill='" & _Col & "' font-size='10.5' font-weight='800'>" & _Ped & " ped.</text></svg></div></div>"
& "<div style='background:#1E293B;border-radius:10px;padding:8px 11px;font-size:12.5px;color:#E2E8F0;line-height:1.35;border-left:4px solid " & _Col & ";'>💡 <b>CRM:</b> " & _Nar & "</div></div>"
```

#### 61. `HTML Tooltip 07 Logistica Ciudad`
- **Intención y qué logra:** Tooltip narrativo con KPIs grandes, gráficos SVG multi-elemento y recomendación de negocio.
- **Cómo aplicarla:** Se vincula a una página oculta tipo `Tooltip` y a los gráficos del dashboard.

![Captura Real Tooltip 07](recursos/tt_07.png)

```dax
HTML Tooltip 07 Logistica Ciudad =
VAR _Ciu = SELECTEDVALUE(vw_ReporteImpacto360[Ciudad], "Ciudad")
VAR _Ped = COALESCE([Pedidos Totales], 0)
VAR _Ent = COALESCE([Pedidos Entregados], 0)
VAR _Can = COALESCE([Pedidos Cancelados], 0)
VAR _Dev = COALESCE([Pedidos Devueltos], 0)
VAR _Ave = MAX(0, _Ped - _Ent - _Can - _Dev)
VAR _Tasa = COALESCE([Tasa Entrega Exitosa %], 0)
VAR _WEnt = ROUND(DIVIDE(_Ent, _Ped, 0) * 380, 0)
VAR _WCan = ROUND(DIVIDE(_Can, _Ped, 0) * 380, 0)
VAR _WDev = ROUND(DIVIDE(_Dev, _Ped, 0) * 380, 0)
VAR _WAve = MAX(0, 380 - _WEnt - _WCan - _WDev)
VAR _Col = IF(_Tasa >= 0.92, "#10B981", IF(_Tasa >= 0.88, "#F59E0B", "#EF4444"))
VAR _Est = IF(_Tasa >= 0.92, "🟢 SLA Óptimo", IF(_Tasa >= 0.88, "🟡 SLA Aceptable", "🔴 SLA Crítico"))
VAR _Nar = _Ciu & " registra " & FORMAT(_Tasa, "0.0%") & " de entrega exitosa (" & FORMAT(_Can + _Dev + _Ave, "#,##0") & " incidencias totales)."
RETURN
"<div style='position:fixed;inset:0;width:100%;height:100%;box-sizing:border-box;font-family:Segoe UI,sans-serif;background:#0F172A;color:#F8FAFC;border:2px solid " & _Col & ";border-radius:14px;padding:14px 16px;display:flex;flex-direction:column;justify-content:space-between;'>"
& "<div style='display:flex;justify-content:space-between;align-items:center;border-bottom:1px solid #334155;padding-bottom:8px;'>"
& "<div style='font-size:16px;font-weight:800;color:#FFFFFF;'>🚚 " & _Ciu & "</div>"
& "<span style='background:#1E293B;color:" & _Col & ";border:1px solid " & _Col & ";font-size:11.5px;font-weight:800;padding:3px 10px;border-radius:99px;'>" & _Est & "</span></div>"
& "<div style='display:flex;gap:8px;margin-top:8px;'>"
& "<div style='flex:1;background:#1E293B;border-radius:10px;padding:8px 10px;border-top:3px solid #10B981;'><div style='font-size:10.5px;color:#94A3B8;font-weight:700;'>✅ ENTREGADOS</div><div style='font-size:19px;font-weight:800;color:#10B981;'>" & FORMAT(_Ent, "#,##0") & "</div></div>"
& "<div style='flex:1;background:#1E293B;border-radius:10px;padding:8px 10px;border-top:3px solid #EF4444;'><div style='font-size:10.5px;color:#94A3B8;font-weight:700;'>❌ CANCEL.</div><div style='font-size:19px;font-weight:800;color:#F87171;'>" & FORMAT(_Can, "#,##0") & "</div></div>"
& "<div style='flex:1;background:#1E293B;border-radius:10px;padding:8px 10px;border-top:3px solid #F59E0B;'><div style='font-size:10.5px;color:#94A3B8;font-weight:700;'>↩️ DEV./AVER.</div><div style='font-size:19px;font-weight:800;color:#FDE68A;'>" & FORMAT(_Dev + _Ave, "#,##0") & "</div></div></div>"
& "<div style='background:#1E293B;border-radius:10px;padding:9px 12px;margin-top:8px;'>"
& "<div style='display:flex;justify-content:space-between;font-size:11.5px;font-weight:700;margin-bottom:6px;'><span style='color:#CBD5E1;'>Distribución 100% de Estatus de Entrega</span><span style='color:" & _Col & ";font-size:14px;'>" & FORMAT(_Tasa, "0.0%") & "</span></div>"
& "<svg width='100%' height='18' viewBox='0 0 380 18'><rect x='0' y='2' width='" & _WEnt & "' height='14' rx='3' fill='#10B981'/><rect x='" & _WEnt & "' y='2' width='" & _WCan & "' height='14' fill='#EF4444'/><rect x='" & (_WEnt + _WCan) & "' y='2' width='" & _WDev & "' height='14' fill='#F59E0B'/><rect x='" & (_WEnt + _WCan + _WDev) & "' y='2' width='" & _WAve & "' height='14' rx='3' fill='#A855F7'/></svg>"
& "<div style='display:flex;justify-content:space-between;font-size:10.5px;color:#94A3B8;margin-top:5px;'><span>🟢 Entregado</span><span>🔴 Cancelado</span><span>🟡 Devuelto</span><span>🟣 Averiado</span></div></div>"
& "<div style='background:#1E293B;border-radius:10px;padding:8px 11px;font-size:12.5px;color:#E2E8F0;line-height:1.35;border-left:4px solid " & _Col & ";'>💡 <b>Logística:</b> " & _Nar & "</div></div>"
```

#### 62. `HTML Tooltip 08 Cobranza Pago`
- **Intención y qué logra:** Tooltip narrativo con KPIs grandes, gráficos SVG multi-elemento y recomendación de negocio.
- **Cómo aplicarla:** Se vincula a una página oculta tipo `Tooltip` y a los gráficos del dashboard.

![Captura Real Tooltip 08](recursos/tt_08.png)

```dax
HTML Tooltip 08 Cobranza Pago =
VAR _Cond = COALESCE(SELECTEDVALUE(vw_ReporteImpacto360[CondicionPago]), SELECTEDVALUE(vw_ReporteImpacto360[MetodoPago]), "Condición de Pago")
VAR _Ing = COALESCE([Ingresos Netos], 0)
VAR _Tot = COALESCE(CALCULATE([Ingresos Netos], ALL(vw_ReporteImpacto360[CondicionPago]), ALL(vw_ReporteImpacto360[MetodoPago])), 1)
VAR _Part = DIVIDE(_Ing, _Tot, 0)
VAR _Ped = COALESCE([Pedidos Totales], 0)
VAR _Tkt = DIVIDE(_Ing, _Ped, 0)
VAR _PartPct = MIN(100, MAX(0, ROUND(_Part * 100, 0)))
VAR _Dash = ROUND(_PartPct * 1.88, 1)
VAR _Col = IF(CONTAINSSTRING(_Cond, "Contado") || CONTAINSSTRING(_Cond, "Efectivo"), "#10B981", IF(CONTAINSSTRING(_Cond, "15") || CONTAINSSTRING(_Cond, "Transferencia"), "#38BDF8", "#F59E0B"))
VAR _Est = IF(CONTAINSSTRING(_Cond, "Contado"), "🟢 Liquidez Inmediata", IF(CONTAINSSTRING(_Cond, "60"), "🔴 Crédito Extendido", "🟡 Flujo Programado"))
VAR _Nar = "Concentra " & FORMAT(_Part, "0.0%") & " de la facturación con ticket promedio de RD$ " & FORMAT(_Tkt / 1000, "#,##0") & "K por pedido."
RETURN
"<div style='position:fixed;inset:0;width:100%;height:100%;box-sizing:border-box;font-family:Segoe UI,sans-serif;background:#0F172A;color:#F8FAFC;border:2px solid " & _Col & ";border-radius:14px;padding:14px 16px;display:flex;flex-direction:column;justify-content:space-between;'>"
& "<div style='display:flex;justify-content:space-between;align-items:center;border-bottom:1px solid #334155;padding-bottom:8px;'>"
& "<div style='font-size:16px;font-weight:800;color:#FFFFFF;'>💳 " & _Cond & "</div>"
& "<span style='background:#1E293B;color:" & _Col & ";border:1px solid " & _Col & ";font-size:11.5px;font-weight:800;padding:3px 10px;border-radius:99px;'>" & _Est & "</span></div>"
& "<div style='display:flex;gap:8px;margin-top:8px;'>"
& "<div style='flex:1;background:#1E293B;border-radius:10px;padding:8px 10px;border-top:3px solid #38BDF8;'><div style='font-size:10.5px;color:#94A3B8;font-weight:700;'>💰 FACTURADO</div><div style='font-size:19px;font-weight:800;color:#FFFFFF;'>RD$ " & FORMAT(_Ing / 1000000, "#,##0.0") & "M</div></div>"
& "<div style='flex:1;background:#1E293B;border-radius:10px;padding:8px 10px;border-top:3px solid " & _Col & ";'><div style='font-size:10.5px;color:#94A3B8;font-weight:700;'>🧾 PEDIDOS</div><div style='font-size:19px;font-weight:800;color:" & _Col & ";'>" & FORMAT(_Ped, "#,##0") & "</div></div>"
& "<div style='flex:1;background:#1E293B;border-radius:10px;padding:8px 10px;border-top:3px solid #A78BFA;'><div style='font-size:10.5px;color:#94A3B8;font-weight:700;'>💳 TICKET</div><div style='font-size:19px;font-weight:800;color:#E2E8F0;'>RD$ " & FORMAT(_Tkt / 1000, "#,##0") & "K</div></div></div>"
& "<div style='background:#1E293B;border-radius:10px;padding:8px 12px;margin-top:8px;display:flex;align-items:center;gap:14px;'>"
& "<svg width='74' height='74' viewBox='0 0 80 80'><circle cx='40' cy='40' r='30' fill='none' stroke='#0F172A' stroke-width='10'/><circle cx='40' cy='40' r='30' fill='none' stroke='" & _Col & "' stroke-width='10' stroke-dasharray='" & _Dash & " 188.5' transform='rotate(-90 40 40)'/><text x='40' y='44' text-anchor='middle' fill='#FFFFFF' font-size='14' font-weight='800'>" & _PartPct & "%</text></svg>"
& "<div style='flex:1;'><div style='font-size:12px;font-weight:700;color:#CBD5E1;margin-bottom:4px;'>Peso en Facturación Total</div><div style='font-size:11.5px;color:#94A3B8;margin-bottom:6px;'>Participación activa de esta modalidad de cobro sobre el total general.</div>"
& "<svg width='100%' height='10'><rect width='100%' height='10' rx='5' fill='#0F172A'/><rect width='" & _PartPct & "%' height='10' rx='5' fill='" & _Col & "'/></svg></div></div>"
& "<div style='background:#1E293B;border-radius:10px;padding:8px 11px;font-size:12.5px;color:#E2E8F0;line-height:1.35;border-left:4px solid " & _Col & ";'>💡 <b>Tesorería:</b> " & _Nar & "</div></div>"
```

#### 63. `HTML Tooltip 09 Incidencias Tendencia`
- **Intención y qué logra:** Tooltip narrativo con KPIs grandes, gráficos SVG multi-elemento y recomendación de negocio.
- **Cómo aplicarla:** Se vincula a una página oculta tipo `Tooltip` y a los gráficos del dashboard.

![Captura Real Tooltip 09](recursos/tt_09.png)

```dax
HTML Tooltip 09 Incidencias Tendencia =
VAR _Mes = SELECTEDVALUE(Dim_Calendario[Mes], "Periodo")
VAR _Ped = COALESCE([Pedidos Totales], 0)
VAR _Can = COALESCE([Pedidos Cancelados], 0)
VAR _Dev = COALESCE([Pedidos Devueltos], 0)
VAR _Inc = MAX(0, _Ped - COALESCE([Pedidos Entregados], 0))
VAR _Ave = MAX(0, _Inc - _Can - _Dev)
VAR _TasaInc = DIVIDE(_Inc, _Ped, 0)
VAR _Imp = COALESCE([Impacto Cancelados], 0)
VAR _MaxC = MAX(1, MAX(_Can, MAX(_Dev, _Ave)))
VAR _HCan = ROUND(DIVIDE(_Can, _MaxC, 0) * 44, 0)
VAR _HDev = ROUND(DIVIDE(_Dev, _MaxC, 0) * 44, 0)
VAR _HAve = ROUND(DIVIDE(_Ave, _MaxC, 0) * 44, 0)
VAR _Col = IF(_TasaInc <= 0.08, "#10B981", IF(_TasaInc <= 0.12, "#F59E0B", "#EF4444"))
VAR _Est = IF(_TasaInc <= 0.08, "🟢 Bajo Control", IF(_TasaInc <= 0.12, "🟡 Atención", "🔴 Pico Crítico"))
VAR _Nar = "Se registraron " & FORMAT(_Inc, "#,##0") & " incidencias (" & FORMAT(_TasaInc, "0.0%") & " de los pedidos del mes)."
RETURN
"<div style='position:fixed;inset:0;width:100%;height:100%;box-sizing:border-box;font-family:Segoe UI,sans-serif;background:#0F172A;color:#F8FAFC;border:2px solid " & _Col & ";border-radius:14px;padding:14px 16px;display:flex;flex-direction:column;justify-content:space-between;'>"
& "<div style='display:flex;justify-content:space-between;align-items:center;border-bottom:1px solid #334155;padding-bottom:8px;'>"
& "<div style='font-size:16px;font-weight:800;color:#FFFFFF;'>⚠️ Incidencias • " & _Mes & "</div>"
& "<span style='background:#1E293B;color:" & _Col & ";border:1px solid " & _Col & ";font-size:11.5px;font-weight:800;padding:3px 10px;border-radius:99px;'>" & _Est & "</span></div>"
& "<div style='display:flex;gap:8px;margin-top:8px;'>"
& "<div style='flex:1;background:#1E293B;border-radius:10px;padding:8px 10px;border-top:3px solid " & _Col & ";'><div style='font-size:10.5px;color:#94A3B8;font-weight:700;'>🚨 INCIDENCIAS</div><div style='font-size:19px;font-weight:800;color:" & _Col & ";'>" & FORMAT(_Inc, "#,##0") & "</div></div>"
& "<div style='flex:1;background:#1E293B;border-radius:10px;padding:8px 10px;border-top:3px solid #F87171;'><div style='font-size:10.5px;color:#94A3B8;font-weight:700;'>💸 IMPACTO</div><div style='font-size:19px;font-weight:800;color:#F87171;'>RD$ " & FORMAT(_Imp / 1000000, "#,##0.0") & "M</div></div>"
& "<div style='flex:1;background:#1E293B;border-radius:10px;padding:8px 10px;border-top:3px solid #F59E0B;'><div style='font-size:10.5px;color:#94A3B8;font-weight:700;'>📉 TASA %</div><div style='font-size:19px;font-weight:800;color:#FDE68A;'>" & FORMAT(_TasaInc, "0.0%") & "</div></div></div>"
& "<div style='background:#1E293B;border-radius:10px;padding:8px 12px;margin-top:8px;'>"
& "<div style='font-size:11px;font-weight:700;color:#CBD5E1;margin-bottom:4px;'>Desglose por Tipo de Incidencia (Pedidos)</div>"
& "<svg width='100%' height='66' viewBox='0 0 380 66'>"
& "<rect x='30' y='" & (50 - _HCan) & "' width='70' height='" & _HCan & "' rx='5' fill='#EF4444'/><text x='65' y='" & (46 - _HCan) & "' text-anchor='middle' fill='#F87171' font-size='11' font-weight='800'>" & _Can & "</text><text x='65' y='63' text-anchor='middle' fill='#CBD5E1' font-size='10.5'>Cancelados</text>"
& "<rect x='155' y='" & (50 - _HDev) & "' width='70' height='" & _HDev & "' rx='5' fill='#F59E0B'/><text x='190' y='" & (46 - _HDev) & "' text-anchor='middle' fill='#FDE68A' font-size='11' font-weight='800'>" & _Dev & "</text><text x='190' y='63' text-anchor='middle' fill='#CBD5E1' font-size='10.5'>Devueltos</text>"
& "<rect x='280' y='" & (50 - _HAve) & "' width='70' height='" & _HAve & "' rx='5' fill='#A855F7'/><text x='315' y='" & (46 - _HAve) & "' text-anchor='middle' fill='#D8B4FE' font-size='11' font-weight='800'>" & _Ave & "</text><text x='315' y='63' text-anchor='middle' fill='#CBD5E1' font-size='10.5'>Averiados</text></svg></div>"
& "<div style='background:#1E293B;border-radius:10px;padding:8px 11px;font-size:12.5px;color:#E2E8F0;line-height:1.35;border-left:4px solid " & _Col & ";'>💡 <b>Auditoría:</b> " & _Nar & "</div></div>"
```

#### 64. `HTML Tooltip 10 Producto Inventario`
- **Intención y qué logra:** Tooltip narrativo con KPIs grandes, gráficos SVG multi-elemento y recomendación de negocio.
- **Cómo aplicarla:** Se vincula a una página oculta tipo `Tooltip` y a los gráficos del dashboard.

![Captura Real Tooltip 10](recursos/tt_10.png)

```dax
HTML Tooltip 10 Producto Inventario =
VAR _Prod = SELECTEDVALUE(vw_ReporteImpacto360[Producto], "Producto")
VAR _Cat = SELECTEDVALUE(vw_ReporteImpacto360[Categoria], "")
VAR _Ing = COALESCE([Ingresos Netos], 0)
VAR _Uti = COALESCE([Utilidad Neta], 0)
VAR _Mrg = COALESCE([Margen Neto %], 0)
VAR _Stk = COALESCE([Stock Actual Total], 0)
VAR _Col = IF(_Stk < 20, "#EF4444", IF(_Stk <= 45, "#F59E0B", "#10B981"))
VAR _Est = IF(_Stk < 20, "🔴 Stock Crítico", IF(_Stk <= 45, "🟡 Stock Alerta", "🟢 Stock Óptimo"))
VAR _PosX = MIN(372, MAX(8, ROUND(DIVIDE(_Stk, 100, 0) * 380, 0)))
VAR _Nar = IF(_Stk < 20, "Reposición urgente recomendada para evitar quiebre de stock y pérdida de ventas.", IF(_Stk <= 45, "Monitorear rotación semanal y programar orden de compra.", "Inventario saludable para cubrir la demanda proyectada sin riesgo."))
RETURN
"<div style='position:fixed;inset:0;width:100%;height:100%;box-sizing:border-box;font-family:Segoe UI,sans-serif;background:#0F172A;color:#F8FAFC;border:2px solid " & _Col & ";border-radius:14px;padding:14px 16px;display:flex;flex-direction:column;justify-content:space-between;'>"
& "<div style='display:flex;justify-content:space-between;align-items:center;border-bottom:1px solid #334155;padding-bottom:8px;'>"
& "<div><div style='font-size:15.5px;font-weight:800;color:#FFFFFF;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;max-width:270px;'>🏆 " & _Prod & "</div><div style='font-size:11px;color:#94A3B8;font-weight:600;'>" & _Cat & "</div></div>"
& "<span style='background:#1E293B;color:" & _Col & ";border:1px solid " & _Col & ";font-size:11.5px;font-weight:800;padding:3px 10px;border-radius:99px;'>" & _Est & "</span></div>"
& "<div style='display:flex;gap:8px;margin-top:8px;'>"
& "<div style='flex:1;background:#1E293B;border-radius:10px;padding:8px 10px;border-top:3px solid #38BDF8;'><div style='font-size:10.5px;color:#94A3B8;font-weight:700;'>💰 INGRESOS</div><div style='font-size:19px;font-weight:800;color:#FFFFFF;'>RD$ " & FORMAT(_Ing / 1000000, "#,##0.0") & "M</div></div>"
& "<div style='flex:1;background:#1E293B;border-radius:10px;padding:8px 10px;border-top:3px solid #10B981;'><div style='font-size:10.5px;color:#94A3B8;font-weight:700;'>💵 UTILIDAD</div><div style='font-size:19px;font-weight:800;color:#10B981;'>RD$ " & FORMAT(_Uti / 1000000, "#,##0.0") & "M</div></div>"
& "<div style='flex:1;background:#1E293B;border-radius:10px;padding:8px 10px;border-top:3px solid #A78BFA;'><div style='font-size:10.5px;color:#94A3B8;font-weight:700;'>📊 MARGEN</div><div style='font-size:19px;font-weight:800;color:#E2E8F0;'>" & FORMAT(_Mrg, "0.0%") & "</div></div></div>"
& "<div style='background:#1E293B;border-radius:10px;padding:9px 12px;margin-top:8px;'>"
& "<div style='display:flex;justify-content:space-between;font-size:11.5px;font-weight:700;margin-bottom:6px;'><span style='color:#CBD5E1;'>Termómetro de Inventario (Crítico &lt;20 | Alerta 20-45 | Óptimo &gt;45)</span><span style='color:" & _Col & ";font-size:14px;'>" & FORMAT(_Stk, "#,##0") & " uds</span></div>"
& "<svg width='100%' height='24' viewBox='0 0 380 24'><rect x='0' y='6' width='76' height='12' rx='4' fill='#EF4444'/><rect x='78' y='6' width='95' height='12' fill='#F59E0B'/><rect x='175' y='6' width='205' height='12' rx='4' fill='#10B981'/><circle cx='" & _PosX & "' cy='12' r='7' fill='#FFFFFF' stroke='#0F172A' stroke-width='2.5'/></svg></div>"
& "<div style='background:#1E293B;border-radius:10px;padding:8px 11px;font-size:12.5px;color:#E2E8F0;line-height:1.35;border-left:4px solid " & _Col & ";'>💡 <b>Inventario:</b> " & _Nar & "</div></div>"
```

#### 65. `HTML Tooltip 11 Clientes ABC Ejecutivo`
- **Intención y qué logra:** Tooltip narrativo con KPIs grandes, gráficos SVG multi-elemento y recomendación de negocio.
- **Cómo aplicarla:** Se vincula a una página oculta tipo `Tooltip` y a los gráficos del dashboard.

![Captura Real Tooltip 11](recursos/tt_11.png)

```dax
HTML Tooltip 11 Clientes ABC Ejecutivo =
VAR _Tit = COALESCE(SELECTEDVALUE(vw_Clientes360_ABC[Cliente]), SELECTEDVALUE(vw_Clientes360_ABC[SegmentoABC]), SELECTEDVALUE(vw_Clientes360_ABC[EstatusActividad]), "Cartera Clientes ABC")
VAR _Seg = SELECTEDVALUE(vw_Clientes360_ABC[SegmentoABC], "Múltiples Clases")
VAR _EstAct = SELECTEDVALUE(vw_Clientes360_ABC[EstatusActividad], "Consolidado")
VAR _Cli = COALESCE([ABC Total Cartera], 0)
VAR _TotCli = COALESCE(CALCULATE([ABC Total Cartera], ALL(vw_Clientes360_ABC)), 1)
VAR _Ing = COALESCE([ABC Ingresos Netos], 0)
VAR _TotIng = COALESCE(CALCULATE([ABC Ingresos Netos], ALL(vw_Clientes360_ABC)), 1)
VAR _Ped = COALESCE([ABC Pedidos Totales], 0)
VAR _Ant = COALESCE([ABC Antiguedad Prom Dias], 0)
VAR _Rec = COALESCE([ABC Recencia Prom Dias], 0)
VAR _PartIng = DIVIDE(_Ing, _TotIng, 0)
VAR _PartCli = DIVIDE(_Cli, _TotCli, 0)
VAR _IngPct = MIN(100, MAX(0, ROUND(_PartIng * 100, 0)))
VAR _CliPct = MIN(100, MAX(0, ROUND(_PartCli * 100, 0)))
VAR _Dash = ROUND(_IngPct * 1.88, 1)
VAR _Col = SWITCH(TRUE(), CONTAINSSTRING(_Seg, "A -") || _EstAct = "Activo Reciente", "#10B981", CONTAINSSTRING(_Seg, "B -") || _EstAct = "Esporádico (1 compra)", "#38BDF8", CONTAINSSTRING(_Seg, "C -") || _EstAct = "En Riesgo", "#F59E0B", "#EF4444")
VAR _Badge = SWITCH(TRUE(), CONTAINSSTRING(_Seg, "A -"), "🟢 Clase A • Vital 80%", CONTAINSSTRING(_Seg, "B -"), "🔵 Clase B • Intermedio", CONTAINSSTRING(_Seg, "C -"), "🟡 Clase C • Cola Larga", CONTAINSSTRING(_Seg, "D -"), "⚫ Sin Compras (0%)", "📊 " & _EstAct)
VAR _Nar = SWITCH(TRUE(), CONTAINSSTRING(_Seg, "D -") || _Ped = 0, "Cuentas registradas sin ninguna transacción; activar campaña de bienvenida y primer pedido.", CONTAINSSTRING(_Seg, "A -"), "Núcleo vital de Pareto: concentra el mayor aporte de ingresos (" & FORMAT(_PartIng, "0.0%") & ") con alta prioridad de retención.", "Representa " & FORMAT(_PartCli, "0.0%") & " de la cartera y aporta " & FORMAT(_PartIng, "0.0%") & " de los ingresos; potencial de upselling y reactivación.")
RETURN
"<div style='position:fixed;inset:0;width:100%;height:100%;box-sizing:border-box;font-family:Segoe UI,sans-serif;background:#0F172A;color:#F8FAFC;border:2px solid " & _Col & ";border-radius:14px;padding:16px 18px;display:flex;flex-direction:column;justify-content:space-between;'>"
& "<div style='display:flex;justify-content:space-between;align-items:center;border-bottom:1px solid #334155;padding-bottom:8px;'>"
& "<div><div style='font-size:17px;font-weight:800;color:#FFFFFF;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;max-width:300px;'>🎯 " & _Tit & "</div><div style='font-size:11.5px;color:#94A3B8;font-weight:600;'>Resumen Ejecutivo • Pareto ABC & Retención</div></div>"
& "<span style='background:#1E293B;color:" & _Col & ";border:1px solid " & _Col & ";font-size:11.5px;font-weight:800;padding:4px 11px;border-radius:99px;'>" & _Badge & "</span></div>"
& "<div style='display:flex;gap:8px;margin-top:8px;'>"
& "<div style='flex:1;background:#1E293B;border-radius:10px;padding:8px 10px;border-top:3px solid #38BDF8;'><div style='font-size:10.5px;color:#94A3B8;font-weight:700;'>💰 INGRESOS</div><div style='font-size:18px;font-weight:800;color:#FFFFFF;'>RD$ " & FORMAT(_Ing / 1000000, "#,##0.0") & "M</div></div>"
& "<div style='flex:1;background:#1E293B;border-radius:10px;padding:8px 10px;border-top:3px solid " & _Col & ";'><div style='font-size:10.5px;color:#94A3B8;font-weight:700;'>👥 CLIENTES</div><div style='font-size:18px;font-weight:800;color:" & _Col & ";'>" & FORMAT(_Cli, "#,##0") & "</div></div>"
& "<div style='flex:1;background:#1E293B;border-radius:10px;padding:8px 10px;border-top:3px solid #A78BFA;'><div style='font-size:10.5px;color:#94A3B8;font-weight:700;'>🧾 PEDIDOS</div><div style='font-size:18px;font-weight:800;color:#E2E8F0;'>" & FORMAT(_Ped, "#,##0") & "</div></div>"
& "<div style='flex:1;background:#1E293B;border-radius:10px;padding:8px 10px;border-top:3px solid #F59E0B;'><div style='font-size:10.5px;color:#94A3B8;font-weight:700;'>⏳ ANTIGÜEDAD</div><div style='font-size:18px;font-weight:800;color:#FDE68A;'>" & FORMAT(_Ant, "#,##0") & "d</div></div></div>"
& "<div style='background:#1E293B;border-radius:10px;padding:10px 14px;margin-top:8px;display:flex;align-items:center;gap:16px;'>"
& "<svg width='78' height='78' viewBox='0 0 80 80'><circle cx='40' cy='40' r='30' fill='none' stroke='#0F172A' stroke-width='10'/><circle cx='40' cy='40' r='30' fill='none' stroke='" & _Col & "' stroke-width='10' stroke-dasharray='" & _Dash & " 188.5' transform='rotate(-90 40 40)'/><text x='40' y='44' text-anchor='middle' fill='#FFFFFF' font-size='14' font-weight='800'>" & _IngPct & "%</text></svg>"
& "<div style='flex:1;'><div style='font-size:11.5px;font-weight:700;color:#CBD5E1;margin-bottom:6px;'>Balance Pareto: % Ingresos vs % Cartera (Recencia: " & FORMAT(_Rec, "#,##0") & "d)</div>"
& "<svg width='100%' height='48' viewBox='0 0 340 48'>"
& "<text x='0' y='13' fill='#94A3B8' font-size='11' font-weight='700'>Ingresos</text><rect x='68' y='3' width='215' height='12' rx='6' fill='#0F172A'/><rect x='68' y='3' width='" & ROUND(_IngPct * 2.15, 0) & "' height='12' rx='6' fill='" & _Col & "'/><text x='290' y='13' fill='" & _Col & "' font-size='11.5' font-weight='800'>" & FORMAT(_PartIng, "0.0%") & "</text>"
& "<text x='0' y='38' fill='#94A3B8' font-size='11' font-weight='700'>Cartera</text><rect x='68' y='28' width='215' height='12' rx='6' fill='#0F172A'/><rect x='68' y='28' width='" & ROUND(_CliPct * 2.15, 0) & "' height='12' rx='6' fill='#38BDF8'/><text x='290' y='38' fill='#38BDF8' font-size='11.5' font-weight='800'>" & FORMAT(_PartCli, "0.0%") & "</text></svg></div></div>"
& "<div style='background:#1E293B;border-radius:10px;padding:9px 12px;font-size:13px;color:#E2E8F0;line-height:1.38;border-left:4px solid " & _Col & ";'>💡 <b>Resumen Ejecutivo:</b> " & _Nar & "</div></div>"
```


### 📂 `08. Clientes ABC` (15 medidas)

#### 66. `ABC Total Cartera`
- **Intención y qué logra:** Indicador de ciclo de vida, Pareto ABC (80/20) y retención de cartera de clientes.
- **Cómo aplicarla:** Usar en la Página #5 (`Clientes ABC & Pareto`) para estrategias CRM.
```dax
ABC Total Cartera =
COALESCE(COUNTROWS(vw_Clientes360_ABC), 0)
```

#### 67. `ABC Clientes Clase A`
- **Intención y qué logra:** Indicador de ciclo de vida, Pareto ABC (80/20) y retención de cartera de clientes.
- **Cómo aplicarla:** Usar en la Página #5 (`Clientes ABC & Pareto`) para estrategias CRM.
```dax
ABC Clientes Clase A =
COALESCE(CALCULATE(COUNTROWS(vw_Clientes360_ABC), vw_Clientes360_ABC[SegmentoABC] = "A - Vitales (80%)"), 0)
```

#### 68. `ABC Clientes Sin Compras`
- **Intención y qué logra:** Indicador de ciclo de vida, Pareto ABC (80/20) y retención de cartera de clientes.
- **Cómo aplicarla:** Usar en la Página #5 (`Clientes ABC & Pareto`) para estrategias CRM.
```dax
ABC Clientes Sin Compras =
COALESCE(CALCULATE(COUNTROWS(vw_Clientes360_ABC), vw_Clientes360_ABC[TotalPedidos] = 0), 0)
```

#### 69. `ABC Tasa Retencion %`
- **Intención y qué logra:** Indicador relativo (%) que mide desempeño, cumplimiento o crecimiento interanual.
- **Cómo aplicarla:** Usar en KPIs de control, líneas de tendencia y semáforos SLA.
```dax
ABC Tasa Retencion % =
COALESCE(DIVIDE(CALCULATE(COUNTROWS(vw_Clientes360_ABC), vw_Clientes360_ABC[EstatusActividad] = "Activo Reciente"), COUNTROWS(vw_Clientes360_ABC), 0), 0)
```

#### 70. `ABC Antiguedad Prom Dias`
- **Intención y qué logra:** Indicador de ciclo de vida, Pareto ABC (80/20) y retención de cartera de clientes.
- **Cómo aplicarla:** Usar en la Página #5 (`Clientes ABC & Pareto`) para estrategias CRM.
```dax
ABC Antiguedad Prom Dias =
COALESCE(CALCULATE(AVERAGE(vw_Clientes360_ABC[AntiguedadDias]), vw_Clientes360_ABC[TotalPedidos] > 0), 0)
```

#### 71. `ABC Ingresos Netos`
- **Intención y qué logra:** Cuantifica la facturación neta después de descuentos aplicados.
- **Cómo aplicarla:** Base para comparativas YoY, Pareto ABC y participación por segmento.
```dax
ABC Ingresos Netos =
COALESCE(SUM(vw_Clientes360_ABC[IngresosNetos]), 0)
```

#### 72. `ABC Ingresos Netos RD$`
- **Intención y qué logra:** Versión formateada en moneda dominicana (`RD$ #,##0`) protegida con `COALESCE`.
- **Cómo aplicarla:** Ideal para tablas ejecutivas, etiquetas de datos y tarjetas.
```dax
ABC Ingresos Netos RD$ =
"RD$ " & FORMAT(COALESCE([ABC Ingresos Netos], 0), "#,##0")
```

#### 73. `ABC Pedidos Totales`
- **Intención y qué logra:** Cuantifica el volumen operativo de transacciones o unidades despachadas.
- **Cómo aplicarla:** Usar en evolución temporal, logística y frecuencia de compra.
```dax
ABC Pedidos Totales =
COALESCE(SUM(vw_Clientes360_ABC[TotalPedidos]), 0)
```

#### 74. `ABC Recencia Prom Dias`
- **Intención y qué logra:** Indicador de ciclo de vida, Pareto ABC (80/20) y retención de cartera de clientes.
- **Cómo aplicarla:** Usar en la Página #5 (`Clientes ABC & Pareto`) para estrategias CRM.
```dax
ABC Recencia Prom Dias =
COALESCE(CALCULATE(AVERAGE(vw_Clientes360_ABC[DiasRecencia]), vw_Clientes360_ABC[TotalPedidos] > 0), 0)
```

#### 75. `ABC Semaforo Cartera`
- **Intención y qué logra:** Indicador condicional con emojis (`🟢/🟡/🔴`) según umbrales de negocio.
- **Cómo aplicarla:** Se agrega como última columna en tablas/matrices para lectura instantánea.
```dax
ABC Semaforo Cartera =
VAR _E = SELECTEDVALUE(vw_Clientes360_ABC[EstatusActividad], "Sin Compras (Nunca)") RETURN SWITCH(_E, "Activo Reciente", "🟢 Activo", "Esporádico (1 compra)", "🟡 Esporádico", "En Riesgo", "🟠 En Riesgo", "Dormido (>1 año)", "🔴 Dormido", "⚫ Sin Compras")
```

#### 76. `HTML KPI P5 1 Total Cartera`
- **Intención y qué logra:** Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual.
- **Cómo aplicarla:** Se asigna al visual `HTML Content` en la fila superior de KPIs.

![KPI Card Cartera Total](recursos/kpi_p5_1.png)

```dax
HTML KPI P5 1 Total Cartera =
VAR _Val = FORMAT([ABC Total Cartera], "#,##0")
VAR _Sub = "<span style='background:#DBEAFE;color:#1E40AF;font-weight:700;padding:1px 5px;border-radius:4px;'>100%</span><span>Base Clientes</span>"
RETURN
"<div style='position:fixed;inset:0;width:100%;height:100%;box-sizing:border-box;font-family:Segoe UI,sans-serif;background:#FFFFFF;border:1px solid #E2E8F0;border-top:4px solid #1E3A8A;border-radius:8px;padding:7px 11px;display:flex;flex-direction:column;justify-content:space-between;overflow:hidden;'>"
& "<div style='font-size:11px;font-weight:600;color:#475569;display:flex;align-items:center;gap:5px;white-space:nowrap;'><span>👥</span><span>Cartera Total</span></div>"
& "<div style='font-size:20px;font-weight:800;color:#0F172A;line-height:1.1;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;'>" & _Val & "</div>"
& "<div style='font-size:10px;color:#64748B;display:flex;align-items:center;gap:5px;white-space:nowrap;'>" & _Sub & "</div></div>"
```

#### 77. `HTML KPI P5 2 Clase A Pareto`
- **Intención y qué logra:** Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual.
- **Cómo aplicarla:** Se asigna al visual `HTML Content` en la fila superior de KPIs.

![KPI Card Clase A (80% Ing.)](recursos/kpi_p5_2.png)

```dax
HTML KPI P5 2 Clase A Pareto =
VAR _Val = FORMAT([ABC Clientes Clase A], "#,##0")
VAR _Sub = "<span style='background:#DCFCE7;color:#166534;font-weight:700;padding:1px 5px;border-radius:4px;'>" & FORMAT(DIVIDE([ABC Clientes Clase A], [ABC Total Cartera], 0), "0.0%") & "</span><span>Pareto Vital</span>"
RETURN
"<div style='position:fixed;inset:0;width:100%;height:100%;box-sizing:border-box;font-family:Segoe UI,sans-serif;background:#FFFFFF;border:1px solid #E2E8F0;border-top:4px solid #10B981;border-radius:8px;padding:7px 11px;display:flex;flex-direction:column;justify-content:space-between;overflow:hidden;'>"
& "<div style='font-size:11px;font-weight:600;color:#475569;display:flex;align-items:center;gap:5px;white-space:nowrap;'><span>🏆</span><span>Clase A (80% Ing.)</span></div>"
& "<div style='font-size:20px;font-weight:800;color:#0F172A;line-height:1.1;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;'>" & _Val & "</div>"
& "<div style='font-size:10px;color:#64748B;display:flex;align-items:center;gap:5px;white-space:nowrap;'>" & _Sub & "</div></div>"
```

#### 78. `HTML KPI P5 3 Tasa Retencion`
- **Intención y qué logra:** Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual.
- **Cómo aplicarla:** Se asigna al visual `HTML Content` en la fila superior de KPIs.

![KPI Card Activos Recientes](recursos/kpi_p5_3.png)

```dax
HTML KPI P5 3 Tasa Retencion =
VAR _Val = FORMAT([ABC Tasa Retencion %], "0.0%")
VAR _Sub = "<span style='background:#E0F2FE;color:#0369A1;font-weight:700;padding:1px 5px;border-radius:4px;'>&lt;=180d</span><span>Última Compra</span>"
RETURN
"<div style='position:fixed;inset:0;width:100%;height:100%;box-sizing:border-box;font-family:Segoe UI,sans-serif;background:#FFFFFF;border:1px solid #E2E8F0;border-top:4px solid #0284C7;border-radius:8px;padding:7px 11px;display:flex;flex-direction:column;justify-content:space-between;overflow:hidden;'>"
& "<div style='font-size:11px;font-weight:600;color:#475569;display:flex;align-items:center;gap:5px;white-space:nowrap;'><span>🔄</span><span>Activos Recientes</span></div>"
& "<div style='font-size:20px;font-weight:800;color:#0F172A;line-height:1.1;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;'>" & _Val & "</div>"
& "<div style='font-size:10px;color:#64748B;display:flex;align-items:center;gap:5px;white-space:nowrap;'>" & _Sub & "</div></div>"
```

#### 79. `HTML KPI P5 4 Sin Compras`
- **Intención y qué logra:** Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual.
- **Cómo aplicarla:** Se asigna al visual `HTML Content` en la fila superior de KPIs.

![KPI Card Sin Compras (Nunca)](recursos/kpi_p5_4.png)

```dax
HTML KPI P5 4 Sin Compras =
VAR _Val = FORMAT([ABC Clientes Sin Compras], "#,##0")
VAR _Sub = "<span style='background:#FEE2E2;color:#991B1B;font-weight:700;padding:1px 5px;border-radius:4px;'>" & FORMAT(DIVIDE([ABC Clientes Sin Compras], [ABC Total Cartera], 0), "0.0%") & "</span><span>0 Pedidos</span>"
RETURN
"<div style='position:fixed;inset:0;width:100%;height:100%;box-sizing:border-box;font-family:Segoe UI,sans-serif;background:#FFFFFF;border:1px solid #E2E8F0;border-top:4px solid #EF4444;border-radius:8px;padding:7px 11px;display:flex;flex-direction:column;justify-content:space-between;overflow:hidden;'>"
& "<div style='font-size:11px;font-weight:600;color:#475569;display:flex;align-items:center;gap:5px;white-space:nowrap;'><span>⚫</span><span>Sin Compras (Nunca)</span></div>"
& "<div style='font-size:20px;font-weight:800;color:#0F172A;line-height:1.1;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;'>" & _Val & "</div>"
& "<div style='font-size:10px;color:#64748B;display:flex;align-items:center;gap:5px;white-space:nowrap;'>" & _Sub & "</div></div>"
```

#### 80. `HTML KPI P5 5 Antiguedad Prom`
- **Intención y qué logra:** Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual.
- **Cómo aplicarla:** Se asigna al visual `HTML Content` en la fila superior de KPIs.

![KPI Card Antigüedad Prom.](recursos/kpi_p5_5.png)

```dax
HTML KPI P5 5 Antiguedad Prom =
VAR _Val = FORMAT([ABC Antiguedad Prom Dias], "#,##0") & " d"
VAR _Sub = "<span style='background:#FEF3C7;color:#92400E;font-weight:700;padding:1px 5px;border-radius:4px;'>Rec. " & FORMAT([ABC Recencia Prom Dias], "#,##0") & "d</span><span>Ciclo Vida</span>"
RETURN
"<div style='position:fixed;inset:0;width:100%;height:100%;box-sizing:border-box;font-family:Segoe UI,sans-serif;background:#FFFFFF;border:1px solid #E2E8F0;border-top:4px solid #F59E0B;border-radius:8px;padding:7px 11px;display:flex;flex-direction:column;justify-content:space-between;overflow:hidden;'>"
& "<div style='font-size:11px;font-weight:600;color:#475569;display:flex;align-items:center;gap:5px;white-space:nowrap;'><span>⏳</span><span>Antigüedad Prom.</span></div>"
& "<div style='font-size:20px;font-weight:800;color:#0F172A;line-height:1.1;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;'>" & _Val & "</div>"
& "<div style='font-size:10px;color:#64748B;display:flex;align-items:center;gap:5px;white-space:nowrap;'>" & _Sub & "</div></div>"
```


### 📂 `08. KPIs HTML P2` (5 medidas)

#### 81. `HTML KPI P2 1 Clientes Activos`
- **Intención y qué logra:** Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual.
- **Cómo aplicarla:** Se asigna al visual `HTML Content` en la fila superior de KPIs.

![KPI Card Clientes Activos](recursos/kpi_p2_1.png)

```dax
HTML KPI P2 1 Clientes Activos =
VAR _Val = FORMAT([Clientes Activos], "#,##0")
VAR _Sub = "<span>" & FORMAT(1 - [Pct Sin Asignar %], "0.0%") & " Cartera total</span>"
RETURN
"<div style='position:fixed;inset:0;width:100%;height:100%;box-sizing:border-box;font-family:Segoe UI,sans-serif;background:#FFFFFF;border:1px solid #E2E8F0;border-top:4px solid #1E3A8A;border-radius:8px;padding:7px 11px;display:flex;flex-direction:column;justify-content:space-between;overflow:hidden;'>"
& "<div style='font-size:11px;font-weight:600;color:#475569;display:flex;align-items:center;gap:5px;white-space:nowrap;'><span>👥</span><span>Clientes Activos</span></div>"
& "<div style='font-size:20px;font-weight:800;color:#0F172A;line-height:1.1;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;'>" & _Val & "</div>"
& "<div style='font-size:10px;color:#64748B;display:flex;align-items:center;gap:5px;white-space:nowrap;'>" & _Sub & "</div>"
& "</div>"
```

#### 82. `HTML KPI P2 2 Tasa Recurrencia`
- **Intención y qué logra:** Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual.
- **Cómo aplicarla:** Se asigna al visual `HTML Content` en la fila superior de KPIs.

![KPI Card Tasa Recurrencia](recursos/kpi_p2_2.png)

```dax
HTML KPI P2 2 Tasa Recurrencia =
VAR _Val = FORMAT([Tasa Recurrencia %], "0.0%")
VAR _Sub = "<span style='background:#DCFCE7;color:#166534;font-weight:700;padding:1px 5px;border-radius:4px;'>" & FORMAT([Clientes Recurrentes], "#,##0") & " ▲</span><span>Recurrentes</span>"
RETURN
"<div style='position:fixed;inset:0;width:100%;height:100%;box-sizing:border-box;font-family:Segoe UI,sans-serif;background:#FFFFFF;border:1px solid #E2E8F0;border-top:4px solid #10B981;border-radius:8px;padding:7px 11px;display:flex;flex-direction:column;justify-content:space-between;overflow:hidden;'>"
& "<div style='font-size:11px;font-weight:600;color:#475569;display:flex;align-items:center;gap:5px;white-space:nowrap;'><span>🔄</span><span>Tasa Recurrencia</span></div>"
& "<div style='font-size:20px;font-weight:800;color:#0F172A;line-height:1.1;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;'>" & _Val & "</div>"
& "<div style='font-size:10px;color:#64748B;display:flex;align-items:center;gap:5px;white-space:nowrap;'>" & _Sub & "</div>"
& "</div>"
```

#### 83. `HTML KPI P2 3 Ticket Promedio`
- **Intención y qué logra:** Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual.
- **Cómo aplicarla:** Se asigna al visual `HTML Content` en la fila superior de KPIs.

![KPI Card Ticket / Cliente](recursos/kpi_p2_3.png)

```dax
HTML KPI P2 3 Ticket Promedio =
VAR _Val = "RD$ " & FORMAT(DIVIDE([Ticket Promedio Cliente], 1000, 0), "#,##0.0") & "K"
VAR _Sub = "<span style='background:#DCFCE7;color:#166534;font-weight:700;padding:1px 5px;border-radius:4px;'>" & FORMAT([Frecuencia Promedio], "0.0") & "x</span><span>Frecuencia</span>"
RETURN
"<div style='position:fixed;inset:0;width:100%;height:100%;box-sizing:border-box;font-family:Segoe UI,sans-serif;background:#FFFFFF;border:1px solid #E2E8F0;border-top:4px solid #0EA5E9;border-radius:8px;padding:7px 11px;display:flex;flex-direction:column;justify-content:space-between;overflow:hidden;'>"
& "<div style='font-size:11px;font-weight:600;color:#475569;display:flex;align-items:center;gap:5px;white-space:nowrap;'><span>💎</span><span>Ticket Promedio (LTV)</span></div>"
& "<div style='font-size:20px;font-weight:800;color:#0F172A;line-height:1.1;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;'>" & _Val & "</div>"
& "<div style='font-size:10px;color:#64748B;display:flex;align-items:center;gap:5px;white-space:nowrap;'>" & _Sub & "</div>"
& "</div>"
```

#### 84. `HTML KPI P2 4 Impacto Campañas`
- **Intención y qué logra:** Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual.
- **Cómo aplicarla:** Se asigna al visual `HTML Content` en la fila superior de KPIs.

![KPI Card Frecuencia Prom.](recursos/kpi_p2_4.png)

```dax
HTML KPI P2 4 Impacto Campañas =
VAR _Val = "RD$ " & FORMAT(DIVIDE([Ventas con Campaña], 1000000, 0), "#,##0.0") & "M"
VAR _Sub = "<span>" & FORMAT([Participacion Campaña %], "0.0%") & " Venta total</span>"
RETURN
"<div style='position:fixed;inset:0;width:100%;height:100%;box-sizing:border-box;font-family:Segoe UI,sans-serif;background:#FFFFFF;border:1px solid #E2E8F0;border-top:4px solid #8B5CF6;border-radius:8px;padding:7px 11px;display:flex;flex-direction:column;justify-content:space-between;overflow:hidden;'>"
& "<div style='font-size:11px;font-weight:600;color:#475569;display:flex;align-items:center;gap:5px;white-space:nowrap;'><span>🎯</span><span>Impacto Campañas (Desc.)</span></div>"
& "<div style='font-size:20px;font-weight:800;color:#0F172A;line-height:1.1;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;'>" & _Val & "</div>"
& "<div style='font-size:10px;color:#64748B;display:flex;align-items:center;gap:5px;white-space:nowrap;'>" & _Sub & "</div>"
& "</div>"
```

#### 85. `HTML KPI P2 5 Sin Asignar`
- **Intención y qué logra:** Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual.
- **Cómo aplicarla:** Se asigna al visual `HTML Content` en la fila superior de KPIs.

![KPI Card Clientes VIP](recursos/kpi_p2_5.png)

```dax
HTML KPI P2 5 Sin Asignar =
VAR _Val = FORMAT([Clientes Sin Asignar], "#,##0")
VAR _Sub = "<span style='background:#FEE2E2;color:#991B1B;font-weight:700;padding:1px 5px;border-radius:4px;'>" & FORMAT([Pct Sin Asignar %], "0.0%") & " Riesgo</span>"
RETURN
"<div style='position:fixed;inset:0;width:100%;height:100%;box-sizing:border-box;font-family:Segoe UI,sans-serif;background:#FFFFFF;border:1px solid #E2E8F0;border-top:4px solid #EF4444;border-radius:8px;padding:7px 11px;display:flex;flex-direction:column;justify-content:space-between;overflow:hidden;'>"
& "<div style='font-size:11px;font-weight:600;color:#475569;display:flex;align-items:center;gap:5px;white-space:nowrap;'><span>⚠️</span><span>Sin Compras / Pendiente</span></div>"
& "<div style='font-size:20px;font-weight:800;color:#EF4444;line-height:1.1;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;'>" & _Val & "</div>"
& "<div style='font-size:10px;color:#64748B;display:flex;align-items:center;gap:5px;white-space:nowrap;'>" & _Sub & "</div>"
& "</div>"
```


### 📂 `09. Autor y Footer` (1 medidas)

#### 86. `HTML Pagina Autor Oficial`
- **Intención y qué logra:** Tarjeta canónica de autoría con foto oficial, biografía, 13 logos SVG de stack y footer.
- **Cómo aplicarla:** Se renderiza en la Página #6 (`Acerca del Autor`) vía `HTML Content`.
```dax
HTML Pagina Autor Oficial =
"<div style='position:fixed;inset:0;width:100%;height:100%;box-sizing:border-box;font-family:Segoe UI,sans-serif;background:#FFFFFF;border:1.5px solid #CBD5E1;border-top:5px solid #0F172A;border-radius:14px;padding:22px 26px;display:flex;flex-direction:column;justify-content:space-between;overflow:hidden;'>"
& "<div style='display:flex;gap:26px;align-items:center;flex:1;'>"
& "<div style='width:265px;flex-shrink:0;display:flex;flex-direction:column;align-items:center;text-align:center;background:#F8FAFC;border:1.5px solid #E2E8F0;border-radius:14px;padding:18px 16px;'>"
& "<img src='https://avatars.githubusercontent.com/u/38921558?v=4' alt='Ing. Juancito Peña Vizcaíno' style='width:185px;height:185px;object-fit:cover;border-radius:50%;border:4px solid #0F172A;box-shadow:0 8px 20px rgba(15,23,42,0.18);margin-bottom:14px;'/>"
& "<div style='font-size:17px;font-weight:800;color:#0F172A;line-height:1.2;'>Ing. Juancito Peña Vizcaíno</div>"
& "<div style='font-size:11.5px;color:#475569;font-weight:600;margin-top:4px;margin-bottom:12px;'>Arquitecto Digital • Docente • @JuancitoDevV</div>"
& "<div style='display:flex;flex-wrap:wrap;justify-content:center;gap:5px;'>"
& "<span style='background:#0F172A;color:#FFFFFF;font-size:10.5px;font-weight:700;padding:3px 9px;border-radius:6px;'>Data Analyst</span>"
& "<span style='background:#DC2626;color:#FFFFFF;font-size:10.5px;font-weight:700;padding:3px 9px;border-radius:6px;'>Full Stack Dev</span>"
& "<span style='background:#2563EB;color:#FFFFFF;font-size:10.5px;font-weight:700;padding:3px 9px;border-radius:6px;'>AI &amp; API Expert</span>"
& "<span style='background:#F59E0B;color:#0F172A;font-size:10.5px;font-weight:800;padding:3px 9px;border-radius:6px;'>Líder I+D+i</span>"
& "</div></div>"
& "<div style='flex:1;display:flex;flex-direction:column;gap:12px;'>"
& "<div><div style='font-size:12px;font-weight:800;color:#2563EB;text-transform:uppercase;letter-spacing:0.8px;margin-bottom:4px;'>👨‍💻 Perfil Profesional &amp; Trayectoria</div>"
& "<div style='font-size:13px;color:#0F172A;line-height:1.55;font-weight:500;'><b>Ingeniero en Sistemas y Computación</b> con Postgrado en <b>Ingeniería de Software</b> y Maestría en <b>Sistemas Mención Gerencial</b> (<i>Universidad Dominicana O&amp;M</i>). Con más de <b>15 años de trayectoria</b>, transformo problemas de alta complejidad en soluciones escalables. Durante el último año, he centrado mi trabajo en <b>I+D+i (Investigación, Desarrollo e Innovación)</b>, explorando arquitecturas de <b>IA Generativa (RAG / LLMs)</b>, integración de agentes autónomos con bases de datos y orquestación de APIs empresariales.</div></div>"
& "<div style='background:#F8FAFC;border-left:4px solid #2563EB;border-radius:8px;padding:10px 14px;font-size:12.5px;color:#1E293B;line-height:1.5;'>🔬 <b>Mi motor es el aprendizaje a través de los retos:</b> me apasionan los <i>casos de uso reales</i>, las <b>pruebas técnicas rigurosas</b>, la investigación profunda y el diseño de soluciones directas a problemas de ingeniería. 🎓 Como <strong>docente universitario</strong> y creador del canal educativo <b>@JuancitoDevV</b>, comparto este conocimiento práctico mediante ejercicios y proyectos de código abierto para acercar la tecnología a problemas reales. 🚀</div>"
& "<div><div style='font-size:12px;font-weight:800;color:#0F172A;margin-bottom:7px;'>⚡ Ecosistema de Tecnologías &amp; Stack Oficial:</div>"
& "<div style='display:flex;flex-wrap:wrap;gap:6px;'><span style='display:inline-flex;align-items:center;gap:5px;background:#FFFBEB;color:#92400E;border:1px solid #FDE68A;font-size:11px;font-weight:700;padding:4px 9px;border-radius:8px;'><img src='https://upload.wikimedia.org/wikipedia/commons/c/cf/New_Power_BI_Logo.svg' style='width:15px;height:15px;object-fit:contain;'/>Power BI</span><span style='display:inline-flex;align-items:center;gap:5px;background:#FEF2F2;color:#991B1B;border:1px solid #FECACA;font-size:11px;font-weight:700;padding:4px 9px;border-radius:8px;'><img src='https://cdn.jsdelivr.net/gh/devicons/devicon/icons/microsoftsqlserver/microsoftsqlserver-plain.svg' style='width:15px;height:15px;object-fit:contain;'/>SQL Server</span><span style='display:inline-flex;align-items:center;gap:5px;background:#EFF6FF;color:#1E40AF;border:1px solid #BFDBFE;font-size:11px;font-weight:700;padding:4px 9px;border-radius:8px;'><img src='https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg' style='width:15px;height:15px;object-fit:contain;'/>Python</span><span style='display:inline-flex;align-items:center;gap:5px;background:#F5F3FF;color:#5B21B6;border:1px solid #DDD6FE;font-size:11px;font-weight:700;padding:4px 9px;border-radius:8px;'><img src='https://cdn.jsdelivr.net/gh/devicons/devicon/icons/csharp/csharp-original.svg' style='width:15px;height:15px;object-fit:contain;'/>C#</span><span style='display:inline-flex;align-items:center;gap:5px;background:#F5F3FF;color:#5B21B6;border:1px solid #DDD6FE;font-size:11px;font-weight:700;padding:4px 9px;border-radius:8px;'><img src='https://cdn.jsdelivr.net/gh/devicons/devicon/icons/dot-net/dot-net-original.svg' style='width:15px;height:15px;object-fit:contain;'/>.NET / MAUI</span><span style='display:inline-flex;align-items:center;gap:5px;background:#ECFEFF;color:#155E75;border:1px solid #A5F3FC;font-size:11px;font-weight:700;padding:4px 9px;border-radius:8px;'><img src='https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg' style='width:15px;height:15px;object-fit:contain;'/>React</span><span style='display:inline-flex;align-items:center;gap:5px;background:#F1F5F9;color:#0F172A;border:1px solid #CBD5E1;font-size:11px;font-weight:700;padding:4px 9px;border-radius:8px;'><img src='https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nextjs/nextjs-original.svg' style='width:15px;height:15px;object-fit:contain;'/>Next.js</span><span style='display:inline-flex;align-items:center;gap:5px;background:#FEFCE8;color:#854D0E;border:1px solid #FEF08A;font-size:11px;font-weight:700;padding:4px 9px;border-radius:8px;'><img src='https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg' style='width:15px;height:15px;object-fit:contain;'/>JavaScript</span><span style='display:inline-flex;align-items:center;gap:5px;background:#FFF7ED;color:#9A3412;border:1px solid #FED7AA;font-size:11px;font-weight:700;padding:4px 9px;border-radius:8px;'><img src='https://cdn.jsdelivr.net/gh/devicons/devicon/icons/html5/html5-original.svg' style='width:15px;height:15px;object-fit:contain;'/>HTML5</span><span style='display:inline-flex;align-items:center;gap:5px;background:#EFF6FF;color:#1E40AF;border:1px solid #BFDBFE;font-size:11px;font-weight:700;padding:4px 9px;border-radius:8px;'><img src='https://cdn.jsdelivr.net/gh/devicons/devicon/icons/css3/css3-original.svg' style='width:15px;height:15px;object-fit:contain;'/>CSS3</span><span style='display:inline-flex;align-items:center;gap:5px;background:#EFF6FF;color:#1D4ED8;border:1px solid #BFDBFE;font-size:11px;font-weight:700;padding:4px 9px;border-radius:8px;'><img src='https://cdn.jsdelivr.net/gh/devicons/devicon/icons/azure/azure-original.svg' style='width:15px;height:15px;object-fit:contain;'/>Azure</span><span style='display:inline-flex;align-items:center;gap:5px;background:#ECFEFF;color:#0369A1;border:1px solid #A5F3FC;font-size:11px;font-weight:700;padding:4px 9px;border-radius:8px;'><img src='https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg' style='width:15px;height:15px;object-fit:contain;'/>Docker</span><span style='display:inline-flex;align-items:center;gap:5px;background:#F1F5F9;color:#0F172A;border:1px solid #CBD5E1;font-size:11px;font-weight:700;padding:4px 9px;border-radius:8px;'><img src='https://cdn.jsdelivr.net/gh/devicons/devicon/icons/github/github-original.svg' style='width:15px;height:15px;object-fit:contain;'/>GitHub</span></div></div></div></div>"
& "<div style='border-top:1.5px solid #E2E8F0;padding-top:9px;margin-top:10px;display:flex;justify-content:space-between;align-items:center;font-size:11.5px;color:#475569;font-weight:600;'>"
& "<span>🏛️ <b>Reporte Impacto 360</b> — Diseñado y desarrollado por <b>Ing. Juancito Peña Vizcaíno</b></span>"
& "<span>© 2026 • Todos los derechos reservados • @JuancitoDevV</span></div></div>"
```


### 📂 `09. KPIs HTML P3` (5 medidas)

#### 87. `HTML KPI P3 1 Entrega Exitosa`
- **Intención y qué logra:** Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual.
- **Cómo aplicarla:** Se asigna al visual `HTML Content` en la fila superior de KPIs.

![KPI Card Tasa Entrega Exitosa](recursos/kpi_p3_1.png)

```dax
HTML KPI P3 1 Entrega Exitosa =
VAR _Val = FORMAT([Tasa Entrega Exitosa %], "0.0%")
VAR _Sub = "<span>" & FORMAT([Pedidos Entregados], "#,##0") & " Pedidos Entregados</span>"
RETURN
"<div style='position:fixed;inset:0;width:100%;height:100%;box-sizing:border-box;font-family:Segoe UI,sans-serif;background:#FFFFFF;border:1px solid #E2E8F0;border-top:4px solid #10B981;border-radius:8px;padding:7px 11px;display:flex;flex-direction:column;justify-content:space-between;overflow:hidden;'>"
& "<div style='font-size:11px;font-weight:600;color:#475569;display:flex;align-items:center;gap:5px;white-space:nowrap;'><span>✅</span><span>Tasa Entrega Exitosa</span></div>"
& "<div style='font-size:20px;font-weight:800;color:#0F172A;line-height:1.1;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;'>" & _Val & "</div>"
& "<div style='font-size:10px;color:#64748B;display:flex;align-items:center;gap:5px;white-space:nowrap;'>" & _Sub & "</div>"
& "</div>"
```

#### 88. `HTML KPI P3 2 Pedidos Cancelados`
- **Intención y qué logra:** Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual.
- **Cómo aplicarla:** Se asigna al visual `HTML Content` en la fila superior de KPIs.

![KPI Card Pedidos Cancelados](recursos/kpi_p3_2.png)

```dax
HTML KPI P3 2 Pedidos Cancelados =
VAR _Val = FORMAT([Pedidos Cancelados], "#,##0")
VAR _Sub = "<span style='background:#EF4444;color:#FFFFFF;font-weight:700;padding:1px 6px;border-radius:4px;'>-RD$ " & FORMAT(DIVIDE([Impacto Cancelados], 1000000, 0), "#,##0.0") & "M Impacto</span>"
RETURN
"<div style='position:fixed;inset:0;width:100%;height:100%;box-sizing:border-box;font-family:Segoe UI,sans-serif;background:#FFFFFF;border:1px solid #E2E8F0;border-top:4px solid #EF4444;border-radius:8px;padding:7px 11px;display:flex;flex-direction:column;justify-content:space-between;overflow:hidden;'>"
& "<div style='font-size:11px;font-weight:600;color:#475569;display:flex;align-items:center;gap:5px;white-space:nowrap;'><span>❌</span><span>Pedidos Cancelados</span></div>"
& "<div style='font-size:20px;font-weight:800;color:#EF4444;line-height:1.1;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;'>" & _Val & "</div>"
& "<div style='font-size:10px;color:#64748B;display:flex;align-items:center;gap:5px;white-space:nowrap;'>" & _Sub & "</div>"
& "</div>"
```

#### 89. `HTML KPI P3 3 Pedidos Devueltos`
- **Intención y qué logra:** Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual.
- **Cómo aplicarla:** Se asigna al visual `HTML Content` en la fila superior de KPIs.

![KPI Card Pedidos Devueltos](recursos/kpi_p3_3.png)

```dax
HTML KPI P3 3 Pedidos Devueltos =
VAR _Val = FORMAT([Pedidos Devueltos], "#,##0")
VAR _Sub = "<span style='background:#F59E0B;color:#FFFFFF;font-weight:700;padding:1px 6px;border-radius:4px;'>-RD$ " & FORMAT(DIVIDE([Impacto Devueltos], 1000000, 0), "#,##0.0") & "M Impacto</span>"
RETURN
"<div style='position:fixed;inset:0;width:100%;height:100%;box-sizing:border-box;font-family:Segoe UI,sans-serif;background:#FFFFFF;border:1px solid #E2E8F0;border-top:4px solid #F59E0B;border-radius:8px;padding:7px 11px;display:flex;flex-direction:column;justify-content:space-between;overflow:hidden;'>"
& "<div style='font-size:11px;font-weight:600;color:#475569;display:flex;align-items:center;gap:5px;white-space:nowrap;'><span>↩️</span><span>Pedidos Devueltos</span></div>"
& "<div style='font-size:20px;font-weight:800;color:#D97706;line-height:1.1;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;'>" & _Val & "</div>"
& "<div style='font-size:10px;color:#64748B;display:flex;align-items:center;gap:5px;white-space:nowrap;'>" & _Sub & "</div>"
& "</div>"
```

#### 90. `HTML KPI P3 4 Producto Averiado`
- **Intención y qué logra:** Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual.
- **Cómo aplicarla:** Se asigna al visual `HTML Content` en la fila superior de KPIs.

![KPI Card Prod. Averiados](recursos/kpi_p3_4.png)

```dax
HTML KPI P3 4 Producto Averiado =
VAR _Val = FORMAT([Pedidos Averiados], "#,##0")
VAR _Sub = "<span style='background:#F97316;color:#FFFFFF;font-weight:700;padding:1px 6px;border-radius:4px;'>-RD$ " & FORMAT(DIVIDE([Impacto Averiados], 1000000, 0), "#,##0.0") & "M Impacto</span>"
RETURN
"<div style='position:fixed;inset:0;width:100%;height:100%;box-sizing:border-box;font-family:Segoe UI,sans-serif;background:#FFFFFF;border:1px solid #E2E8F0;border-top:4px solid #F97316;border-radius:8px;padding:7px 11px;display:flex;flex-direction:column;justify-content:space-between;overflow:hidden;'>"
& "<div style='font-size:11px;font-weight:600;color:#475569;display:flex;align-items:center;gap:5px;white-space:nowrap;'><span>⚠️</span><span>Producto Averiado</span></div>"
& "<div style='font-size:20px;font-weight:800;color:#EA580C;line-height:1.1;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;'>" & _Val & "</div>"
& "<div style='font-size:10px;color:#64748B;display:flex;align-items:center;gap:5px;white-space:nowrap;'>" & _Sub & "</div>"
& "</div>"
```

#### 91. `HTML KPI P3 5 Ventas Credito`
- **Intención y qué logra:** Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual.
- **Cómo aplicarla:** Se asigna al visual `HTML Content` en la fila superior de KPIs.

![KPI Card Impacto Cancelados](recursos/kpi_p3_5.png)

```dax
HTML KPI P3 5 Ventas Credito =
VAR _Val = FORMAT([Participacion Crédito %], "0.0%")
VAR _Sub = "<span>RD$ " & FORMAT(DIVIDE([Ventas a Crédito], 1000000, 0), "#,##0.0") & "M Cartera</span>"
RETURN
"<div style='position:fixed;inset:0;width:100%;height:100%;box-sizing:border-box;font-family:Segoe UI,sans-serif;background:#FFFFFF;border:1px solid #E2E8F0;border-top:4px solid #1E3A8A;border-radius:8px;padding:7px 11px;display:flex;flex-direction:column;justify-content:space-between;overflow:hidden;'>"
& "<div style='font-size:11px;font-weight:600;color:#475569;display:flex;align-items:center;gap:5px;white-space:nowrap;'><span>💳</span><span>Ventas a Crédito</span></div>"
& "<div style='font-size:20px;font-weight:800;color:#0F172A;line-height:1.1;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;'>" & _Val & "</div>"
& "<div style='font-size:10px;color:#64748B;display:flex;align-items:center;gap:5px;white-space:nowrap;'>" & _Sub & "</div>"
& "</div>"
```


### 📂 `10. KPIs HTML P4` (5 medidas)

#### 92. `HTML KPI P4 1 Unidades Vendidas`
- **Intención y qué logra:** Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual.
- **Cómo aplicarla:** Se asigna al visual `HTML Content` en la fila superior de KPIs.

![KPI Card Productos Activos](recursos/kpi_p4_1.png)

```dax
HTML KPI P4 1 Unidades Vendidas =
VAR _Val = FORMAT([Unidades Vendidas], "#,##0")
VAR _Sub = VAR _V = [Var Unidades YoY %] VAR _Pos = _V >= 0 VAR _Bg = IF(_Pos, "#DCFCE7", "#FEE2E2") VAR _Col = IF(_Pos, "#166534", "#991B1B") VAR _Fl = IF(_Pos, "▲", "▼") RETURN "<span style='background:" & _Bg & ";color:" & _Col & ";font-weight:700;padding:1px 5px;border-radius:4px;'>" & FORMAT(_V, "+0.0%;-0.0%;0.0%") & " " & _Fl & " vs AA</span>"
RETURN
"<div style='position:fixed;inset:0;width:100%;height:100%;box-sizing:border-box;font-family:Segoe UI,sans-serif;background:#FFFFFF;border:1px solid #E2E8F0;border-top:4px solid #1E3A8A;border-radius:8px;padding:7px 11px;display:flex;flex-direction:column;justify-content:space-between;overflow:hidden;'>"
& "<div style='font-size:11px;font-weight:600;color:#475569;display:flex;align-items:center;gap:5px;white-space:nowrap;'><span>📦</span><span>Unidades Vendidas</span></div>"
& "<div style='font-size:20px;font-weight:800;color:#0F172A;line-height:1.1;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;'>" & _Val & "</div>"
& "<div style='font-size:10px;color:#64748B;display:flex;align-items:center;gap:5px;white-space:nowrap;'>" & _Sub & "</div>"
& "</div>"
```

#### 93. `HTML KPI P4 2 Costo Total`
- **Intención y qué logra:** Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual.
- **Cómo aplicarla:** Se asigna al visual `HTML Content` en la fila superior de KPIs.

![KPI Card Stock Actual Total](recursos/kpi_p4_2.png)

```dax
HTML KPI P4 2 Costo Total =
VAR _Val = "RD$ " & FORMAT(DIVIDE([Costo Total], 1000000, 0), "#,##0.0") & "M"
VAR _Sub = "<span>" & FORMAT(DIVIDE([Costo Total], [Ingresos Netos], 0), "0.0%") & " Venta Total</span>"
RETURN
"<div style='position:fixed;inset:0;width:100%;height:100%;box-sizing:border-box;font-family:Segoe UI,sans-serif;background:#FFFFFF;border:1px solid #E2E8F0;border-top:4px solid #0EA5E9;border-radius:8px;padding:7px 11px;display:flex;flex-direction:column;justify-content:space-between;overflow:hidden;'>"
& "<div style='font-size:11px;font-weight:600;color:#475569;display:flex;align-items:center;gap:5px;white-space:nowrap;'><span>💸</span><span>Costo Total Mercancía</span></div>"
& "<div style='font-size:20px;font-weight:800;color:#0F172A;line-height:1.1;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;'>" & _Val & "</div>"
& "<div style='font-size:10px;color:#64748B;display:flex;align-items:center;gap:5px;white-space:nowrap;'>" & _Sub & "</div>"
& "</div>"
```

#### 94. `HTML KPI P4 3 Producto Estrella`
- **Intención y qué logra:** Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual.
- **Cómo aplicarla:** Se asigna al visual `HTML Content` en la fila superior de KPIs.

![KPI Card Stock Crítico (<20)](recursos/kpi_p4_3.png)

```dax
HTML KPI P4 3 Producto Estrella =
VAR _Val = [Producto Estrella Nombre]
VAR _Sub = "<span>RD$ " & FORMAT(DIVIDE([Producto Estrella Ventas], 1000000, 0), "#,##0.0") & "M Ventas</span>"
RETURN
"<div style='position:fixed;inset:0;width:100%;height:100%;box-sizing:border-box;font-family:Segoe UI,sans-serif;background:#FFFFFF;border:1px solid #E2E8F0;border-top:4px solid #F59E0B;border-radius:8px;padding:7px 11px;display:flex;flex-direction:column;justify-content:space-between;overflow:hidden;'>"
& "<div style='font-size:11px;font-weight:600;color:#475569;display:flex;align-items:center;gap:5px;white-space:nowrap;'><span>🏆</span><span>Producto Estrella</span></div>"
& "<div style='font-size:14px;font-weight:800;color:#0F172A;line-height:1.1;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;'>" & _Val & "</div>"
& "<div style='font-size:10px;color:#64748B;display:flex;align-items:center;gap:5px;white-space:nowrap;'>" & _Sub & "</div>"
& "</div>"
```

#### 95. `HTML KPI P4 4 Stock Actual Total`
- **Intención y qué logra:** Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual.
- **Cómo aplicarla:** Se asigna al visual `HTML Content` en la fila superior de KPIs.

![KPI Card Stock Alerta (20-45)](recursos/kpi_p4_4.png)

```dax
HTML KPI P4 4 Stock Actual Total =
VAR _Val = FORMAT([Stock Actual Total], "#,##0") & " Unds"
VAR _Sub = "<span>" & FORMAT([SKUs Activos], "#,##0") & " SKUs Activos</span>"
RETURN
"<div style='position:fixed;inset:0;width:100%;height:100%;box-sizing:border-box;font-family:Segoe UI,sans-serif;background:#FFFFFF;border:1px solid #E2E8F0;border-top:4px solid #10B981;border-radius:8px;padding:7px 11px;display:flex;flex-direction:column;justify-content:space-between;overflow:hidden;'>"
& "<div style='font-size:11px;font-weight:600;color:#475569;display:flex;align-items:center;gap:5px;white-space:nowrap;'><span>🏭</span><span>Stock Actual Total</span></div>"
& "<div style='font-size:20px;font-weight:800;color:#0F172A;line-height:1.1;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;'>" & _Val & "</div>"
& "<div style='font-size:10px;color:#64748B;display:flex;align-items:center;gap:5px;white-space:nowrap;'>" & _Sub & "</div>"
& "</div>"
```

#### 96. `HTML KPI P4 5 Stock Critico`
- **Intención y qué logra:** Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual.
- **Cómo aplicarla:** Se asigna al visual `HTML Content` en la fila superior de KPIs.

![KPI Card Margen Catálogo](recursos/kpi_p4_5.png)

```dax
HTML KPI P4 5 Stock Critico =
VAR _Val = FORMAT([Productos Stock Critico], "#,##0") & " Productos"
VAR _Sub = "<span style='background:#FEE2E2;color:#991B1B;font-weight:700;padding:1px 5px;border-radius:4px;'>< 20 Unds Crítico</span>"
RETURN
"<div style='position:fixed;inset:0;width:100%;height:100%;box-sizing:border-box;font-family:Segoe UI,sans-serif;background:#FFFFFF;border:1px solid #E2E8F0;border-top:4px solid #EF4444;border-radius:8px;padding:7px 11px;display:flex;flex-direction:column;justify-content:space-between;overflow:hidden;'>"
& "<div style='font-size:11px;font-weight:600;color:#475569;display:flex;align-items:center;gap:5px;white-space:nowrap;'><span>🚨</span><span>Alertas Stock Crítico</span></div>"
& "<div style='font-size:18px;font-weight:800;color:#EF4444;line-height:1.1;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;'>" & _Val & "</div>"
& "<div style='font-size:10px;color:#64748B;display:flex;align-items:center;gap:5px;white-space:nowrap;'>" & _Sub & "</div>"
& "</div>"
```

---

## 🎨 5. Guía de Visuales, Menú Interactivo, Slicers y Vista Móvil

1. **Menú Lateral Interactivo (`nav_sidebar`):** Implementado con el visual nativo `pageNavigator` en las 6 páginas con bordes semi redondeados (`roundEdge: 12L`), iconos alusivos por página y estados dinámicos (`default`, `hover` con borde `#38BDF8`, `press` y `selected` `#2563EB`).
2. **Segmentadores Sincronizados (`syncGroup`):** Los 20+ slicers cuentan con tamaño uniforme (`10pt`, `height: 67.5`), selección múltiple, casilla **"Seleccionar todo"**, búsqueda integrada (`selfFilterEnabled`) en listas largas y sincronización automática (`Sync_Anio`, `Sync_TipoCliente`, `Sync_Zona`, `Sync_Ciudad`).
3. **KPI Cards en `HTML Content` + DAX:** 25 tarjetas HTML de alta densidad con borde superior de acento, tipografía `20px` y badges comparativos.
4. **Vista Móvil (`mobile.json`):** Configurada para las **6 páginas principales** en lienzo oficial de `324px` (grilla `2+2+1` para slicers y KPIs, y gráficos apilados a ancho completo `308px`).

---

## 🖥️ 6. Recorrido Completo por las 6 Páginas del Dashboard

### 1️⃣ Resumen Ejecutivo (`📊 Resumen Ejecutivo`)
Consolida la salud financiera global: evolución mensual de Ingresos vs Utilidad, rentabilidad por categoría, participación por tipo de cliente (Donut con valor central nativo) y matriz de desempeño por Zona/Supervisor.
![Página 1 Resumen Ejecutivo](recursos/p1_resumen_ejecutivo.png)

### 2️⃣ Analítica de Clientes (`👥 Analítica de Clientes`)
Profundiza en el comportamiento de la cartera: **Matriz RFM** con 5 segmentos claramente diferenciados en sus 4 cuadrantes, efectividad de campañas por nivel de descuento, Top 10 Clientes por Utilidad y tabla detallada con semáforo de fidelidad (`VIP`, `Frecuente`, `Ocasional`, `Riesgo`).
![Página 2 Analítica de Clientes](recursos/p2_analitica_clientes.png)

### 3️⃣ Logística y Entregas (`🚚 Logística y Entregas`)
Audita el nivel de servicio (SLA): distribución 100% apilada de entregas por ciudad, facturación por condición y método de pago, tendencia mensual de incidencias y cumplimiento por vendedor.
![Página 3 Logística y Entregas](recursos/p3_logistica_entregas.png)

### 4️⃣ Productos y Rentabilidad (`💎 Productos y Rentabilidad`)
Optimiza el catálogo e inventario: Top 10 Productos por Utilidad y Margen, elasticidad precio-descuento, Treemap de stock por categoría y matriz de control de inventario con semáforo (`<20` Crítico, `20–45` Alerta, `>45` Óptimo).
![Página 4 Productos y Rentabilidad](recursos/p4_productos_rentabilidad.png)

### 5️⃣ Clientes ABC & Pareto (`🎯 Clientes ABC & Pareto`)
Conectada a `dbo.vw_Clientes360_ABC`, revela el **Principio de Pareto 80/20** (`665` clientes Clase A generan `RD$ 1,032.4M`), el estatus de retención y actividad, la relación antigüedad vs ingresos y el listado accionable de los **100 clientes sin compras**.
![Página 5 Clientes ABC y Pareto](recursos/p5_clientes_abc_pareto.png)

### 6️⃣ Acerca del Autor (`👨‍💻 Acerca del Autor`)
Presentación institucional del **Ing. Juancito Peña Vizcaíno** con foto oficial, badges de rol, biografía completa, **13 logos oficiales en SVG** del ecosistema tecnológico y zona inferior reservada para enlaces de redes sociales.
![Página 6 Acerca del Autor](recursos/p6_acerca_del_autor.png)

---

## 💡 7. Los 11 Report Page Tooltips de Storytelling (HTML + SVG)

Cada gráfico y tabla del dashboard dispara un **Tooltip Ejecutivo personalizado** (`460×340` en páginas 1–4 y **`520×380`** en Página #5) que combina 3–4 KPIs grandes, gráficos SVG multi-elemento (Donuts, Gauges, Mini-Matriz RFM, Barras apiladas, Columnas y Termómetros de Stock), semáforos condicionales y una **recomendación accionable de negocio**.

| # | Tooltip | Gráfico SVG Integrado | Visuales Vinculados |
|---:|---|---|---|
| 1 | `tt_01_evolucion_mensual` | Barras comparativas Ingresos vs Costos vs Utilidad | `p1_evolucion_mensual` |
| 2 | `tt_02_categoria_rentabilidad` | Donut Participación % + Barras Margen vs Meta 30% | `p1_ingresos_categoria`, `p4_stock_categoria` |
| 3 | `tt_03_segmento_cliente` | Mini Matriz de 4 Cuadrantes RFM con posición dinámica | `p1_participacion_tipo_cliente`, `p2_matriz_rfm` |
| 4 | `tt_04_zona_supervisor` | Velocímetro (Gauge semicircular) de SLA % | `p1_matriz_zona_supervisor`, `p3_auditoria_vendedores` |
| 5 | `tt_05_campanas_descuento` | Barras comparativas Margen Neto % vs Descuento % | `p2_efectividad_campanas`, `p4_elasticidad_descuento` |
| 6 | `tt_06_cliente_vip_cartera` | Donut de Margen % + Scorecard vs Meta VIP | `p2_top10_clientes`, `p2_detalle_cartera` |
| 7 | `tt_07_logistica_ciudad` | Barra apilada 100% de 4 estatus logísticos | `p3_entregas_ciudad` |
| 8 | `tt_08_cobranza_pago` | Donut de Peso en Facturación % + Ticket Promedio | `p3_condicion_metodo_pago` |
| 9 | `tt_09_incidencias_tendencia` | Gráfico de 3 columnas (Cancelados, Devueltos, Averiados) | `p3_evolucion_incidencias` |
| 10 | `tt_10_producto_inventario` | Termómetro de Stock de 3 zonas con marcador actual | `p4_top10_productos`, `p4_control_inventario` |
| 11 | `tt_11_clientes_abc` | **Resumen Ejecutivo Grande (`520×380`)**: Donut + Balance Pareto | `p5_pareto_abc`, `p5_estatus_retencion`, `p5_antiguedad_recencia`, `p5_detalle_abc` |

### 🖼️ Demos de Tooltips en Acción (Capturas Reales de Power BI Desktop)
![Demo Tooltip 1 - Categoría y Rentabilidad](recursos/tooltip_storytelling_demo_1.png)
![Demo Tooltip 2 - Logística y Entregas](recursos/tooltip_storytelling_demo_2.png)
![Demo Tooltip 3 - Resumen Ejecutivo Pareto ABC](recursos/tooltip_storytelling_demo_3.png)

---

## 🚀 8. Cómo Ejecutar el Proyecto Paso a Paso

1. **Crear la Base de Datos en SQL Server:**
   Ejecuta [`sql/VentasAnalitica360_Completo_360.sql`](sql/VentasAnalitica360_Completo_360.sql) en SQL Server Management Studio (SSMS) o `sqlcmd` sobre `(localdb)\MSSQLLocalDB`.
2. **Abrir el Proyecto Power BI:**
   Abre [`Reporte_Impacto_360.pbip`](Reporte_Impacto_360.pbip) en **Power BI Desktop** (con soporte PBIP/PBIR habilitado).
3. **Actualizar Datos:**
   Haz clic en **Inicio → Actualizar (Refresh)** para cargar las vistas `dbo.vw_ReporteImpacto360` y `dbo.vw_Clientes360_ABC`.
4. **Explorar Desktop y Móvil:**
   Navega por las 6 páginas desde el menú lateral (`Ctrl + Clic` en Desktop), pasa el cursor sobre los gráficos para activar los 11 tooltips y abre **Ver → Diseño para móviles** para ver el layout `324px`.

---

## 🏛️ 9. Conclusión y Autoría Oficial

**Reporte Impacto 360** demuestra cómo integrar **ingeniería de datos en SQL Server**, **modelado semántico profesional en TMDL/PBIR**, **DAX avanzado** y **storytelling visual con HTML/SVG** en una solución 100% reproducible y orientada a resultados reales de negocio.

---

### 👨‍💻 Desarrollado por: Ing. Juancito Peña Vizcaíno

<p align="left">
  <img src="https://avatars.githubusercontent.com/u/38921558?v=4" width="96" style="border-radius: 50%;" alt="Ing. Juancito Peña Vizcaíno" />
</p>

**Data Analyst** | **Full Stack Dev** | **AI & API Expert** | **Líder I+D+i**

> **Ingeniero en Sistemas y Computación** con Postgrado en **Ingeniería de Software** y Maestría en **Sistemas Mención Gerencial** (*Universidad Dominicana O&M*). Con más de **15 años de trayectoria**, transformo problemas de alta complejidad en soluciones escalables. Enfocado en **I+D+i**, arquitecturas de **IA Generativa (RAG / LLMs)**, agentes autónomos, bases de datos empresariales y Business Intelligence. Docente universitario y creador del canal educativo **@JuancitoDevV**.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/juancitope%C3%B1a/)
[![YouTube](https://img.shields.io/badge/YouTube-@JuancitoDevV-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@JuancitoDevV)
[![GitHub](https://img.shields.io/badge/GitHub-JUANCITOPENA-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/JUANCITOPENA)
[![X](https://img.shields.io/badge/X-@JuancitoPenaV-000000?style=for-the-badge&logo=x&logoColor=white)](https://twitter.com/JuancitoPenaV)
[![Instagram](https://img.shields.io/badge/Instagram-juancito.pena.v-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/juancito.pena.v/)
[![Facebook](https://img.shields.io/badge/Facebook-juancito.p.v-1877F2?style=for-the-badge&logo=facebook&logoColor=white)](https://www.facebook.com/juancito.p.v)
[![Email](https://img.shields.io/badge/Email-juancito.pena%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:juancito.pena@gmail.com)

---
*© 2026 Ing. Juancito Peña Vizcaíno • Todos los derechos reservados.*
