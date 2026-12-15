# Vidriera Insights — 15/12/2026

Análisis de **1,668 autos usados activos** (USD) de **20 automotoras** uruguayas,
a partir de los datos públicos de [Vidriera](https://vidriera-uy.vercel.app).

## 1. Marcas con más stock
![](brands.png)

| brand      |   listings |   median_price |   median_year |   median_km |
|:-----------|-----------:|---------------:|--------------:|------------:|
| Chevrolet  |        442 |          13190 |          2020 |       74490 |
| Renault    |        163 |           9990 |          2019 |       98769 |
| Volkswagen |        119 |          12790 |          2018 |      108002 |
| Nissan     |        117 |          12900 |          2018 |       95277 |
| Fiat       |         99 |           9600 |          2018 |      115538 |
| Peugeot    |         97 |          10990 |          2016 |      104500 |
| Hyundai    |         87 |          14890 |          2019 |      110008 |
| Citroën    |         72 |          11900 |          2020 |       80575 |
| Suzuki     |         65 |          10790 |          2019 |       84840 |
| Ford       |         63 |          10990 |          2017 |      125378 |
| Bmw        |         29 |          27900 |          2014 |       88060 |
| Toyota     |         28 |          23245 |          2018 |      248128 |

## 2. Depreciación

### Curva general
Mediana del precio publicado según la antigüedad, como % de la mediana de los autos de **0–1 año que hoy
están en el stock usado** (no del precio de lista 0 km). Mezcla modelos distintos: los autos nuevos del
stock son más SUVs y marcas chinas que los viejos, así que la curva **exagera** la caída. Para comparar
autos de verdad, ver las tablas por modelo.

![](depreciation.png)

|   age |   listings |   median_price |   value_kept_pct |
|------:|-----------:|---------------:|-----------------:|
|     0 |         26 |          22945 |            109.7 |
|     1 |         69 |          18900 |             90.3 |
|     2 |        122 |          17240 |             82.4 |
|     3 |        126 |          16095 |             76.9 |
|     4 |        131 |          15590 |             74.5 |
|     5 |         93 |          15990 |             76.4 |
|     6 |        119 |          13900 |             66.4 |
|     7 |        116 |          11990 |             57.3 |
|     8 |        162 |          11990 |             57.3 |
|     9 |         93 |          10900 |             52.1 |
|    10 |         68 |          10945 |             52.3 |
|    11 |         83 |           9900 |             47.3 |
|    12 |         71 |          10290 |             49.2 |
|    13 |         64 |           9990 |             47.7 |
|    14 |         63 |           9800 |             46.8 |
|    15 |         64 |           8900 |             42.5 |

### Por modelo, separando edad y kilometraje
Dos regresiones log-lineales por modelo (autos de hasta 12 años, modelos con ≥20 publicaciones):

- `total_yearly_loss_pct`: `log(precio) ~ antigüedad`. La pérdida anual que ve un comprador, que mezcla
  envejecer y sumar kilómetros.
- `yearly_loss_pct`: `log(precio) ~ antigüedad + km`. La pérdida **solo por edad**, a igual kilometraje.
- `loss_per_10k_km_pct`: en la misma regresión, la pérdida por cada **10.000 km** extra a igual edad.

Un valor bajo significa que el modelo **retiene mejor su valor**. Muestras chicas dan coeficientes ruidosos
(un valor negativo en km indica justamente eso).

![](models.png)

| brand     | model    |   listings |   median_price |   yearly_loss_pct |   loss_per_10k_km_pct |   total_yearly_loss_pct |
|:----------|:---------|-----------:|---------------:|------------------:|----------------------:|------------------------:|
| Citroën   | C3       |         33 |          11990 |               0.9 |                   3.3 |                     3.8 |
| Renault   | Kwid     |         26 |           9945 |               1.7 |                   0.6 |                     1.8 |
| Chevrolet | Onix     |        160 |          13990 |               2.6 |                   2   |                     4.3 |
| Chevrolet | Prisma   |         26 |          10945 |               3.2 |                   1.5 |                     4.5 |
| Chevrolet | Joy      |         53 |          10990 |               3.3 |                   1.7 |                     4.4 |
| Peugeot   | 208      |         26 |          12990 |               4.3 |                   1   |                     4.4 |
| Chevrolet | Tracker  |         40 |          18390 |               5.8 |                   1.1 |                     6.8 |
| Nissan    | Versa    |         22 |          13200 |               7.5 |                  -0.3 |                     6.5 |
| Ford      | Ecosport |         20 |          10945 |             nan   |                 nan   |                     2   |
| Renault   | Sandero  |         23 |           9290 |             nan   |                 nan   |                     2.7 |
| Suzuki    | Celerio  |         21 |          10290 |             nan   |                 nan   |                     5.1 |
| Renault   | Oroch    |         21 |          15500 |             nan   |                 nan   |                     7.6 |

### Desde 0 km
Valor que conserva un usado frente a **lo que costaba 0 km el mismo modelo en su año**. Un Onix 2021 se
compara con el precio del Onix 0 km en 2021, no con el de hoy: los precios nuevos cambian bastante con los años y
usar el de hoy distorsiona la depreciación.

Los precios 0 km de cada año salen de la
[lista de Autoblog Uruguay](https://www.autoblog.com.uy/p/precios-0km.html) tal como la guardó el
[Internet Archive](https://web.archive.org/) a comienzos de cada año (2019–2026, 5,926
precios). Por ejemplo, la mediana de las versiones comparables del Onix:

|   year |   new_price |   base_price |   versions |
|-------:|------------:|-------------:|-----------:|
|   2019 |       17290 |        14490 |          5 |
|   2020 |       18440 |        16290 |          4 |
|   2021 |       19990 |        16490 |          9 |
|   2022 |       20490 |        16990 |          9 |
|   2023 |       21690 |        17990 |          9 |
|   2024 |       22390 |        17190 |          9 |
|   2025 |       22690 |        17490 |          9 |
|   2026 |       23490 |        18990 |          7 |

Solo cuentan versiones **comparables** (misma motorización que los usados y sin sub-modelos que casi no aparecen
entre ellos, como el Swift Sport). Se ajusta `log(precio usado / precio 0 km de su año) ~ antigüedad` por modelo y
se lee a 1, 3 y 5 años, **solo dentro de las edades que cubren los datos** (un hueco aparece vacío). Como no se sabe
la versión de cada usado, `kept_3y_pct` compara contra la versión mediana y `kept_3y_vs_base_pct` contra la más
barata: el valor real está entre las dos.

Una curva **plana** (igual % a 1, 3 y 5 años) no es un error: significa que los usados de ese modelo acompañaron
la suba de su precio 0 km, así que uno de 2019 vale, respecto de lo que costó, lo mismo que uno de 2024.

Límites: son precios de lista (sin las bonificaciones de las concesionarias, lo que exagera un poco la pérdida) y
precios publicados de usados (no de venta).

![](from_new.png)

| brand     | model   |   used_listings | years_covered   |   median_used_age |   kept_1y_pct |   kept_3y_pct |   kept_5y_pct |   kept_3y_vs_base_pct |
|:----------|:--------|----------------:|:----------------|------------------:|--------------:|--------------:|--------------:|----------------------:|
| Fiat      | Strada  |              11 | 2020–2026       |               3   |          91   |          85.3 |          80   |                  98.6 |
| Fiat      | Mobi    |              11 | 2019–2026       |               7   |          78.4 |          79.1 |          79.7 |                  82.4 |
| Renault   | Oroch   |              15 | 2019–2026       |               4   |          90.6 |          78.4 |          67.8 |                  87.1 |
| Suzuki    | Celerio |              16 | 2019–2026       |               5.5 |          77.3 |          77.8 |          78.2 |                  82.9 |
| Hyundai   | Hb20    |              15 | 2019–2025       |               4   |          78.7 |          71.3 |          64.5 |                  96.1 |
| Chevrolet | Montana |              18 | 2024–2025       |               2   |          85.9 |          70.9 |         nan   |                  84.4 |
| Renault   | Kwid    |              23 | 2019–2026       |               6   |          67.4 |          69.4 |          71.4 |                  75.2 |
| Chevrolet | Onix    |             139 | 2019–2025       |               3   |          67.1 |          69.4 |          71.7 |                  83.7 |
| Chevrolet | Tracker |              29 | 2019–2026       |               4   |          70.9 |          66.9 |          63.2 |                  73.6 |
| Nissan    | Versa   |              13 | 2019–2025       |               4   |          64.6 |          65.4 |          66.3 |                  76.3 |
| Chevrolet | Cruze   |              10 | 2019–2023       |               3   |         nan   |          64.3 |          59.6 |                  64.3 |
| Chevrolet | S10     |              10 | 2021–2026       |               1.5 |          64.8 |          63.9 |          62.9 |                  89.3 |
| Nissan    | Kicks   |              18 | 2019–2025       |               4.5 |          69.9 |          63.9 |          58.4 |                  69.3 |
| Renault   | Sandero |              11 | 2019–2023       |               5   |         nan   |          63.2 |          65.3 |                  65.3 |
| Peugeot   | 208     |              16 | 2019–2025       |               3.5 |          67.9 |          60.4 |          53.7 |                  71.4 |
| Citroën   | C3      |              23 | 2020–2025       |               2   |          77.5 |          57.8 |          43.1 |                  65.7 |


## 3. Kilometraje
A igual marca, modelo y año, cada **10.000 km extra** cambian el precio en **USD -143**.

## 4. Combustible y caja
El combustible se completa desde el título cuando el aviso no lo indica (por ejemplo "EV", "Híbrido",
"Seagull"), porque cerca de un cuarto de los avisos no lo cargan.

| fuel      |   listings |   median_price |   median_age |
|:----------|-----------:|---------------:|-------------:|
| Híbrido   |         28 |          40945 |          2   |
| Diésel    |         64 |          28695 |          7.5 |
| Eléctrico |         12 |          26440 |          1   |
| Nafta     |        875 |          12590 |          7   |

| transmission   |   listings |   median_price |   median_age |
|:---------------|-----------:|---------------:|-------------:|
| Automática     |        220 |          18900 |            6 |
| Manual         |        344 |          10490 |            8 |

### Eléctricos e híbridos
| fuel      |   listings |   share_pct |   median_price |   median_year | top_brands                                          |
|:----------|-----------:|------------:|---------------:|--------------:|:----------------------------------------------------|
| Eléctrico |         12 |        0.72 |          26440 |          2025 | Byd (2), Jac (2), Volvo (1), Dongfeng (1)           |
| Híbrido   |         28 |        1.68 |          40945 |          2024 | Hyundai (7), Bmw (4), Mercedes-Benz (3), Suzuki (2) |

Los eléctricos usados son casi todos de **2024–2026**: el mercado de eléctricos de segunda mano en Uruguay
recién empieza. Con tan pocos autos no tiene sentido estimar su depreciación todavía; la sección 8 sigue
cómo crece su participación semana a semana.

| brand      | model    |   year |   mileage_km |   price | source_name       |
|:-----------|:---------|-------:|-------------:|--------:|:------------------|
| Jac        | E-S1     |   2026 |        26229 |   13900 | Autoventas        |
| Byd        | Seagull  |   2024 |        95000 |   17690 | Amaya Motors      |
| Geely      | Geometry |   2025 |        68559 |   18900 | Grupo Fiancar     |
| Jac        | E-S3     |   2026 |        15557 |   19900 | Shopping de Autos |
| Byd        | Yuan     |   2025 |        35000 |   23500 | Amaya Motors      |
| Dongfeng   | Mage     |   2026 |          nan |   24890 | Usados Fidocar    |
| Chery      | Eq7      |   2025 |        52000 |   27990 | Renato Conti      |
| Leapmotor  | B10      |   2026 |         6543 |   29290 | Car One           |
| Lynk & Co  | Lynk     |   2026 |        11882 |   33900 | Grupo Fiancar     |
| Volkswagen | Id.3     |   2025 |         2500 |   34990 | Renato Conti      |
| Bmw        | Ix3      |   2023 |        44332 |   43900 | Grupo Fiancar     |
| Volvo      | C40      |   2022 |        35500 |   52990 | Amaya Motors      |

## 5. Modelo de precio (machine learning)
Gradient boosting (`HistGradientBoostingRegressor`) sobre marca, modelo, combustible, caja, carrocería,
antigüedad y kilometraje, con objetivo `log(precio)`. Validación cruzada de 5 particiones:

| Métrica | Valor |
|---|---|
| Error medio (todos los autos) | **18.5%** (USD 3,180) |
| Error en autos con comparables — modelo | **11.5%** |
| Error en autos con comparables — precio justo de Vidriera | 10.2% |
| Autos que el método de comparables puede tasar | 48% |
| Error del modelo en autos **sin** comparables | 24.7% |

El modelo **iguala** al método de comparables donde éste funciona y además **tasa el 100% del stock**,
incluidos los modelos raros que no tienen suficientes autos parecidos.

![](predictions.png)

**Qué pesa más en el precio** (caída del R² al desordenar cada variable):

|              |   importancia_pct |
|:-------------|------------------:|
| age          |              50.7 |
| brand        |              28.6 |
| model        |               6.6 |
| mileage_km   |               5.6 |
| transmission |               3.8 |
| fuel         |               3.1 |
| body_type    |               1.6 |

**Candidatos a revisar**: autos del set de test publicados más por debajo de lo que espera el modelo
(una señal para mirar de cerca, no una garantía: el aviso puede tener detalles que los datos no capturan).

| brand      | model    |   year |   mileage_km |   price |   predicted |   discount_pct |
|:-----------|:---------|-------:|-------------:|--------:|------------:|---------------:|
| Fiat       | Fiorino  |   2020 |       299703 |    6990 |       14715 |           52.5 |
| Volkswagen | Suran    |   2014 |       208555 |    8990 |       15656 |           42.6 |
| Honda      | Fit      |   2012 |       145665 |    7900 |       12130 |           34.9 |
| Jeep       | Renegade |   2021 |        41747 |   16990 |       24740 |           31.3 |
| Nissan     | Sentra   |   1998 |       361677 |    6900 |       10012 |           31.1 |
| Fiat       | Strada   |   2020 |       101166 |   11990 |       16978 |           29.4 |
| Volkswagen | Nivus    |   2023 |        64320 |   19800 |       27033 |           26.8 |
| Chevrolet  | Sail     |   2014 |       118078 |    6990 |        9494 |           26.4 |
| Geely      | Gx3      |   2023 |        97269 |   12900 |       17305 |           25.5 |
| Volkswagen | Up       |   2020 |       102223 |   10900 |       14546 |           25.1 |

## 6. Cómo pone precio cada automotora
Negativo = más barata que autos comparables.
![](dealers.png)

| source_name                |   listings |   median_vs_fair_pct |   share_above_fair |
|:---------------------------|-----------:|---------------------:|-------------------:|
| Autoventas                 |         13 |               -10.3  |               23.1 |
| Motorlider                 |         24 |               -10.25 |                0   |
| Gonzalo Ruiz Automóviles   |         13 |                -9.4  |                7.7 |
| Grupo Fiancar              |         56 |                -7.2  |                8.9 |
| Mariño Sport               |         22 |                -5.6  |               13.6 |
| Shopping de Autos          |         69 |                -5    |               14.5 |
| Amaya Motors               |         19 |                -0.9  |               47.4 |
| Car One                    |         76 |                -0.5  |               21.1 |
| Usados Fidocar             |         49 |                -0.1  |               26.5 |
| Carper Usados              |        242 |                 0    |               26.4 |
| Drivers                    |         13 |                 0    |               38.5 |
| Julio Automóviles          |         55 |                 6.9  |               52.7 |
| Nicolás Tejera Automóviles |        110 |                12.05 |               66.4 |

## 7. ¿Los autos caros tardan más en venderse?
| bucket    |   listings |   median_days |   share_with_price_cut |
|:----------|-----------:|--------------:|-----------------------:|
| <-10%     |        144 |            67 |                   45.8 |
| -10 a -2% |        201 |            69 |                   38.3 |
| ±2%       |        133 |            69 |                   42.9 |
| +2 a +10% |        158 |            69 |                   33.5 |
| >+10%     |        160 |            69 |                   11.2 |

> Vidriera registra datos desde el 07/10/2026: esta tabla gana sentido
> a medida que se acumulan semanas de historia (días publicados y rebajas de precio).

## 8. Evolución del mercado
Stock, precio mediano y % de eléctricos e híbridos en cada foto semanal.

| snapshot_date       |   listings |   median_price |   electric_pct |   hybrid_pct |
|:--------------------|-----------:|---------------:|---------------:|-------------:|
| 2026-10-09 00:00:00 |       2605 |          12990 |              1 |            1 |
| 2026-10-19 00:00:00 |       2514 |          12990 |              1 |            2 |
| 2026-11-23 00:00:00 |       1751 |          12900 |              0 |            1 |
| 2026-12-01 00:00:00 |       1734 |          12990 |              1 |            2 |
| 2026-12-15 00:00:00 |       1668 |          12700 |              1 |            2 |
