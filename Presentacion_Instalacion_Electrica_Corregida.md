<!--
Presentación Instalación Eléctrica — Bodega Climatizada y Supermercado (Duoc UC)
Versión corregida y alineada con el informe de memoria (Matías Méndez - Jeison Pinto)
Formato: Marp (markdown de diapositivas). Correcciones aplicadas:
 1) Iluminación supermercado homologada a 44 W por equipo (2x22 W): CTO 1 = 2,11 kW, I = 9,60 A
 2) Cascada recalculada: TDA Superm. 13,36 kW propia / 21,20 kW acumulada / IN 37,0 A
 3) Total proyecto: 30,39 kW, IN = 53,08 A
 4) Centros terminales TDA Bodega: 81 (antes 54)
 5) Caída de tensión: Vp = 1,77% (6,74 V), cumple RIC N° 03
 6) Malla a tierra: Icc = 0,637 kA, Smín = 5,31 mm2 (se mantiene 35 mm2)
 7) Nota de alineación económica: $11.020.320 materiales (informe) + $4.992.000 HH = $16.012.320
 8) Recordatorio de insertar capturas CAD en la lámina de planimetría
-->

<!-- theme: beam -->
<!-- paginate: true -->

<!-- _class: title -->

# Proyecto de Diseño de Instalación Eléctrica: Bodega Climatizada y Supermercado

## Examen de Asignatura — Diseño de Instalaciones Eléctricas

**Integrantes:** Jeison Pinto • Matías Méndez
**Docente:** Bernardo Iván Castro
Duoc UC — Diciembre 2026

| Ficha técnica resumen | |
| :-: | :-: |
| Ubicación | Collipulli, Región de La Araucanía |
| Superficie total | 660,6 m² (6 áreas funcionales) |
| Tensión / Frecuencia | 380 / 220 V Trifásico — 50 Hz |
| Potencia instalada | **30,39 kW (IN = 53,08 A)** |
| Climatización bodega | 10,5 HP Trifásico (17 °C) |
| Normativa aplicada | Pliegos SEC RIC N° 02 al 10 |
| Inversión estimada | $16.012.320 CLP (Materiales + HH) |

---

# Contenidos de la Presentación

Estructura integral de la memoria técnica, normativa SEC y evaluación económica

1. **Descripción y Alcance del Proyecto** — Emplazamiento en Collipulli, superficie total (660,6 m²) y requerimientos térmicos.
2. **Zonificación y Arquitectura en Cascada** — Distribución de 6 áreas funcionales y topología trifásica 380/220 V.
3. **Normativa SEC Aplicada (Pliegos RIC)** — Cumplimiento técnico de los Pliegos RIC N° 02, 03, 04, 05, 06, 07 y 10.
4. **Metodología y Cálculo Lumínico** — Método de los lúmenes, índice de local (K), factor de utilización y verificación lux.
5. **Cuadros de Carga por Tablero** — Desglose de circuitos en TDA Bodega (9), TDA Supermercado (5) y TDF Fuerza.
6. **Selección de Conductores y Caída de Tensión** — Dimensionamiento térmico a 33 °C (RV-K y H07Z1-K) y verificación **Vp = 1,77%**.
7. **Protecciones, Selectividad y Malla a Tierra** — Coordinación 63 A > 40 A > 20 A Curva D, diferenciales 30 mA y Rg = 10,25 Ω.
8. **Cubicación de Materiales y Equipamiento** — Listado valorizado con precios referenciales del mercado chileno (IVA incluido).
9. **Presupuesto de Mano de Obra (HH)** — Desglose de cuadrillas, horas hombre (312 HH) y tramitación SEC TE1.
10. **Resumen Económico y Conclusiones** — Estructura total de inversión ($16.012.320 CLP) y validación técnica.

---

# Alcance y Ubicación Geográfica del Proyecto

Emplazamiento real en Collipulli, Región de La Araucanía, y parámetros operativos base

- **Superficie Total Proyectada:** Bodega, sala de ventas y áreas anexas — 660,6 m².
- **Temperatura de Diseño Bodega:** Climatización industrial con compresor 10,5 HP (17 °C).
- **Red Baja Tensión Trifásica:** 50 Hz | cos φ = 0,87 | Potencia: **30,39 kW**.

**Vista Satelital Real del Terreno (Google Earth)**

*[ Insertar aquí la imagen satelital del terreno ]*

**Descripción General del Emplazamiento**

