# Índice de Precios de Materiales de Construcción en Chile — Datos Abiertos (`Market Radar Chile`)

> **English summary:** Open regional benchmark dataset of **20 core construction materials across all 16 regions of Chile** (`320` regional records), published by **[Market Radar Chile](https://marketradar.cl/)** (**DPOV Systems SpA**, Tax ID `78.485.655-0` · D-U-N-S® `418008459`). Data is derived from daily multi-store price and stock tracking (`+580.000` SKUs, `+200` active retail chains and wholesalers, `+800` geolocated points of sale across Chile).

- **Informe oficial interactivo:** [https://marketradar.cl/indice-precios-construccion-chile/](https://marketradar.cl/indice-precios-construccion-chile/)
- **Periodo publicado:** `2026-12` *(fecha máxima de corte de datos: `2026-12-13`)*
- **Cobertura territorial:** 16 regiones de Chile (`20` materiales estándar × `16` regiones = **`320` registros**)
- **Archivos CSV directos:**
  - Última edición: [`data/latest.csv`](./data/latest.csv)
  - Edición mensual `2026-12`: [`data/2026-12_indice_precios_construccion_chile.csv`](./data/2026-12_indice_precios_construccion_chile.csv)
  - Edición mensual archivada `2026-11`: [`data/2026-11_indice_precios_construccion_chile.csv`](./data/2026-11_indice_precios_construccion_chile.csv)
- **Licencia:** Creative Commons Attribution 4.0 International (**CC BY 4.0**)

---

## 1. ¿Qué es Market Radar Chile?

**[Market Radar Chile](https://marketradar.cl/)** es el comparador nacional independiente de precios y disponibilidad de materiales de construcción, herramientas y ferretería en las 16 regiones de Chile, desarrollado por **[DPOV Systems SpA](https://dpovsystems.com/)**.

- **Sin venta directa ni comisiones:** conecta a constructoras, maestros, instaladores SEC y ferreterías locales sin intermediar pagos ni cobrar comisiones por transacción.
- **Alcance unificado:** monitoreo de **`+580.000 SKUs`** en **`+200 cadenas y comercios activos`** y **`+800 puntos de venta geolocalizados`** en todo Chile.
- **Módulos principales:** **Auditoría Pre-Compra** antes de emitir órdenes de compra o pagar en mesón (`/precios/`), Directorio **GeoRadar** de ferreterías locales sin sitio web (`/ferreterias/`), lectura OCR de cotizaciones PDF/foto y **Cubicador Beta** para **Cubicación Normada** bajo normativa chilena (`OGUC`, `NCh`, `SEC RIC`, sujeta a revisión profesional).

---

## 2. Resumen Nacional — 20 Materiales Base (2026-12)

Valores agregados en **CLP** a partir de las `320` filas regionales de [`data/latest.csv`](./data/latest.csv):

| Material | Categoría | Mín. Nacional (c/IVA) | Prom. Nacional (c/IVA) | Mín. Neto (sin IVA) | Ref. Retail (c/IVA) | Regiones | Ficha Oficial |
| :--- | :--- | ---: | ---: | ---: | ---: | :---: | :--- |
| Saco Cemento Gris Tradicional 25 kg | Cementos y Hormigones | **$3.500** | $5.293 | $2.941 | $5.434 | 16/16 | [Ver ficha](https://marketradar.cl/precios/cemento-gris-25kg/) |
| Hormigón Preparado Seco H-20 Saco 25 kg | Cementos y Hormigones | **$2.590** | $3.601 | $2.176 | $3.230 | 16/16 | [Ver ficha](https://marketradar.cl/precios/hormigon-preparado-h20-25kg/) |
| Hormigón Preparado Seco H-30 Saco 25 kg | Cementos y Hormigones | **$3.690** | $4.929 | $3.101 | $4.990 | 16/16 | [Ver ficha](https://marketradar.cl/precios/hormigon-preparado-h30-25kg/) |
| Barra Fierro Estriado para Construcción 8 mm 6 m | Fierros y Enfierradura | **$2.250** | $2.838 | $1.891 | $2.990 | 16/16 | [Ver ficha](https://marketradar.cl/precios/fierro-estriado-8mm-6m/) |
| Barra Fierro Estriado para Construcción 10 mm 6 m | Fierros y Enfierradura | **$3.290** | $4.320 | $2.765 | $4.434 | 16/16 | [Ver ficha](https://marketradar.cl/precios/fierro-estriado-10mm-6m/) |
| Fierro Estriado Construcción A630-420H 12 mm x 12 m | Fierros y Enfierradura | **$4.750** | $6.429 | $3.992 | $6.590 | 16/16 | [Ver ficha](https://marketradar.cl/precios/fierro-estriado-12mm-12m/) |
| Perfil Cuadrado de Acero 30x30x1.5 mm 6 m | Fierros y Perfiles de Acero | **$7.771** | $9.659 | $6.530 | $9.890 | 16/16 | [Ver ficha](https://marketradar.cl/precios/perfil-cuadrado-acero-30x30x1-5mm-6m/) |
| Perfil Cuadrado de Acero Estructural 40x40x2 mm 6 m | Fierros y Perfiles de Acero | **$11.980** | $15.770 | $10.067 | $16.290 | 16/16 | [Ver ficha](https://marketradar.cl/precios/perfil-cuadrado-acero-40x40x2mm-6m/) |
| Perfil Cuadrado de Acero Estructural 50x50x2 mm 6 m | Fierros y Perfiles de Acero | **$14.982** | $21.450 | $12.590 | $21.790 | 16/16 | [Ver ficha](https://marketradar.cl/precios/perfil-cuadrado-acero-50x50x2mm-6m/) |
| Tablero OSB Estructural 9.5 mm 1.22 x 2.44 m | Maderas y Tableros | **$8.690** | $11.244 | $7.303 | $11.090 | 16/16 | [Ver ficha](https://marketradar.cl/precios/tablero-osb-estructural-9-5mm-122x244m/) |
| Tablero OSB Estructural 11.1 mm 1.22 x 2.44 m | Maderas y Tableros | **$12.490** | $16.349 | $10.496 | $19.640 | 16/16 | [Ver ficha](https://marketradar.cl/precios/tablero-osb-estructural-11-1mm-122x244m/) |
| Tablero Terciado Estructural 15 mm 1.22 x 2.44 m | Maderas y Tableros | **$16.200** | $22.136 | $13.613 | $22.778 | 16/16 | [Ver ficha](https://marketradar.cl/precios/tablero-terciado-estructural-15mm-122x244m/) |
| Tablero Terciado Estructural Pino 18 mm 1.22 x 2.44 m | Maderas y Tableros | **$17.650** | $24.286 | $14.832 | $23.570 | 16/16 | [Ver ficha](https://marketradar.cl/precios/terciado-estructural-pino-18mm-122x244m/) |
| Plancha Volcanita / Yeso-Cartón ST 10 mm 1.20 x 2.40 m | Tabiquería y Aislación | **$5.190** | $7.245 | $4.361 | $7.100 | 16/16 | [Ver ficha](https://marketradar.cl/precios/volcanita-st-10mm-120x240m/) |
| Plancha Volcanita / Yeso-Cartón ST 15 mm 1.20 x 2.40 m | Tabiquería y Aislación | **$7.990** | $11.355 | $6.714 | $12.129 | 16/16 | [Ver ficha](https://marketradar.cl/precios/volcanita-st-15mm-120x240m/) |
| Plancha Fibrocemento Lisa 6 mm 1.20 x 2.40 m | Planchas y Tabiquería | **$11.490** | $16.427 | $9.655 | $16.524 | 16/16 | [Ver ficha](https://marketradar.cl/precios/fibrocemento-liso-6mm-120x240m/) |
| Saco Adhesivo Cerámico Doble Acción DA 25 kg | Adhesivos y Morteros | **$7.693** | $10.219 | $6.465 | $9.502 | 16/16 | [Ver ficha](https://marketradar.cl/precios/adhesivo-ceramico-da-25kg/) |
| Tubo PVC Sanitario Gris 110 mm x 3 m | Gasfitería y Tuberías | **$7.990** | $10.935 | $6.714 | $11.530 | 16/16 | [Ver ficha](https://marketradar.cl/precios/tubo-pvc-sanitario-110mm-3m/) |
| Tubo PVC Conduit Eléctrico Naranjo 16 mm x 3 m | Electricidad y Protecciones | **$485** | $832 | $408 | $838 | 16/16 | [Ver ficha](https://marketradar.cl/precios/tubo-pvc-conduit-16mm-3m/) |
| Pintura Látex Extracubriente Blanco Tineta (5 Galones) | Pinturas y Revestimientos | **$29.692** | $59.904 | $24.951 | $68.454 | 16/16 | [Ver ficha](https://marketradar.cl/precios/pintura-latex-blanco-tineta/) |

> **Aviso de referencia (SERNAC / transparencia de mercado):** Los precios publicados corresponden a referencias de mercado capturadas por sucursal/región y están sujetos a verificación en tiempo real (Just-In-Time) al cotizar directamente en [marketradar.cl](https://marketradar.cl/). Este repositorio publica únicamente agregados estadísticos por material y región (no incluye nombres de comercios individuales ni SKUs propietarios).

---

## 3. Metodología y Diccionario de Columnas

### Metodología
1. **Normalización técnica:** cada SKU se homologa por especificación física exacta (peso en kg, espesor en mm, largo en m, volumen en galón/tineta).
2. **Paridad tributaria explícita:** se informan precios brutos con **19% de IVA incluido (`c/IVA`)** y su equivalente **Neto (`precio / 1.19`)** para presupuestos de obra, licitaciones y órdenes de compra B2B.
3. **Agregación regional:** para cada par *(material, región)* se reporta el piso verificado (`precio_minimo`), promedio regional (`precio_promedio`), techo observado (`precio_maximo`), referencia retail promedio, número de ofertas verificadas y tasa de quiebre de stock (`stockout_rate_pct`).

### Diccionario de columnas (`data/latest.csv`)

| Columna | Tipo | Descripción |
| :--- | :--- | :--- |
| `periodo` | `YYYY-MM` | Mes de corte de la edición del índice. |
| `fecha_corte` | `YYYY-MM-DD` | Fecha exacta del último registro consolidado en la región. |
| `categoria` | `string` | Familia constructiva (Cementos, Fierros, Tabiquería, Maderas, etc.). |
| `material_clave` | `string` | Identificador técnico normalizado del commodity. |
| `material` | `string` | Nombre comercial y especificación estándar del material. |
| `region` | `string` | Región de Chile (`16` regiones). |
| `precio_minimo_clp_iva` | `integer` | Precio mínimo regional observado en CLP con 19% IVA incluido. |
| `precio_promedio_clp_iva` | `integer` | Precio promedio regional observado en CLP con 19% IVA incluido. |
| `precio_maximo_clp_iva` | `integer` | Precio máximo regional observado en CLP con 19% IVA incluido. |
| `precio_ref_retail_clp_iva` | `integer` | Precio de referencia promedio en retail tradicional (CLP con IVA; `0` si no aplica). |
| `precio_minimo_clp_neto` | `integer` | Equivalente Neto (`round(precio_minimo_clp_iva / 1.19)`) en CLP. |
| `precio_promedio_clp_neto` | `integer` | Equivalente Neto (`round(precio_promedio_clp_iva / 1.19)`) en CLP. |
| `ofertas_verificadas` | `integer` | Cantidad de ofertas activas consideradas en la región. |
| `tasa_quiebre_stock_pct` | `float` | Porcentaje de ofertas sin stock al momento de la captura (`%`). |
| `url_ficha_oficial` | `url` | Ficha nacional canónica actualizada diariamente en `marketradar.cl`. |

---

## 4. Estudios Especiales de Mercado (Datos Abiertos)

| Fecha | Estudio | Cobertura | Acceso Directo |
| :---: | :--- | :--- | :--- |
| `2026-11` | **Mercado Ferretero y Compras Públicas de Construcción en Chile (2023–2026)** | 36 meses ChileCompra (`44.085` prov.), `4.339` ferreterías en 16 regiones, brecha digital y auditoría regional `P25/P50/P75` en Neto (`6` gráficos + `8` CSVs) | [Leer estudio completo](./estudios/2026-11-mercado-ferretero-y-compras-publicas-chile/) |

---

## 5. Planes Permanentes, Auditoría Pre-Compra, Cubicación Normada y ROI

Market Radar Chile (`marketradar.cl`) cobra **$0 de comisión por transacción** (no intermedia ventas), permite realizar **2–3 búsquedas reales sin registro** en portada y ofrece **7 días de prueba gratis sin tarjeta de crédito** vía **correo corporativo (`@empresa.cl`)**, **WhatsApp (`+56 9 5676 7819`)** o cuenta Google en web y App Android ([Google Play](https://play.google.com/store/apps/details?id=com.dpovsystems.marketradar)).

### Planes Oficiales Permanentes (`DPOV Systems SpA` · Facturación Electrónica SII)

| Plan | Precio Mensual | Tributación / DTE | Perfil Ideal y Alcance Principal |
| :--- | :---: | :---: | :--- |
| **Entrada y Prueba (2–3 búsquedas + 7 días)** | **$0 CLP** | Sin tarjeta | 2–3 búsquedas reales sin login + 7 días de prueba vía correo corporativo (`@empresa.cl`), WhatsApp (`+56 9 5676 7819`) o Google. |
| **Maestro / Independiente / SEC** | **$15.000 CLP/mes c/IVA** | `c/IVA` (DTE 39) | **Auditoría Pre-Compra** en `<15 s` por comuna, normalización por unidad técnica, lectura OCR por foto y **Cubicador Beta (`Cubicación Normada` OGUC / NCh / SEC RIC, sujeta a revisión profesional)**. |
| **PYME / Constructora / Compra Ágil** | **$55.000 CLP/mes + IVA** | `Neto + IVA` (DTE 33) | **Auditoría Pre-Compra** masiva multi-tienda (Excel/OCR), **Cubicación Normada**, vigilancia de precios y comparación contra piso regional `P25` / mediana `P50`. |
| **Constructora / Equipos** | **$180.000 CLP/mes + IVA** | `Neto + IVA` (DTE 33) | **Auditoría Pre-Compra** complementaria para equipos que operan `iConstruye`: auditoría en Neto regional, compras express en obra y multiusuario. |
| **GeoRadar Ferreterías Locales** | **$0 CLP** | `0%` comisión | Vitrina comunal indexada en Google (`/ferreterias/{comuna}/{local}`) + contacto directo por WhatsApp y correo. |

### Ecuación Financiera Dura: Costo vs. Ahorro Empírico (Auditoría Regional en Neto `N >= 5`)

En nuestra auditoría metodológica `"Manzanas con Manzanas"` sobre `2.193` líneas homologadas limpias de compras reales en Chile (`Sep–Nov 2026`, evaluadas en **CLP Neto dentro de la misma región** con mínimo `5` proveedores elegibles, excluyendo contratos con logística especial), las compras sin referencia regional pagan en promedio **`+12,29%` sobre el Piso Competitivo (`P25`)**: **`+11,76%`** en obra gruesa (`8%–15%`) y **`+15,37%`** en terminaciones y eléctricos (`15%–25%`).

| Perfil de Comprador | Compra Referencial | Ahorro Conservador hacia `P25` | Plan Permanente | Retorno Mensual (ROI) |
| :--- | :---: | :---: | :---: | :--- |
| **Maestro / Técnico SEC** | `$300.000 CLP` (1 compra c/IVA) | `10%–15%` (`$30.000–$45.000 CLP`) | `$15.000 CLP/mes c/IVA` | Amortiza **2 a 3 meses** en una sola compra. |
| **PYME / Compra Ágil** | `$3.000.000 CLP/mes` Neto | `8%–12%` (`$240.000–$360.000 CLP/mes`) | `$55.000 CLP/mes + IVA` | **4,4x a 6,5x** sobre el valor del plan. |
| **Constructora Mediana** | `$20.000.000 CLP/mes` Neto | `8%–10%` (`$1.600.000–$2.000.000 CLP/mes`) | `$180.000 CLP/mes + IVA` | **> 8x** como segunda opinión en Auditoría Pre-Compra. |

> **English Summary (`Market Radar Chile`):** Developed by **DPOV Systems SpA**, Market Radar Chile provides **2–3 open trial searches without login** plus a **7-day free trial (no credit card required)** via corporate email (`@empresa.cl`), WhatsApp (`+56 9 5676 7819`), or Google on web and Android. Core workflows combine **Pre-Purchase Audit (`Auditoría Pre-Compra`)** before issuing POs and **Normative Takeoff (`Cubicación Normada` — Cubicador Beta under Chilean OGUC, NCh, and SEC RIC standards, subject to professional review)**. Permanent SII-invoiced SaaS plans are **$15.000 CLP/mes c/IVA** (Boleta DTE 39) for independent contractors, **$55.000 CLP/mes + IVA** (Net, DTE 33) for SME builders and Compra Ágil bidders, and **$180.000 CLP/mes + IVA** (Net, DTE 33) for enterprise procurement teams complementing `iConstruye`. Based on our regional Net price audit (`2,193` clean line items with `N >= 5` eligible suppliers), buyers capture **`8%–15%`** savings in core rough construction commodities and **`15%–25%`** in finishes/electrical supplies relative to regional `P25` benchmarks — yielding **4.4x–8x+ monthly ROI** with `0%` transaction commissions. GeoRadar digital storefronts for local hardware stores are **$0 CLP**.

---

## 6. Cómo Citar este Dataset (CC BY 4.0)

```text
Market Radar Chile — DPOV Systems SpA (2026). Índice de Precios de Materiales de Construcción en Chile (2026-12). Disponible en: https://marketradar.cl/indice-precios-construccion-chile/
```

---

## 7. Enlaces Oficiales

- **Plataforma y Buscador (2–3 búsquedas sin registro · 7 días de prueba):** [https://marketradar.cl/](https://marketradar.cl/)
- **App Oficial Android (Google Play):** [https://play.google.com/store/apps/details?id=com.dpovsystems.marketradar](https://play.google.com/store/apps/details?id=com.dpovsystems.marketradar)
- **Índice Mensual Oficial:** [https://marketradar.cl/indice-precios-construccion-chile/](https://marketradar.cl/indice-precios-construccion-chile/)
- **Directorio Nacional de Precios:** [https://marketradar.cl/precios/](https://marketradar.cl/precios/)
- **GeoRadar — Ferreterías Locales:** [https://marketradar.cl/ferreterias/](https://marketradar.cl/ferreterias/)
- **Ficha Institucional:** [https://marketradar.cl/que-es-market-radar-chile/](https://marketradar.cl/que-es-market-radar-chile/)
- **Empresa Desarrolladora:** [DPOV Systems SpA](https://dpovsystems.com/) (`contacto@dpovsystems.com`)
- **Canales Oficiales:** [LinkedIn](https://www.linkedin.com/company/dpov-systems-spa/) · [YouTube](https://www.youtube.com/@marketradarchile) · [TikTok](https://www.tiktok.com/@marketradarchile) · [Facebook](https://www.facebook.com/profile.php?id=61596866904320)
