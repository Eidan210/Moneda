<div align="center">

<a href="https://eidan210.github.io/portafolio-junior/">
  <img src="docs/assets/banner.svg" alt="Moneda" width="100%"/>
</a>

<br/>

![Python](https://img.shields.io/badge/Python-3-306998?style=for-the-badge&logo=python&logoColor=white)
![JSON](https://img.shields.io/badge/persistencia-JSON-306998?style=for-the-badge&logo=json&logoColor=white)
![tabulate](https://img.shields.io/badge/tabulate-tablas_en_consola-306998?style=for-the-badge)

**Gestor de gastos por consola en Python.**<br/>
Convierte todo a pesos y genera reportes diarios, semanales o mensuales.

[El problema](#el-problema) ·
[Tecnologías](#tecnologías) ·
[Funciones clave](#funciones-clave) ·
[Evidencias](#evidencias) ·
[Instalación y uso](#instalación-y-uso) ·
[Aprendizajes](#aprendizajes)

</div>

---

## Sobre el proyecto

Gestor de gastos por consola en **Python**. Registra gastos en pesos colombianos, dólares o euros y los convierte a **COP**. Después los lista con filtros, calcula totales por día o por rango de fechas y genera reportes diarios, semanales o mensuales, en la terminal o en **JSON**.

![Listado de gastos en la consola](docs/consola.webp)

<img src="docs/assets/flow.svg" alt="Registrar, convertir a COP, guardar y reportar" width="100%"/>

## El problema

Sin un registro estructurado de gastos es imposible saber en qué se va el dinero: los apuntes sueltos no se pueden sumar por periodo, filtrar por categoría ni convertir en un reporte. Además, si se gasta en otras monedas, hace falta llevarlo todo a una moneda base para poder comparar.

## Tecnologías

| Tecnología | Para qué se usa |
| :--- | :--- |
| **Python 3** | Menús, validación, conversión de moneda, filtros y agregación por periodo. |
| **JSON** (`json`, `os`) | Persistencia de gastos en `gastos.json` y reportes en `reporte_diario.json`, `reporte_semanal.json` y `reporte_mensual.json`. |
| **datetime** | Fecha automática del gasto (`YYYY-MM-DD`). |
| **tabulate** | Tablas con formato `fancy_grid` en la terminal. |

## Funciones clave

<img src="docs/assets/features.svg" alt="Registro, conversión, reportes y manejo de errores" width="100%"/>

<details>
<summary><b>Ver todas las funciones</b></summary>

- **Registro de gastos** con monto, moneda (COP, USD o EUR), categoría, descripción opcional y fecha del día. Cada gasto se guarda al instante en `gastos.json`.
- **Conversión a COP** con tasas fijas: USD × 3.800 y EUR × 4.000. Se conservan el monto original y el convertido.
- **Listado** de todos los gastos, filtrado por categoría o por rango de fechas.
- **Totales** por día o por rango de fechas (semana o mes).
- **Reportes** diario, semanal o mensual: se muestran en tabla o se añaden a un archivo JSON con el detalle y el total.
- **Recuperación de errores:** entradas no numéricas no rompen el menú y un JSON corrupto se reinicia en vez de fallar.

</details>

## Evidencias

Total diario calculado con los datos de ejemplo (200 USD + 100 USD = 1.140.000 COP):

```text
Que Opcion Desea Usar: 1
Ingrese la fecha que desea para mostrar los gastos de esa fecha: Formato YYYY-MM-DD: 2026-03-27

╒════════════╤══════════════════════════════╕
│   Fecha    │  Total Gastos Diarios (COP)  │
╞════════════╪══════════════════════════════╡
│ 2026-03-27 │           1140000            │
╘════════════╧══════════════════════════════╛
```

Ejemplo de reporte diario guardado en JSON ([`reporte_diario.json`](reporte_diario.json)):

```json
{
  "fecha_reporte": "2026-03-27",
  "gastos_detallados": [
    { "Moneda": "USD", "monto original": 200, "monto Transformado a COP": 760000, "categoria": "Comida", "descripcion": "N/A", "fecha": "2026-03-27" },
    { "Moneda": "USD", "monto original": 100, "monto Transformado a COP": 380000, "categoria": "Transporte", "descripcion": "N/A", "fecha": "2026-03-27" }
  ],
  "total_gastado": 1140000
}
```

### Arquitectura de módulos

```mermaid
flowchart LR
    M["menu.py<br/>menú principal"] --> R["gastos_registro.py<br/>alta + conversión a COP"]
    M --> L["gastos_listado.py<br/>todos / categoría / fechas"]
    M --> C["gastos_calculo.py<br/>totales por periodo"]
    M --> P["gastos_reporte.py<br/>reportes en tabla o JSON"]
    R & L & C & P --> D["gastos_data.py<br/>lista Gastos + cargar/guardar"]
    D <--> J[("gastos.json")]
    P --> RJ[("reporte_*.json")]
```

## Instalación y uso

Requiere Python 3 y la librería `tabulate`:

```bash
git clone https://github.com/Eidan210/Moneda.git
cd Moneda
pip install tabulate
python menu.py
```

```text
Moneda/
├── menu.py             # Punto de entrada (también proyecto_python.py)
├── gastos_registro.py  # Registro y conversión de moneda
├── gastos_listado.py   # Listado con filtros
├── gastos_calculo.py   # Totales por día o rango de fechas
├── gastos_reporte.py   # Reportes en tabla o JSON
├── gastos_data.py      # Carga y guardado en gastos.json
└── gastos.json         # Gastos de ejemplo
```

## Aprendizajes

- **Separar responsabilidades** en seis módulos, con una única fuente de datos (`gastos_data.py`) compartida por el resto.
- **Agregar datos por periodo** filtrando por fecha exacta o por rango, aprovechando que las fechas ISO `YYYY-MM-DD` se comparan bien como texto.
- **Normalizar valores** (moneda base COP) sin perder el dato original.
- **Persistir y anexar reportes** en JSON, cubriendo archivos inexistentes o corruptos.
- **Usar el guard `if __name__ == "__main__"`** para que el menú no se ejecute al importar el módulo.

<div align="center">
<br/>
<sub>Desarrollado por <b>Eidan Alexander Carreño</b> (<a href="https://github.com/Eidan210">@Eidan210</a>) · Campuslands · <a href="https://eidan210.github.io/portafolio-junior/">Ver mi portafolio</a></sub>
</div>