- Comuna y Región: Collipulli, Región de La Araucanía, Chile.
- Coordenadas Geográficas: 37°54'27.5"S 72°14'41.1"W.
- Objetivo del Proyecto: Diseño integral de la instalación eléctrica de alumbrado, fuerza y puesta a tierra para una bodega climatizada a 17 °C y supermercado anexo.
- Criterio de Ingeniería: Continuidad operativa mediante tableros seccionados en cascada, aislamiento de cargas motrices respecto a iluminación y estricto cumplimiento de los Pliegos Técnicos SEC RIC N° 02 al 10.
- Enchufes Bodega Principal: 6 tomas monofásicas distribuidas para operación logística y mantención.

---

# Zonificación y Dimensiones de Recintos

Desglose geométrico de las dependencias proyectadas y asignación de tableros

| Recinto / Dependencia | Ancho × Largo | Altura Techo | Superficie | Tablero Asignado | Uso Eléctrico Principal |
| :-: | :-: | :-: | :-: | :-: | :-: |
| Bodega Principal Climatizada | 12,0 m × 16,0 m | 4,50 m | 192,0 m² | TDA Bodega + TDF | 25 focos LED 24 W, 6 enchufes, Clima 10,5 HP |
| Supermercado (Sala de Ventas) | 18,0 m × 22,0 m | 5,00 m | 396,0 m² | TDA Supermercado | 48 equipos LED T8 (2×22 W) + 22 enchufes |
| Oficinas Administrativas (2 un.) | 3,0 m × 4,0 m c/u | 3,00 m | 24,0 m² (12 c/u) | TDA Bodega | 10 focos LED 24 W + enchufes ofimática |
| Pasillo de Camarines | 3,0 m × 9,70 m | 3,50 m | 29,1 m² | TDA Bodega | 5 focos LED 10 W + tomas de servicio |
| Vestuarios / Camarines (3 un.) | 3,0 m × 3,0 m c/u | 3,50 m | 27,0 m² (9 c/u) | TDA Bodega | 6 focos LED 30 W + 9 enchufes (CTO 9) |
| Caseta de Guardia | 3,0 m × 3,0 m | 2,20 m | 9,0 m² | TDA Bodega | 3 focos LED 24 W + tomas control acceso |
| Baños (H/M + Baño Universal) | 2×3 m y 3×4,5 m | 3,50 m | 19,5 m² | TDA Bodega | 7 focos LED 24 W + enchufes zona húmeda |

**Criterio de Agrupación por Proximidad:** Cada recinto fue calculado lumínicamente por separado según su geometría e índice de local (K). Posteriormente, las dependencias menores contiguas se agruparon en circuitos comunes dentro del TDA Bodega para optimizar protecciones y canalizaciones sin comprometer los niveles lux normativos.

---

# Arquitectura Eléctrica en Cascada (380 / 220 V)

Distribución trifásica secuencial desde empalme hasta tableros auxiliares y fuerza

**1. Cabecera en TDA Bodega**
Recibe la acometida (20 m) y alimentador principal (12 m) en RV-K 4×16 mm² subterráneo. Gestiona 9 circuitos monofásicos propios (9,20 kW) y deriva el subalimentador hacia el Supermercado.

**2. Derivación TDA Supermercado**
Alimentado mediante RV-K 4×10 mm² (20 m). Distribuye 5 circuitos monofásicos de sala de ventas (**13,36 kW**) y deriva la alimentación final hacia el tablero de fuerza.

**3. Independencia del TDF Clima**
Alimentado con RV-K 4×4 mm² (20 m) para el compresor trifásico de 10,5 HP (7,83 kW). Evita parpadeos (flicker) en luminarias al partir y permite corte autónomo para mantención.

*[ Insertar aquí el esquema de arquitectura en cascada ]*

---

# Marco Normativo Aplicado (Pliegos Técnicos SEC RIC)

Justificación reglamentaria de tableros, canalizaciones, protecciones, tierra e iluminación

