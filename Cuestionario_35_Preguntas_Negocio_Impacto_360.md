# 📋 Cuestionario Ejecutivo de 35 Preguntas de Negocio — Reporte Impacto 360

**Proyecto:** `Reporte_Impacto_360` (Power BI PBIP/PBIR/TMDL + SQL Server `VentasAnalitica360`)  
**Autor:** Ing. Juancito Peña Vizcaíno (`@JuancitoDevV`)  
**Nota:** Las **10 primeras preguntas** están diseñadas para ser explicadas en detalle dentro del video oficial de presentación (8–10 minutos).

---

## 🏆 Bloque 1: Preguntas 1 a 10 (Destacadas en el Video de Presentación)

### 1. ¿Cuál es el volumen total de Ingresos Netos y Utilidad Neta del periodo 2024–2026?
- **Resultado real:** **RD$ 1,293.4M** en Ingresos Netos y **RD$ 300.8M** en Utilidad Neta sobre **5,200 pedidos**.
- **Explicación:** Se calcula con `[Ingresos Netos]` (`SUM(VentaNeta)`) y `[Utilidad Neta]` (`SUM(UtilidadNeta)`), reflejando un crecimiento interanual de **+40.1% vs Año Anterior**.

### 2. ¿Cuál es el Margen Neto porcentual consolidado y cómo se evalúa frente a la meta?
- **Resultado real:** **23.3%** consolidado (meta ejecutiva `>= 30%` en verde, `22%–29.9%` en ámbar).
- **Explicación:** El semáforo del Tooltip `TT 01` lo clasifica como **🟡 Margen Moderado**, señalando oportunidad de optimizar descuentos y mix de productos de alto margen.

### 3. ¿Qué porcentaje de la cartera genera el 80% de los ingresos totales (Principio de Pareto ABC)?
- **Resultado real:** **665 clientes Clase A** (**33.3%** de los 2,000 clientes) generan **RD$ 1,032.4M** (**80.0%** de los ingresos totales).
- **Explicación:** Calculado en `dbo.vw_Clientes360_ABC` mediante suma acumulada (`SUM OVER ORDER BY IngresosNetos DESC`), permitiendo concentrar esfuerzos de retención VIP en el núcleo vital.

### 4. ¿Cuántos clientes registrados nunca han realizado una compra y qué valor tiene detectarlos?
- **Resultado real:** **100 clientes (`5.0%` de la cartera)** tienen **0 pedidos** (`SegmentoABC = D - Sin Compras (0%)`).
- **Explicación:** Detectados gracias al `LEFT JOIN` entre `Dim_Clientes` y `Fact_Ventas` en `dbo.vw_Clientes360_ABC`. Representan una oportunidad inmediata de campaña de activación de primer pedido.

### 5. ¿Cuál es el segmento de clientes (`TipoCliente`) más valioso y rentable en la Matriz RFM?
- **Resultado real:** **Enterprise** (`238` clientes, **5.73** pedidos/cliente, Ticket Promedio **RD$ 2,101,438**, Ingresos **RD$ 500.1M**), ubicado en el cuadrante superior derecho (**🟢 Campeones / VIP**).
- **Explicación:** Le sigue **Corporativo** (`475` clientes, `3.32` pedidos/cliente, `RD$ 437.2M`). Ambos concentran el 72% de la facturación.

### 6. ¿Por qué el segmento Gobierno aparece en el cuadrante "Alto Valor / Baja Frecuencia"?
- **Resultado real:** **237 clientes**, promedio de solo **1.21 pedidos/cliente**, pero un ticket promedio de **RD$ 737,861** (`RD$ 174.9M` totales).
- **Explicación:** Responde a compras tipo licitación (pocas transacciones al año, pero pedidos de `12` a `20` unidades). La estrategia recomendada es establecer contratos marco recurrentes.

