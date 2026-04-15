# Parcial Final - Corte 2 (50%)
## Cafetería U. Sabana - Fase de Analítica
**Universidad de La Sabana - EICEA | Programación y Decisiones 2026-1**
**Profesor:** Diego Mauricio Zuluaga Rodríguez

---

## Descripción
Proyecto de limpieza, normalización y migración de datos de la Cafetería U. Sabana. Se procesan datos sucios en CSV, se aplican técnicas de normalización (1NF, 2NF, 3NF) con Pandas, se migran a SQLite y se ejecutan operaciones CRUD.

---

## Estructura del Repositorio

```
├── parcial_2_cafeteria.ipynb          # Notebook principal con todo el código
├── parcial_2_productos_sucios.csv     # Datos originales sucios - Productos
├── parcial_2_clientes_sucios.csv      # Datos originales sucios - Clientes
├── parcial_2_proveedores_sucios.csv   # Datos originales sucios - Proveedores
├── parcial_2_productos_limpios.csv    # Datos limpios y normalizados - Productos
├── parcial_2_clientes_limpios.csv     # Datos limpios y normalizados - Clientes
├── parcial_2_proveedores_limpios.csv  # Datos limpios y normalizados - Proveedores
├── parcial_2_cafeteria.db             # Base de datos SQLite con las 4 tablas
└── README.md                          # Este archivo
```

---

## Paso a Paso

### FASE 1 — Extracción y Creación de CSV Sucios
Se generaron 3 archivos CSV con datos intencionalmente sucios:
- **Productos:** precios con símbolo `$`, valores nulos en nombre/categoría/stock, columna derivada `ganancia`.
- **Clientes:** columna combinada `cliente_info` (nombre + tipo en un solo campo, viola **1NF**), nulos en teléfono/email, columna derivada `edad`.
- **Proveedores:** columna combinada `contacto_info`, textos en mayúsculas, nulos en teléfono/email.

### FASE 2 — Limpieza y Normalización (Pandas)

#### Manejo de Nulos
- Nulos en texto → `fillna('Sin Nombre')`, `fillna('No Registra')`, etc.
- Nulos en `stock` → `fillna(0)`
- Nulos en `precio` → reemplazados con la **media** de los precios existentes

#### Estandarización
- Precios limpiados con función `limpiar_precio()`: elimina `$`, `.` de miles → convierte a `float`
- Todos los campos de texto → `.str.title()` (formato Título)

#### Normalización
| Forma Normal | Acción Aplicada |
|---|---|
| **1NF** | Separación de `cliente_info` → `nombre` + `tipo_cliente` |
| **1NF** | Separación de `contacto_info` → `nombre_contacto` + `telefono_contacto` |
| **3NF** | Eliminación de `ganancia` (columna derivada: `precio - costo_unitario`) |
| **3NF** | Eliminación de `edad` (columna derivada de `fecha_nacimiento`) |

### FASE 3 — Migración a SQLite
- Conexión a `parcial_2_cafeteria.db`
- Tablas creadas con `PRIMARY KEY` explícita mediante SQL puro
- Datos migrados con `df.to_sql(..., if_exists='append')`
- Tablas creadas: `proveedores`, `productos`, `clientes`

### FASE 4 — Arquitectura SQL y CRUD

#### Tabla `ventas` creada con:
- `id_venta` → `INTEGER PRIMARY KEY AUTOINCREMENT`
- `id_cliente` → `FOREIGN KEY → clientes(id_cliente)`
- `id_producto` → `FOREIGN KEY → productos(id_producto)`
- `id_proveedor` → `FOREIGN KEY → proveedores(id_proveedor)`

#### Operaciones CRUD ejecutadas:
| Operación | Descripción |
|---|---|
| **CREATE** | `INSERT INTO ventas` → 5 registros insertados |
| **READ** | `SELECT` con 3 `INNER JOIN` (clientes + productos + proveedores) |
| **UPDATE** | Actualización de `cantidad` y `total_venta` donde `id_venta = 1` |
| **DELETE** | Eliminación del registro con `id_venta = 3` |

---

## Tecnologías Usadas
- Python 3.11
- Pandas
- NumPy
- SQLite3

---

## Base de Datos — Diagrama de Tablas

```
proveedores          productos              clientes
────────────         ─────────────          ──────────────
id_proveedor (PK)    id_producto (PK)       id_cliente (PK)
nombre               nombre                 nombre
nombre_contacto      precio                 tipo_cliente
telefono_contacto    categoria              telefono
ciudad               stock                  email
telefono             id_proveedor (FK)      fecha_nacimiento
email                costo_unitario
nit
                         ventas
                     ─────────────────
                     id_venta (PK, AI)
                     id_cliente   (FK)
                     id_producto  (FK)
                     id_proveedor (FK)
                     cantidad
                     total_venta
                     fecha_venta
```