| Pliego Normativo | Ámbito Reglamentario | Aplicación y Justificación en el Proyecto | Parámetro Verificado |
| :-: | :-: | :-: | :-: |
| RIC N° 02 | Tableros Eléctricos | Separación física y funcional entre alumbrado/enchufes (TDA Bodega, TDA Supermercado) y fuerza motriz (TDF), con equilibrio trifásico de cargas. | 3 Tableros IP65, cos φ = 0,87 |
| RIC N° 03 | Alimentadores y Demanda | Dimensionamiento de acometida (20 m), alimentador (12 m) y subalimentadores (20 m), verificando caída de tensión bajo el límite del 3%. | **ΔV = 1,77% (6,74 V)**, Límite ≤ 3,00% |
| RIC N° 04 | Conductores y Canalizaciones | Corrección de ampacidad por temperatura ambiente subterránea (33 °C), uso de cable libre de halógenos H07Z1-K y secciones mínimas reglamentarias. | 1,5 mm² Luz, 2,5 mm² Enchufes |
| RIC N° 05 | Protección contra Tensiones Peligrosas | Protección contra contactos indirectos mediante 14 diferenciales bipolares 2×25 A, 30 mA en todos los circuitos terminales de ambos TDA. | Sensibilidad 30 mA (14 Diferenciales) |
| RIC N° 06 | Puesta a Tierra | Malla enterrada a 0,7 m en terreno ρ = 85 Ω·m, calculada con Icc = 12·IN y uniones certificadas por compresión (Kf = 11,78). | Rg = 10,25 Ω, Límite ≤ 20 Ω |
| RIC N° 07 | Instalaciones de Equipos (Fuerza) | Circuito exclusivo para compresor trifásico de 10,5 HP, dimensionando conductor al 125% de IN y protección termomagnética Curva D. | 17,10 A (125%), Disyuntor 3×20 A D |
| RIC N° 10 (Anexo 10.1) | Instalaciones de Uso General | Cumplimiento de niveles mínimos de iluminancia media mantenida (Em) según actividad en cada recinto comercial e industrial. | 50 a 400 lux, 100% Cumple |

---

# Metodología de Cálculo Lumínico (RIC N° 10)

Aplicación del Método de los Lúmenes y determinación del Factor de Utilización (F.U.)

**Paso 1: Altura Útil del Plano de Trabajo (h)**
h = (4 / 5) × (H_techo − 0,85 m). Descuenta la altura estándar del plano de trabajo (0,85 m) y la suspensión de luminarias.

**Paso 2: Índice del Local (K) y Factor de Utilización**
K = (a × b) / [ h × (a + b) ]. Con K y los factores de reflexión (techo 0,7–0,8; paredes 0,3–0,5) se extrae el F.U. de tabla.

**Paso 3: Flujo Luminoso Total Requerido (ΦT)**
ΦT = (E_norma × Superficie) / (F.U. × F.M.). N° de luminarias = ΦT / Φ_lámpara (aproximado al entero superior).

**Paso 4: Verificación de Iluminancia Media (E_real)**
E_real = (N × Φ_lámpara × F.U. × F.M.) / Superficie ≥ E_norma. Garantiza que el nivel lumínico mantenido supere la exigencia del Anexo 10.1.

*[ Insertar aquí la tabla técnica de F.U. según índice de local K ]*

---

# Resultados Lumínicos: TDA Bodega y Áreas Anexas

Verificación de niveles de iluminancia media mantenida por recinto (RIC N° 10)

| Recinto | Área (m²) | Índice K | F.U. | Luminaria LED | Cant. | Norma (lux) | Obtenido (lux) |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| Bodega Principal (CTO 1 y 2) | 192,0 | 2,34 | 0,64 | Foco LED 24 W (2.600 lm) | 25 | 150 lux | 151,66 lux ✔ |
| Oficinas 1 y 2 (CTO 3) | 12,0 c/u | 0,99 | 0,48 | Foco LED 24 W (2.600 lm) | 5 c/u | 400 lux | 416,00 lux ✔ |
| Caseta de Guardia (CTO 3) | 9,0 | 1,38 | 0,57 | Foco LED 24 W (2.600 lm) | 3 | 300 lux | 395,20 lux ✔ |
| Pasillo de Camarines (CTO 4) | 29,1 | 1,08 | 0,48 | Foco LED 10 W (800 lm) | 5 | 50 lux | 52,70 lux ✔ |
| Vestuarios 1, 2 y 3 (CTO 4) | 9,0 c/u | 0,71 | 0,42 | Foco LED 30 W (3.600 lm) | 2 c/u | 200 lux | 268,80 lux ✔ |
| Baños H/M y Universal (CTO 4-5) | 6,0 / 13,5 | 0,57 / 0,85 | 0,34 / 0,42 | Foco LED 24 W (2.600 lm) | 2 / 5 | 200 lux | 206 / 249 lux ✔ |

**Resultado Global TDA Bodega:** Se proyectan 56 focos LED de alta eficiencia distribuidos en 5 circuitos dedicados (CTO 1 a CTO 5). Todos los recintos superan holgadamente el estándar mínimo exigido por el Pliego Técnico RIC N° 10 (Anexo 10.1).

---

# Resultados Lumínicos: Supermercado y Tabla Consolidada

Iluminación de sala de ventas (TDA Supermercado) y resumen general de Lámina 7

- **Canoas Herméticas LED T8:** Modelo 2×22 W (**44 W total por equipo** | 4.800 lm).
- **Iluminancia Media Obtenida:** 307,2 lux. Supera los 300 lux (Tabla 4.1 RIC N° 10).
- **Potencia CTO 1 Supermercado:** 48 equipos × 44 W = **2,11 kW** | Corriente nominal **I = 9,60 A @ 220 V**.

