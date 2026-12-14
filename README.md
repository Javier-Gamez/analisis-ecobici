# 🚲 Análisis de viajes de Ecobici (CDMX, 2025)

Análisis exploratorio de los viajes en Ecobici para entender quién usa las bicicletas, cuándo y desde dónde. Uso datos de tres meses de 2025 (enero, julio y noviembre), que suman más de 5 millones de viajes.

> **Estado:** en desarrollo. Ya están unidos los datasets y va en la limpieza de datos.

## ❓ Preguntas de negocio

1. **¿Quiénes usan las bicicletas?** ¿Personas mayores o jóvenes? ¿Más hombres o más mujeres?
2. **¿Cuándo hay más demanda?**
3. **¿Qué estaciones son las más usadas?**

## 🔧 Proceso

- [x] **Exploración:** verificar que los tres datasets tengan las mismas columnas.
- [x] **Concatenación:** como coinciden, los uní en uno solo.
- [ ] **Limpieza:** revisar valores nulos, faltantes o erróneos.
- [ ] **Análisis:** responder las preguntas de negocio.

## 📊 Datos

Los datos vienen del histórico de viajes de [Datos Abiertos de Ecobici](https://ecobici.cdmx.gob.mx/datos-abiertos/). No están incluidos en el repositorio por su tamaño (cerca de 100 MB por mes).

| Columna | Descripción |
| --- | --- |
| `Genero_Usuario` | Género de la persona usuaria |
| `Edad_Usuario` | Edad |
| `Bici` | Identificador de la bicicleta |
| `Ciclo_Estacion_Retiro` | Estación donde se tomó la bicicleta |
| `Fecha_Retiro`, `Hora_Retiro` | Cuándo se tomó |
| `Ciclo_EstacionArribo` | Estación donde se devolvió |
| `Fecha_Arribo`, `Hora_Arribo` | Cuándo se devolvió |

## ▶️ Cómo ejecutarlo

1. Clona el repositorio:

   ```bash
   git clone https://github.com/Javier-Gamez/analisis-ecobici.git
   cd analisis-ecobici
   ```

2. Instala las dependencias:

   ```bash
   pip install pandas numpy jupyter
   ```

3. Descarga los CSV de enero, julio y noviembre de 2025 y guárdalos en `data/raw/` como `2025-01.csv`, `2025-07.csv` y `2025-11.csv`.

4. Abre `notebook/raw_data.ipynb`. Antes de ejecutarlo, cambia las rutas de los archivos por las de tu computadora.

## 📁 Estructura

```
analisis-ecobici/
├── data/raw/              # CSV originales (no incluidos)
├── notebook/
│   └── raw_data.ipynb     # Exploración, unión y limpieza
└── README.md
```