### 7. ¿Cómo se comporta el segmento Retail frente a PyME en la Matriz RFM?
- **Resultado real:** **Retail** tiene alta frecuencia (**2.68** pedidos/cliente) pero ticket bajo (**RD$ 111,158**); **PyME** tiene baja frecuencia (**1.42**) y ticket medio (**RD$ 265,179**).
- **Explicación:** En Retail conviene aplicar *cross-selling* y *bundles* para elevar el ticket; en PyME conviene activar programas de recompra.

### 8. ¿Cuál es la Tasa de Entrega Exitosa (SLA) y cuántas incidencias logísticas existen?
- **Resultado real:** **90.0%** de entrega exitosa (**4,680** pedidos entregados) y **520 incidencias** (**260** cancelados, **156** devueltos y **104** productos averiados).
- **Explicación:** Los pedidos cancelados representan un impacto económico directo de **RD$ 64.5M** no concretados, auditados en la Página #3 (`Logística y Entregas`).

### 9. ¿Cuál es el estado actual de retención y ciclo de vida de los 2,000 clientes?
- **Resultado real:** **626** Activos Recientes (`<=180d`), **525** Esporádicos (`1 compra`), **362** En Riesgo (`181–365d`), **387** Dormidos (`>1 año`) y **100** Sin Compras.
- **Explicación:** La antigüedad promedio de la cartera activa es de **612 días**, evidenciando un bloque importante (`749` clientes entre Riesgo y Dormidos) recuperable mediante CRM.

### 10. ¿Qué nivel de riesgo de quiebre de inventario presenta el catálogo de productos?
- **Resultado real:** De `50` productos (`45` con ventas, `5` sin rotación), **8 productos** están en **🔴 Stock Crítico (`<20` uds)**, **14** en **🟡 Alerta (`20–45` uds)** y **28** en **🟢 Óptimo (`>45` uds)**, sumando `4,112` unidades totales.
- **Explicación:** El Tooltip `TT 10` incorpora un termómetro visual de 3 zonas para priorizar órdenes de compra urgentes en los 8 SKUs críticos.

---

## 📊 Bloque 2: Preguntas 11 a 20 (Finanzas, Pricing y Comercial)

11. **¿Cuál es el Ticket Promedio por Pedido?** → **RD$ 248,730** (`[Ingresos Netos] / [Pedidos Totales]`), clave para medir el valor de cada transacción.
12. **¿Cuál es el Descuento Promedio otorgado?** → **6.0%** consolidado (`[Descuento Promedio %]`), distribuido entre `0%`, `5%`, `10%` y `15%`.
13. **¿Cómo impactan los descuentos del 15% en el Margen Neto?** → Reducen el margen neto por debajo del objetivo del 30%, visible en el gráfico de elasticidad (`p4_elasticidad_descuento`).
14. **¿Qué categoría de productos lidera la facturación?** → **Computadoras** lidera con la mayor participación de ingresos y utilidad neta en `p1_ingresos_categoria`.
15. **¿Qué proporción de la venta proviene de clientes recurrentes (2+ pedidos)?** → **72.4%** de tasa de recurrencia sobre la base activa (`1,375` clientes recurrentes).
16. **¿Cuántas ventas huérfanas (`ClienteID IS NULL`) existen para auditoría?** → **25 ventas** huérfanas preservadas intencionalmente para auditoría de calidad de datos (`FULL ANTI JOIN`).
17. **¿Cómo se clasifica el semáforo de fidelidad de cada cliente?** → `🟢 VIP` (`>=3` pedidos y `>= RD$ 850K`), `🟢 Frecuente` (`>=3` pedidos), `🟡 Ocasional` (`2` pedidos) y `🔴 Riesgo` (`<=1` pedido o pendiente).
18. **¿Qué condición de pago concentra mayor riesgo de liquidez?** → **Crédito 60 días** (principalmente en Enterprise y Gobierno), marcado en rojo en el Tooltip `TT 08`.
19. **¿Qué condición de pago aporta liquidez inmediata?** → **Contado** (100% en Retail y parcial en PyME/Corporativo), destacado en verde en `TT 08`.
20. **¿Qué métodos de pago se utilizan en la operación?** → **Transferencia**, **Cheque** y **Efectivo**, equilibrados según el perfil de `Dim_Clientes`.