**Tabla Consolidada de Cálculo Lumínico por Recinto (Extraída de Lámina 7 del Proyecto)**

*[ Insertar aquí la tabla consolidada de la Lámina 7 ]*

**Nota de corrección:** La potencia de iluminación se homologó con el informe de memoria (44 W por equipo 2×22 W). Con 48 equipos: P = 2,11 kW e I = 9,60 A.

---

# Cuadro de Cargas: TDA Bodega (9 Circuitos)

Detalle exacto de potencias, corrientes nominales, protecciones y conductores

| Circuito | Dependencia / Servicio | Centros | Potencia | Corriente (IN) | Disyuntor / Dif. | Conductor / Ducto |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| CTO 1 | Alumbrado Interior Bodega (Sector A) | 10 focos LED 24 W | 0,24 kW | 1,09 A | 1×10 A + Dif. 2×25 A (30 mA) | H07Z1-K 1,5 mm² / PVC 20 mm |
| CTO 2 | Alumbrado Interior Bodega (Sector B) | 15 focos LED 24 W | 0,36 kW | 1,64 A | 1×10 A + Dif. 2×25 A (30 mA) | H07Z1-K 1,5 mm² / PVC 20 mm |
| CTO 3 | Alumbrado Oficinas 1-2 y Caseta Guardia | 10×24 W + 2×18 W | 0,28 kW | 1,25 A | 1×10 A + Dif. 2×25 A (30 mA) | H07Z1-K 1,5 mm² / PVC 20 mm |
| CTO 4 | Alumbrado Pasillo, Vestuarios y Baños H/M | 2×24 W + 6×30 W + 5×10 W | 0,28 kW | 1,26 A | 1×10 A + Dif. 2×25 A (30 mA) | H07Z1-K 1,5 mm² / PVC 20 mm |
| CTO 5 | Alumbrado Baño Universal | 5 focos LED 24 W | 0,12 kW | 0,54 A | 1×10 A + Dif. 2×25 A (30 mA) | H07Z1-K 1,5 mm² / PVC 20 mm |
| CTO 6 | Enchufes Caseta Guardia y Oficinas 1-2 | 6 enchufes × 250 W | 1,50 kW | 6,81 A | 1×16 A + Dif. 2×25 A (30 mA) | H07Z1-K 2,5 mm² / PVC 20 mm |
| CTO 7 | Enchufes Interior Bodega Principal | 3×250 W + 2×500 W + 1×750 W | 2,50 kW | 11,36 A | 1×16 A + Dif. 2×25 A (30 mA) | H07Z1-K 2,5 mm² / PVC 20 mm |
| CTO 8 | Enchufes Baños (Univ., H/M) y Pasillo | 4×250 W + 1×750 W | 1,75 kW | 7,95 A | 1×16 A + Dif. 2×25 A (30 mA) | H07Z1-K 2,5 mm² / PVC 20 mm |
| CTO 9 | Enchufes Pasillo y Vestuarios / Camarines | 9 enchufes × 250 W | 2,25 kW | 10,22 A | 1×16 A + Dif. 2×25 A (30 mA) | H07Z1-K 2,5 mm² / PVC 20 mm |
| **TOTAL** | **Carga Propia TDA Bodega (9 Circuitos)** | **81 Centros Terminales** | **9,20 kW** | **53,08 A (Gral\*)** | **Gral: 3×63 A (Cascada)** | **Alim: RV-K 4×16 mm²** |

**\*Nota Técnica:** La corriente general de 53,08 A en cabecera del TDA Bodega corresponde a la carga acumulada total del proyecto (9,20 kW TDA Bodega + 13,36 kW TDA Supermercado + 7,83 kW TDF = 30,39 kW en 380/220 V, cos φ = 0,87).

---

# Cuadros de Carga: TDA Supermercado, TDF y Balance General

Detalle de circuitos de sala de ventas, fuerza motriz y resumen trifásico total

