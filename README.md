# Simulador de Gasto Diario

Gestor de gastos por consola en Python, repartido en seis módulos. Calcula totales por día,
semana y mes, y persiste los registros en JSON entre ejecuciones.

`Python` · `JSON` · `tabulate`

---

## El problema

Sin un registro estructurado de gastos es imposible saber en qué se va el dinero: los apuntes
sueltos no se pueden sumar por periodo, filtrar ni convertir en un reporte.

## La solución

Una aplicación de consola donde cada módulo hace una sola cosa. Registra el gasto, lo lista,
agrega los totales por periodo y saca el reporte en tablas con `tabulate`, validando la entrada
en cada paso.

```python
from gastos_calculo import total_gastos
from gastos_registro import registrar_Nuevo_Gasto
from gastos_reporte import reporte
from gastos_listado import Listar_gastos
from gastos_data import cargar_gastos

def menu_principal():
    cargar_gastos()
    while True:
        ...
```

## Estructura

```
menu.py             → punto de entrada y bucle del menú
gastos_registro.py  → alta de gastos con validación
gastos_listado.py   → listado en tabla
gastos_calculo.py   → totales diarios, semanales y mensuales
gastos_reporte.py   → reporte agregado
gastos_data.py      → carga y guardado en JSON
gastos.json         → los datos
```

## Cómo ejecutarlo

Necesita Python 3 y una única dependencia:

```bash
git clone https://github.com/Eidan210/Moneda.git
cd Moneda
pip install tabulate
python menu.py
```

## Lo que demuestra

Separación de responsabilidades llevada a seis archivos, agregación de datos por periodo y uso
del guard `if __name__ == "__main__"` para que cada módulo se pueda importar sin ejecutar su
menú.

---

Parte de mi portafolio → **[eidan210.github.io/portafolio-junior](https://eidan210.github.io/portafolio-junior/)**