---

## 🚚 Bloque 3: Preguntas 21 a 30 (Logística, Operaciones y Pareto)

21. **¿Qué porcentaje de pedidos resulta en cancelación?** → Exactamente **5.0%** (`260` pedidos), controlado en `p3_entregas_ciudad` y `TT 09`.
22. **¿Qué porcentaje de pedidos termina en devolución?** → **3.0%** (`156` pedidos), monitoreado mensualmente en `p3_evolucion_incidencias`.
23. **¿Qué porcentaje corresponde a producto averiado?** → **2.0%** (`104` pedidos), reflejado en morado en la barra apilada 100% de `TT 07`.
24. **¿Cómo se evalúa a los supervisores y vendedores?** → Mediante `[Semaforo Cumplimiento Vendedor]`: `🟢 >=95%`, `🟡 90%–94.9%`, `🔴 <90%`.
25. **¿Cuántos clientes pertenecen a la Clase B (Intermedios 15%)?** → **551 clientes** (`27.6%` de la cartera), aportando **RD$ 194.0M** (`15%` de ingresos).
26. **¿Cuántos clientes pertenecen a la Clase C (Cola Larga 5%)?** → **684 clientes** (`34.2%` de la cartera), aportando **RD$ 64.6M** (`5%` de ingresos).
27. **¿Qué estrategia comercial aplica a la Clase B?** → Campañas de *upselling* y fidelización para promoverlos a Clase A.
28. **¿Qué estrategia aplica a la Clase C?** → Automatización de marketing de bajo costo (email/WhatsApp) para mantener rentabilidad operativa.
29. **¿Existen productos sin ventas en el catálogo?** → Sí, **5 productos** (`IDs 46–50`) tienen `0` ventas, útiles para auditar inventario obsoleto (`RIGHT/LEFT ANTI JOIN`).
30. **¿Qué rango temporal cubre el análisis?** → Del **1 de enero de 2024 al 21 de diciembre de 2026** (`1,086` días en `Dim_Tiempo` / `Dim_Calendario`).

---

## 🤖 Bloque 4: Preguntas 31 a 35 (Arquitectura BI, UX e IA)

31. **¿Por qué se utiliza un Esquema en Estrella (Kimball) en SQL Server y Power BI?** → Separa hechos (`Fact_Ventas`) de dimensiones (`Clientes`, `Productos`, `Vendedores`, `Tiempo`), logrando consultas rápidas y medidas DAX limpias.
32. **¿Qué ventaja aporta el formato PBIP / PBIR / TMDL frente a un `.pbix` tradicional?** → Permite control de versiones en Git, auditoría automatizada Zero-Frown, edición modular JSON/TMDL y colaboración con IA.
33. **¿Por qué sincronizar los segmentadores (`syncGroup`) entre páginas?** → Garantiza coherencia analítica: al filtrar un `Año`, `Zona`, `Ciudad` o `TipoCliente`, el contexto se mantiene al navegar por todo el reporte.
34. **¿Qué valor agregan los 11 Report Page Tooltips en HTML + SVG?** → Transforman cada hover en una mini-consultoría ejecutiva con KPIs grandes, gráficos SVG multi-elemento y recomendación de negocio inmediata.
35. **¿Cómo aceleró la IA (Google Gemini + Antigravity CLI) la creación de este dashboard?** → Permitió diseñar, generar y validar las 96 medidas DAX, los 11 tooltips SVG, las 25 KPI cards HTML, la vista móvil y la documentación completa en una fracción del tiempo tradicional con **0 errores**.