| Tablero / Circuito | Descripción de Carga | Centros / Equipo | Potencia | Corriente (IN) | Protección / Cable |
| :-: | :-: | :-: | :-: | :-: | :-: |
| TDA Superm. — CTO 1 | Alumbrado Sala de Ventas | 48 equipos LED T8 (2×22 W, 44 W c/u) | **2,11 kW** | **9,60 A (220 V)** | 1×10 A + Dif. 30 mA | 1,5 mm² |
| TDA Superm. — CTO 2 | Enchufes Sala de Ventas (Zona Cajas) | 3×500 W + 1×750 W | 2,25 kW | 10,23 A (220 V) | 1×16 A + Dif. 30 mA | 2,5 mm² |
| TDA Superm. — CTO 3 | Enchufes Sala de Ventas (Góndolas A) | 6 enchufes × 500 W | 3,00 kW | 13,64 A (220 V) | 1×16 A + Dif. 30 mA | 2,5 mm² |
| TDA Superm. — CTO 4 | Enchufes Sala de Ventas (Góndolas B) | 6 enchufes × 500 W | 3,00 kW | 13,64 A (220 V) | 1×16 A + Dif. 30 mA | 2,5 mm² |
| TDA Superm. — CTO 5 | Enchufes Sala de Ventas (Perímetro) | 6 enchufes × 500 W | 3,00 kW | 13,64 A (220 V) | 1×16 A + Dif. 30 mA | 2,5 mm² |
| TDF Fuerza — CTO 1 | Aire Acondicionado Bodega (17 °C) | Compresor Trifásico 10,5 HP | 7,83 kW | 13,68 A (380 V) | 3×20 A Curva D | RV-K 4×4 mm² |

**CONSOLIDADO GENERAL POR TABLERO (SISTEMA TRIFÁSICO EQUILIBRADO 380 / 220 V — cos φ = 0,87)**

| Tablero Proyectado | Circuitos | Potencia Propia | Potencia Acumulada | Corriente Nominal (IN) | Disyuntor y Alimentador |
| :-: | :-: | :-: | :-: | :-: | :-: |
| TDF Aire Acondicionado | 1 Trifásico Fuerza | 7,83 kW | 7,83 kW | 13,68 A (17,10 A al 125%) | 3×20 A Curva D, RV-K 4×4 mm² (20 m) |
| TDA Supermercado | 5 Monof. + Salida TDF | **13,36 kW** | **21,20 kW** | **37,0 A Trifásica** | 3×40 A, RV-K 4×10 mm² (20 m) |
| TDA Bodega (General) | 9 Monof. + Salida Superm. | 9,20 kW | **30,39 kW (Total)** | **53,08 A Trifásica Total** | 3×63 A, RV-K 4×16 mm² (20+12 m) |

---

# Metodología de Selección de Conductores (RIC N° 04)

Criterios térmicos a 33 °C, aislamiento libre de halógenos y capacidad de transporte

| Tramo / Circuito | Conductor | Canalización | I Diseño | I Admisible |
| :-: | :-: | :-: | :-: | :-: |
| Acometida (20 m) y Alimentador Principal (12 m) | RV-K 4×16 mm² (XLPE 0,6/1 kV) | Ducto TDP / PVC Schedule 80 (Subt.) | **53,08 A** | ≈ 72 A (Cumple ✔) |
| Subalimentador 1: TDA Bodega → Supermercado | RV-K 4×10 mm² (XLPE 0,6/1 kV) | Ducto TDP / PVC Schedule 80 (20 m) | **37,0 A** | 60 A (Cumple ✔) |
| Subalimentador 2: TDA Supermercado → TDF | RV-K 4×4 mm² (XLPE 0,6/1 kV) | Ducto PVC Conduit 20 mm (20 m) | 17,10 A (125% mot.) | 34 A (Cumple ✔) |
| Circuitos Terminales de Alumbrado (6 CTO) | H07Z1-K 1,5 mm² (Libre Halógenos) | Tubería PVC Conduit 20 mm + Cajas | 0,54 – 9,60 A | 15 A (Prot. 10 A ✔) |
| Circuitos Terminales de Enchufes (8 CTO) | H07Z1-K 2,5 mm² (Libre Halógenos) | Tubería PVC Conduit 20 mm + Cajas | 6,81 – 13,64 A | 20 A (Prot. 16 A ✔) |

**1. Capacidad de Transporte (Ampacidad):** Corregida por temperatura ambiente subterránea de 33 °C y agrupamiento, asegurando Iz_corregida ≥ In_protección ≥ IB.

**2. Tipo de Aislación y Seguridad:** Alimentadores subterráneos: Multipolar RV-K (XLPE 0,6/1 kV) en ducto TDP / PVC Schedule 80. Circuitos terminales: Monopolar H07Z1-K (EVA libre de halógenos, 450/750 V) en PVC Conduit 20 mm.

**3. Código de Colores Normativo (RIC N° 04):** Identificación estricta: Rojo / Negro / Azul (Fases), Blanco (Neutro) y Verde (Conductor de protección a tierra).

---

# Cálculo de Caída de Tensión por Tramo (RIC N° 03)

Verificación acumulada desde el empalme hasta el punto más desfavorable (TDF)

**Vp = ( √3 × ρ × L × IN × cos φ ) / S  |  ρ_Cu = 0,018 Ω·mm²/m  •  √3 = 1,732**

**1,77% (6,74 V)**

