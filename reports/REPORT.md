# Vidriera Insights — 01/12/2026

Análisis de **1,734 autos usados activos** (USD) de **20 automotoras** uruguayas,
a partir de los datos públicos de [Vidriera](https://vidriera-uy.vercel.app).

## 1. Marcas con más stock
![](brands.png)

| brand         |   listings |   median_price |   median_year |   median_km |
|:--------------|-----------:|---------------:|--------------:|------------:|
| Chevrolet     |        446 |          13490 |          2020 |       72484 |
| Renault       |        169 |          10490 |          2019 |       94915 |
| Nissan        |        124 |          13900 |          2018 |       94426 |
| Volkswagen    |        119 |          12900 |          2018 |      114000 |
| Fiat          |        107 |           9900 |          2018 |      110290 |
| Hyundai       |        102 |          14995 |          2020 |       97670 |
| Peugeot       |         95 |          11900 |          2017 |       96648 |
| Citroën       |         69 |          11990 |          2020 |       79514 |
| Suzuki        |         69 |          10590 |          2019 |       85033 |
| Ford          |         61 |          11590 |          2017 |      119886 |
| Gwm           |         32 |          12740 |          2019 |       94672 |
| Mercedes-Benz |         31 |          24000 |          2013 |      132500 |

## 2. Depreciación

### Curva general
Mediana del precio publicado según la antigüedad, como % de la mediana de los autos de **0–1 año que hoy
están en el stock usado** (no del precio de lista 0 km). Mezcla modelos distintos: los autos nuevos del
stock son más SUVs y marcas chinas que los viejos, así que la curva **exagera** la caída. Para comparar
autos de verdad, ver las tablas por modelo.

![](depreciation.png)

|   age |   listings |   median_price |   value_kept_pct |
|------:|-----------:|---------------:|-----------------:|
|     0 |         27 |          22990 |            109.5 |
|     1 |         72 |          18990 |             90.5 |
|     2 |        129 |          16900 |             80.5 |
|     3 |        150 |          16495 |             78.6 |
|     4 |        144 |          15495 |             73.8 |
|     5 |        103 |          15990 |             76.2 |
|     6 |        120 |          13900 |             66.2 |
|     7 |        118 |          12490 |             59.5 |
|     8 |        169 |          11900 |             56.7 |
|     9 |         93 |          11490 |             54.7 |
|    10 |         68 |          10990 |             52.4 |
|    11 |         82 |           9945 |             47.4 |
|    12 |         73 |           9990 |             47.6 |
|    13 |         70 |          10500 |             50   |
|    14 |         61 |           9890 |             47.1 |
|    15 |         60 |           9195 |             43.8 |

### Por modelo, separando edad y kilometraje
Dos regresiones log-lineales por modelo (autos de hasta 12 años, modelos con ≥20 publicaciones):

- `total_yearly_loss_pct`: `log(precio) ~ antigüedad`. La pérdida anual que ve un comprador, que mezcla
  envejecer y sumar kilómetros.
- `yearly_loss_pct`: `log(precio) ~ antigüedad + km`. La pérdida **solo por edad**, a igual kilometraje.
- `loss_per_10k_km_pct`: en la misma regresión, la pérdida por cada **10.000 km** extra a igual edad.

Un valor bajo significa que el modelo **retiene mejor su valor**. Muestras chicas dan coeficientes ruidosos
(un valor negativo en km indica justamente eso).

![](models.png)

| brand      | model    |   listings |   median_price |   yearly_loss_pct |   loss_per_10k_km_pct |   total_yearly_loss_pct |
|:-----------|:---------|-----------:|---------------:|------------------:|----------------------:|------------------------:|
| Citroën    | C3       |         30 |          12850 |               0.7 |                   3.7 |                     3.2 |
| Hyundai    | Hb20     |         27 |          14390 |               1.6 |                   3   |                     4.5 |
| Renault    | Kwid     |         31 |           9990 |               2   |                   0.2 |                     2   |
| Chevrolet  | Onix     |        160 |          13990 |               2.1 |                   2.2 |                     3.9 |
| Chevrolet  | Prisma   |         27 |          10990 |               2.5 |                   1.2 |                     3.7 |
| Nissan     | Kicks    |         21 |          17990 |               3.1 |                   3.4 |                     4.8 |
| Chevrolet  | Joy      |         53 |          11590 |               3.7 |                   1.3 |                     4.6 |
| Peugeot    | 208      |         29 |          13390 |               4.2 |                   1.2 |                     4.6 |
| Chevrolet  | Tracker  |         40 |          18390 |               5.5 |                   1.2 |                     6.5 |
| Peugeot    | 2008     |         21 |          13890 |               6.2 |                  -0.6 |                     5.7 |
| Nissan     | Versa    |         26 |          13350 |               6.9 |                   0.1 |                     6.5 |
| Renault    | Logan    |         22 |           9900 |             nan   |                 nan   |                     2.3 |
| Renault    | Sandero  |         22 |           9895 |             nan   |                 nan   |                     2.9 |
| Ford       | Ecosport |         22 |          12245 |             nan   |                 nan   |                     3.4 |
| Volkswagen | Gol      |         22 |          12750 |             nan   |                 nan   |                     4.1 |
| Fiat       | Strada   |         20 |          15995 |             nan   |                 nan   |                     5.3 |
| Suzuki     | Celerio  |         20 |          10540 |             nan   |                 nan   |                     5.4 |
| Renault    | Oroch    |         22 |          15050 |             nan   |                 nan   |                     6   |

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
| Suzuki    | Alto    |              11 | 2019–2023       |               5   |         nan   |          84.1 |          83.3 |                  94.9 |
| Fiat      | Strada  |              15 | 2020–2026       |               3   |          89.2 |          83.2 |          77.6 |                  96.2 |
| Suzuki    | Celerio |              13 | 2019–2026       |               6   |          79.2 |          79.8 |          80.3 |                  86.5 |
| Renault   | Oroch   |              16 | 2019–2026       |               4.5 |          82.2 |          74.3 |          67.3 |                  82.5 |
| Chevrolet | Onix    |             141 | 2019–2025       |               3   |          67.4 |          70.1 |          72.9 |                  84.5 |
| Renault   | Kwid    |              25 | 2019–2026       |               5   |          68.2 |          70   |          71.7 |                  75.8 |
| Hyundai   | Hb20    |              26 | 2019–2026       |               4   |          72   |          68.3 |          64.9 |                  93.8 |
| Chevrolet | Tracker |              29 | 2019–2026       |               4   |          71.2 |          67.4 |          63.9 |                  74.1 |
| Nissan    | Versa   |              16 | 2019–2025       |               4   |          67.1 |          67.2 |          67.3 |                  78.4 |
| Chevrolet | Cruze   |              11 | 2019–2023       |               3   |         nan   |          65.6 |          59.8 |                  65.6 |
| Renault   | Sandero |              13 | 2019–2023       |               5   |         nan   |          64.7 |          65.3 |                  66.9 |
| Nissan    | Kicks   |              20 | 2019–2025       |               4   |          69.6 |          63.7 |          58.4 |                  68.8 |
| Chevrolet | S10     |              10 | 2021–2026       |               1   |          64.6 |          63   |          61.5 |                  76.8 |
| Peugeot   | 208     |              20 | 2019–2025       |               3   |          70.1 |          61.3 |          53.6 |                  72.4 |
| Citroën   | C3      |              22 | 2020–2025       |               2   |          83.1 |          60.2 |          43.5 |                  68.4 |
| Peugeot   | 2008    |              12 | 2019–2024       |               4   |          64.4 |          53.6 |          44.6 |                  73.4 |


## 3. Kilometraje
A igual marca, modelo y año, cada **10.000 km extra** cambian el precio en **USD -169**.

## 4. Combustible y caja
El combustible se completa desde el título cuando el aviso no lo indica (por ejemplo "EV", "Híbrido",
"Seagull"), porque cerca de un cuarto de los avisos no lo cargan.

| fuel      |   listings |   median_price |   median_age |
|:----------|-----------:|---------------:|-------------:|
| Híbrido   |         27 |          38900 |          3   |
| Diésel    |         64 |          28695 |          8   |
| Eléctrico |         12 |          25440 |          1.5 |
| Nafta     |        901 |          12900 |          7   |

| transmission   |   listings |   median_price |   median_age |
|:---------------|-----------:|---------------:|-------------:|
| Automática     |        222 |          18945 |            6 |
| Manual         |        357 |          10900 |            8 |

### Eléctricos e híbridos
| fuel      |   listings |   share_pct |   median_price |   median_year | top_brands                                          |
|:----------|-----------:|------------:|---------------:|--------------:|:----------------------------------------------------|
| Eléctrico |         12 |        0.69 |          25440 |        2024.5 | Byd (5), Volvo (1), Dongfeng (1), Volkswagen (1)    |
| Híbrido   |         27 |        1.56 |          38900 |        2023   | Hyundai (9), Bmw (3), Mercedes-Benz (3), Suzuki (2) |

Los eléctricos usados son casi todos de **2024–2026**: el mercado de eléctricos de segunda mano en Uruguay
recién empieza. Con tan pocos autos no tiene sentido estimar su depreciación todavía; la sección 8 sigue
cómo crece su participación semana a semana.

| brand      | model   |   year |   mileage_km |   price | source_name       |
|:-----------|:--------|-------:|-------------:|--------:|:------------------|
| Byd        | Seagull |   2024 |        95000 |   17690 | Amaya Motors      |
| Byd        | E2      |   2021 |        41328 |   17990 | Califano          |
| Byd        | Yuan    |   2025 |        81855 |   22900 | Shopping de Autos |
| Byd        | E2      |   2024 |        27440 |   22990 | Motorlider        |
| Byd        | Yuan    |   2025 |        32860 |   24500 | Car One           |
| Dongfeng   | Mage    |   2026 |          nan |   24890 | Usados Fidocar    |
| Omoda      | 5       |   2026 |        35038 |   25990 | Car One           |
| Chery      | Eq7     |   2025 |        52000 |   27990 | Renato Conti      |
| Lynk & Co  | Lynk    |   2026 |        11882 |   33900 | Grupo Fiancar     |
| Bmw        | Ix3     |   2023 |        44332 |   43900 | Grupo Fiancar     |
| Volkswagen | Id. 4   |   2024 |         2800 |   44900 | Renato Conti      |
| Volvo      | C40     |   2022 |        35500 |   52990 | Amaya Motors      |

## 5. Modelo de precio (machine learning)
Gradient boosting (`HistGradientBoostingRegressor`) sobre marca, modelo, combustible, caja, carrocería,
antigüedad y kilometraje, con objetivo `log(precio)`. Validación cruzada de 5 particiones:

| Métrica | Valor |
|---|---|
| Error medio (todos los autos) | **18.2%** (USD 3,178) |
| Error en autos con comparables — modelo | **12.0%** |
| Error en autos con comparables — precio justo de Vidriera | 10.1% |
| Autos que el método de comparables puede tasar | 49% |
| Error del modelo en autos **sin** comparables | 20.9% |

El modelo **iguala** al método de comparables donde éste funciona y además **tasa el 100% del stock**,
incluidos los modelos raros que no tienen suficientes autos parecidos.

![](predictions.png)

**Qué pesa más en el precio** (caída del R² al desordenar cada variable):

|              |   importancia_pct |
|:-------------|------------------:|
| age          |              51.5 |
| brand        |              23.4 |
| model        |              12.2 |
| fuel         |               5   |
| mileage_km   |               4.6 |
| transmission |               2.8 |
| body_type    |               0.4 |

**Candidatos a revisar**: autos del set de test publicados más por debajo de lo que espera el modelo
(una señal para mirar de cerca, no una garantía: el aviso puede tener detalles que los datos no capturan).

| brand      | model   |   year |   mileage_km |   price |   predicted |   discount_pct |
|:-----------|:--------|-------:|-------------:|--------:|------------:|---------------:|
| Honda      | Fit     |   2012 |       145665 |    7900 |       14390 |           45.1 |
| Nissan     | Sentra  |   2010 |       240000 |    5990 |        9005 |           33.5 |
| Volkswagen | Gol     |   2022 |        95169 |   12990 |       18871 |           31.2 |
| Peugeot    | 2008    |   2017 |       141818 |    9900 |       14036 |           29.5 |
| Volkswagen | Polo    |   2025 |        51400 |   19900 |       27799 |           28.4 |
| Peugeot    | 301     |   2018 |       157000 |    9500 |       12895 |           26.3 |
| Renault    | Duster  |   2017 |       172812 |    9490 |       12583 |           24.6 |
| Chevrolet  | Captiva |   2011 |       190053 |    6990 |        9173 |           23.8 |
| Renault    | Stepway |   2020 |       158192 |    9900 |       12950 |           23.6 |
| Nissan     | Versa   |   2012 |       157000 |    8900 |       11497 |           22.6 |

## 6. Cómo pone precio cada automotora
Negativo = más barata que autos comparables.
![](dealers.png)

| source_name                |   listings |   median_vs_fair_pct |   share_above_fair |
|:---------------------------|-----------:|---------------------:|-------------------:|
| Gonzalo Ruiz Automóviles   |         14 |                -9.25 |                7.1 |
| Motorlider                 |         36 |                -8.85 |                5.6 |
| Autoventas                 |         11 |                -7.3  |                9.1 |
| Califano                   |         14 |                -7    |                7.1 |
| Shopping de Autos          |         81 |                -6.7  |                9.9 |
| Mariño Sport               |         20 |                -5    |               15   |
| Grupo Fiancar              |         52 |                -2.6  |               17.3 |
| Carper Usados              |        252 |                 0    |               31.7 |
| Car One                    |         89 |                 0    |               21.3 |
| Usados Fidocar             |         50 |                 0    |               34   |
| Drivers                    |         13 |                 2.2  |               30.8 |
| Julio Automóviles          |         53 |                 5.1  |               50.9 |
| Amaya Motors               |         21 |                 5.2  |               52.4 |
| Nicolás Tejera Automóviles |        113 |                10.2  |               63.7 |

## 7. ¿Los autos caros tardan más en venderse?
| bucket    |   listings |   median_days |   share_with_price_cut |
|:----------|-----------:|--------------:|-----------------------:|
| <-10%     |        157 |            53 |                   31.2 |
| -10 a -2% |        202 |            55 |                   23.8 |
| ±2%       |        165 |            55 |                   29.7 |
| +2 a +10% |        164 |            55 |                   18.3 |
| >+10%     |        167 |            55 |                    8.4 |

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