Límite RIC N° 03: ≤ 3,00% (11,4 V). Margen disponible: 1,23%.

| Tramo Evaluado | Longitud (L) | Sección (S) | Corriente (IN) | Caída (Vp) | % Acumulado |
| :-: | :-: | :-: | :-: | :-: | :-: |
| Tramo 1: Acometida (Empalme E → Medidor M) | 20 m | 16 mm² (RV-K) | 53,08 A | 1,80 V | 0,47 % |
| Tramo 2: Alimentador Principal (M → TDA Bodega) | 12 m | 16 mm² (RV-K) | 53,08 A | 1,08 V | 0,76 % |
| Tramo 3: Subalimentador 1 (TDA Bodega → Superm.) | 20 m | 10 mm² (RV-K) | 37,0 A | 2,01 V | 1,29 % |
| Tramo 4: Subalimentador 2 (TDA Superm. → TDF Clima) | 20 m | 4 mm² (RV-K) | 13,68 A | 1,86 V | 1,77 % |
| **TOTAL ACUMULADO AL PUNTO MÁS DESFAVORABLE** | **72 m** | **Cascada** | — | **6,74 V** | **1,77 % (CUMPLE ✔)** |

---

# Selección y Coordinación de Protecciones (RIC N° 02, 05 y 07)

Selectividad amperimétrica en cascada, protección motriz Curva D y seguridad diferencial

**Selectividad en Cascada (RIC N° 02)**
- General TDA Bodega: Disyuntor tripolar 3×63 A (protege RV-K 4×16 mm² de 72 A admisibles; IN total 53,08 A).
- Subalimentador Supermercado: Disyuntor tripolar 3×40 A en salida y llegada (protege RV-K 4×10 mm² de 60 A; IN 37,0 A).
- Subalimentador TDF Fuerza: Disyuntor tripolar 3×20 A Curva D (protege RV-K 4×4 mm² de 34 A).
- Resultado: Selectividad total 63 A > 40 A > 20 A; una falla aguas abajo no desenergiza toda la planta.

**Protección Fuerza Motriz (RIC N° 07)**
- Equipo Protegido: Compresor trifásico de aire acondicionado de 10,5 HP (7.833 W, 380 V, cos φ = 0,87).
- Corriente Nominal: IN = 13,68 A.
- Factor Normativo 125%: 13,68 A × 1,25 = 17,10 A.
- Elección Técnica: Automático tripolar 3×20 A Curva D (13,68 A ≤ 20 A ≤ 28 A), soportando el peak de arranque sin disparos intempestivos.

**Protección Diferencial (RIC N° 05)**
- Circuitos Terminales TDA: 14 interruptores diferenciales bipolares de 2×25 A, sensibilidad 30 mA.
- Alumbrado (6 CTO): Termomagnéticos monopolares 1×10 A + diferencial 30 mA.
- Enchufes (8 CTO): Termomagnéticos monopolares 1×16 A + diferencial 30 mA.
- Excepción Normativa: El circuito dedicado del compresor en TDF prescinde de diferencial por ser carga fija industrial.

---

# Metodología y Cálculo de Malla a Tierra (RIC N° 06)

Dimensionamiento por cortocircuito y verificación de resistencia de puesta a tierra (Rg)

**A. Sección Mínima del Conductor (Falla a Tierra)**
- Corriente de cortocircuito considerada: Icc = 12 × IN = 12 × 53,08 A = **0,637 kA**.
- Tiempo de despeje t = 0,5 s | Factor Kf = 11,78 (uniones por compresión).
- Smín = Icc · Kf · √t = 0,637 × 11,78 × √0,5 = **5,31 mm²**.
- Selección RIC N° 06: Cable de cobre desnudo de 35 mm² (resistencia mecánica).

**B. Parámetros Constructivos de la Retícula**
- Resistividad del terreno (ρ): 85 Ω·m | Profundidad (h): 0,70 m.
- Geometría de malla: 4,0 m × 4,0 m (Área A = 16 m²), 3×3 conductores (Lc = 24 m).
- Electrodos verticales: 4 barras Copperweld de 3/4" × 1,5 m (LR = 6 m).
- Longitud total enterrada (LT): Lc + LR = 24 m + 6 m = 30 m.

**Desglose Numérico:**
- Rg = 85 × [ (1 / 30) + (1 / √(20 × 16)) × (1 + 1 / (1 + 0,7 × √(20 / 16))) ]
- Rg = 85 × ( 0,0333 + 0,0559 × 1,561 ) = 85 × 0,1206 = **10,25 Ω**

**Verificación RIC N° 06: Rg = 10,25 Ω ≤ 20 Ω (Cumple holgadamente)**

*[ Insertar aquí el desarrollo analítico en plano CAD (Sverak / Dwight) ]*

---

# Planimetría CAD y Esquemas Unilineales del Proyecto

Espacio dispuesto para insertar las capturas de planos de planta y unilineal AutoCAD

**PLANO 1: PLANTA DE ALUMBRADO, ENCHUFES Y FUERZA**

*[ INSERTAR AQUÍ CAPTURA DE AUTO-CAD: PLANTA GENERAL ]*

Incluye: Trazado de canalizaciones PVC 20 mm, ducto subterráneo Schedule 80, ubicación de TDA Bodega, TDA Supermercado, TDF y malla a tierra 4×4 m.

**PLANO 2: DIAGRAMA UNILINEAL Y CUADRO DE CARGAS**

*[ INSERTAR AQUÍ CAPTURA DE AUTO-CAD: UNILINEAL ]*

Incluye: Esquema en cascada desde Empalme (M), protecciones 3×63 A / 3×40 A / 3×20 A D, 14 diferenciales 30 mA, calibres RV-K / H07Z1-K y simbología SEC.

> **Pendiente antes de exponer:** reemplazar ambos marcadores por las capturas reales de AutoCAD.

---

# Cubicación de Materiales — Parte 1: Infraestructura y Conductores

Valores comerciales referenciales en mercado chileno (Dartel, Gobantes, Sodimac — IVA incl.)

| Partida / Categoría | Especificación Técnica y Cantidad Cubicada | Proveedores Ref. | Subtotal (CLP) |
| :-: | :-: | :-: | :-: |
| Conductores y Alimentadores | RV-K 4×16 mm² (32 m), RV-K 4×10 mm² (20 m), RV-K 4×4 mm² (20 m) y rollos H07Z1-K libre de halógenos de 1,5 mm² y 2,5 mm² (colores SEC). | Dartel / Gobantes / Tecnored | $1.808.050 |
| Sistema de Puesta a Tierra | 30 m cable cobre desnudo 35 mm², 4 barras Copperweld 3/4" × 1,5 m, conectores de compresión certificados (Kf = 11,78) y cámara de registro. | Dartel / Tecnored | $341.950 |
| Canalizaciones y Accesorios | Tubería PVC Conduit 20 mm, ducto subterráneo TDP / PVC Schedule 80 (alta resistencia mecánica), cajas de derivación, curvas y abrazaderas. | Sodimac / Imperial | $455.800 |
| Gabinetes y Tableros IP65 | 3 gabinetes metálicos estancos IP55/IP65 con barras de distribución trifásicas y riel DIN (TDA Bodega, TDA Supermercado y TDF Fuerza). | Dartel / Gobantes | $315.000 |
| **SUBTOTAL PARTE 1** | **Infraestructura Eléctrica, Canalizaciones, Tableros y Puesta a Tierra** | **IVA Incluido** | **$2.920.800** |

**Nota de Cubicación:** Metrajes obtenidos directamente desde la planimetría CAD (acometida 20 m, alimentador 12 m, subalimentadores 20 m c/u y retícula 4×4 m).

---

# Cubicación de Materiales — Parte 2: Protecciones, Luminarias y Clima

Equipamiento activo, iluminación LED y unidad industrial de climatización (IVA incluido)

| Partida / Categoría | Detalle de Equipos y Cantidades Cubicadas | Normativa | Subtotal (CLP) |
| :-: | :-: | :-: | :-: |
| Protecciones Eléctricas | Disyuntores tripolares (3×63 A, 3×40 A, 3×20 A Curva D), 14 monopolares (1×10 A y 1×16 A) y 14 diferenciales bipolares 2×25 A, 30 mA. | RIC N° 02, 05, 07 | $617.720 |
| Luminarias y Mecanismos | 48 equipos herméticos LED T8 (2×22 W = 44 W c/u), 45 focos LED 24 W, 6 focos LED 30 W, 5 focos LED 10 W, interruptores (9/12, 9/15, 9/24, 9/32) y 48 enchufes. | RIC N° 10 | $1.981.800 |
| **SUBTOTAL MAT. ELÉCTRICOS** | **Suma de Partes 1 y 2 (Conductores, Tierra, Ductos, Tableros, Protecciones y Luces)** | **IVA Incluido** | **$5.520.320** |
| Equipo Climatización Industrial | Unidad de Aire Acondicionado Industrial trifásica con compresor de 10,5 HP (7,83 kW, 380 V, 50 Hz, cos φ = 0,87) para mantener bodega a 17 °C. | Prov. Clima | $5.500.000 |
| **TOTAL MATERIALES Y EQUIPOS** | **Inversión Total Referencial en Adquisición de Materiales y Equipamiento** | **IVA Incluido** | **$11.020.320** |

---

# Presupuesto de Mano de Obra: Costos por Hora Hombre (HH)

Estimación de cuadrillas técnicas, rendimientos en terreno y tramitación SEC TE1

| Actividad / Partida de Ejecución | Cuadrilla Asignada | Horas (HH) | Valor Unit. HH | Subtotal (CLP) |
| :-: | :-: | :-: | :-: | :-: |
| 1. Excavación zanjas subterráneas y malla a tierra | 2 Ayudantes / Jornal | 64 HH | $12.000 | $768.000 |
| 2. Tendido ductos Schedule 80, PVC y cableado | 1 Maestro 1ª + 1 Ayudante | 112 HH | $16.000 | $1.792.000 |
| 3. Armado, montaje y peinado de tableros (TDA + TDF) | 1 Maestro Eléctrico 1ª | 56 HH | $18.000 | $1.008.000 |
| 4. Montaje de 104 luminarias, interruptores y enchufes | 1 Maestro 1ª + 1 Ayudante | 56 HH | $15.000 | $840.000 |
| 5. Pruebas de aislación, medición Rg y trámite SEC TE1 | Ingeniero / Instalador Clase A | 24 HH | $24.333 | $584.000 |
| **TOTAL MANO DE OBRA ELÉCTRICA** | **Ejecución Integral + Certificación TE1** | **312 HH** | **$16.000 (prom.)** | **$4.992.000** |

**Nota:** Incluye protocolos de medición de resistencia de puesta a tierra (Rg ≤ 20 Ω), continuidad, aislación y presentación de declaración eléctrica TE1 ante la SEC.

---

# Resumen Económico Total del Proyecto

Consolidación financiera de materiales eléctricos, equipamiento HVAC y mano de obra

**1. Materiales Eléctricos (IVA incluido): $5.520.320 CLP (34,5%)**
Conductores RV-K/H07Z1-K, malla a tierra, ductos, 3 tableros IP65, protecciones y 104 luminarias LED.

**2. Equipamiento Climatización Industrial: $5.500.000 CLP (34,3%)**
Unidad trifásica de aire acondicionado con compresor de 10,5 HP (7,83 kW) para climatización a 17 °C.

**3. Mano de Obra Especializada (312 HH): $4.992.000 CLP (31,2%)**
Obras civiles de tierra, canalización, montaje de tableros, luminarias, pruebas y declaración SEC TE1.

**INVERSIÓN TOTAL ESTIMADA DEL PROYECTO (IVA INCLUIDO): $16.012.320 CLP**

> **Alineación con el informe de memoria:** el informe consolida **$11.020.320 CLP** en materiales y equipamiento; el total de esta lámina ($16.012.320 CLP) añade la **mano de obra de $4.992.000 CLP (312 HH)**, partida que no está incluida en el informe.

---

# Conclusiones Técnicas y Normativas

Validación integral del diseño eléctrico de la bodega climatizada y supermercado

**Cumplimiento Normativo Integral (RIC 02–10)**
El diseño eléctrico satisface íntegramente los Pliegos Técnicos Normativos SEC vigentes, garantizando seguridad frente a contactos directos/indirectos (14 diferenciales de 30 mA), equilibrio trifásico y estanqueidad IP65 en tableros.

**Eficiencia Lumínica Comprobada por Recinto**
Mediante el método de los lúmenes y tecnología LED de alta eficacia, cada dependencia alcanza o supera los niveles mínimos del RIC N° 10 (151,66 lux en bodega, 307,2 lux en sala de ventas y 416 lux en oficinas).

**Seguridad Operativa, Selectividad y Puesta a Tierra**
La arquitectura en cascada con protecciones coordinadas (63 A > 40 A > 20 A Curva D) aísla las partidas del compresor de 10,5 HP, mantiene una caída de tensión de solo **1,77% (≤ 3%)** y asegura una malla a tierra de 10,25 Ω (≤ 20 Ω).

**Viabilidad Económica y Trazabilidad**
La cubicación detallada con precios reales de proveedores chilenos ($11.020.320 CLP en materiales y equipo HVAC) más la programación de 312 horas hombre ($4.992.000 CLP) entrega un presupuesto transparente y listo para ejecución.

---

<!-- _class: title -->

# Muchas gracias por su atención

Quedamos atentos a sus consultas y observaciones técnicas

**Proyecto de Diseño de Instalación Eléctrica: Bodega Climatizada y Supermercado**

**Expositores:** Jeison Pinto y Matías Méndez
Docente: Bernardo Iván Castro | Asignatura: Diseño de Instalaciones Eléctricas
Escuela de Ingeniería y Recursos Naturales — Duoc UC (Diciembre 2026)
