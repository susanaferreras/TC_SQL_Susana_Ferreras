# 🎯 Práctica Obligatoria — SQL y Bases de Datos


## 🧩 Las dos prácticas a entregar

| # | Práctica | Herramienta | Qué se entrega |
|---|----------|-------------|----------------|
| 1 | [Parte I — SQL Murder Mystery] | SQLite (`Parte_1_sql_murder_mistery/data/sql-murder-mystery.db`) y Jupyter | Un notebook con la investigación |
| 2 | [Parte II — Modelo de base de datos] | Google BigQuery, Python y Git | Un repositorio con diagrama ER, notebooks y documentación |

### Parte I — SQL Murder Mystery

Un asesinato ocurrió el 15 de enero de 2018 en *SQL City* y hay que resolverlo con queries SQL, partiendo del informe de la escena del crimen. El juego original es de Joon Park y Cathy He ([mystery.knightlab.com](http://mystery.knightlab.com)).

1. Resuelto el caso en la web, da como resultado:
    - Asesino: (67318) - Jeremy Bowers
    - Cerebro: (99716) - Miranda Priestly
    
2. Notebook [`Parte_1_sql_murder_mistery/investigacion.ipynb`](./Parte_1_sql_murder_mistery/investigacion.ipynb) 
    - (PASO - I) === Solución WEB === (puntos 1..8): histórico de consultas utilizadas (y sus resultado) para llegar a la solución 
    - (PASO - II) === Solución PYTHON === (puntos ): ejecuta las mismas queries que en la web sobre la base de datos local [`Parte_1_sql_murder_mistery/data/sql-murder-mystery.db`](./Parte_1_sql_murder_mistery/data/sql-murder-mystery.db) y llega a la misma resolución.
3. Notebook subido al repositorio, dentro de `Parte_1_sql_murder_mistery//`.


### Parte II — Diseño e implementación de una base de datos

Tenéis que diseñar desde cero la base de datos de un **e-commerce de electrónica y accesorios tecnológicos** (elegid vosotros el nombre de la empresa), normalizada hasta **3NF**, e implementarla en **Google BigQuery**.

**Entidades mínimas:** `customers`, `categories`, `products`, `orders`, `order_items`, `payments` y `reviews`. Los campos, los tipos de dato y las relaciones los decidís vosotros, y tenéis que justificar el diseño.

**Qué hay que construir:**

1. **Diagrama ER** (PNG o PDF) con tablas, campos, tipos, PKs, FKs y cardinalidades, en `Parte_2_modelo_bigquery/docs/er_diagram.png`.
2. **Implementación en BigQuery:** dataset y tablas con sus esquemas, creadas en el orden correcto según las dependencias entre claves.
3. **Datos sintéticos con Faker**, como mínimo: 500 clientes, 70 productos, 2000 pedidos, unas 4500 líneas de pedido, un pago por pedido y valoraciones para ~35% de los productos entregados. Tienen que tener sentido de negocio.
4. **Carga en BigQuery** desde DataFrames, con gestión de errores y validación de la carga.
5. **Al menos 5 queries analíticas** que demuestren que el modelo funciona (ingresos por mes, productos más vendidos, clientes por país, tiempo medio de entrega…).
6. **Justificación de 1NF, 2NF y 3NF** en el notebook o en `Parte_2_modelo_bigquery/docs/normalizacion.md`.

**Estructura de repositorio:**

```
tc-sql-tu_equipo/
├── parte_1_sql_murder_mystery/
│   ├── data/
│   │   ├── sql-murder-mystery.db
│   └── investigacion.ipynb
├── parte_2_modelo_bigquery/
│   ├── data/
│   ├── docs/
│   │   ├── er_diagram.png
│   │   └── normalizacion.md  (opcional)
│   └── notebooks/
│       ├── 01_setup_bigquery.ipynb
│       ├── 02_generate_data.ipynb
│       └── 03_queries_verification.ipynb
├── .env.example
├── .gitignore
├── README.md
└── requirements.txt
```

**Opcional (bonus):** un script `seed.py` por línea de comandos que regenere toda la base de datos con parámetros.

## ⚙️ Setup de la Parte II

1. Crear un proyecto en Google Cloud, activar la API de BigQuery y crear un *Service Account* con rol `BigQuery Admin` y su clave JSON.
2. Guardar la clave en `credentials/` y copiar [`.env.example`](./.env.example) como `.env` con vuestros valores.
3. Crear y activar un entorno virtual e instalar las dependencias de [`requirements.txt`](./requirements.txt):

```bash
python -m venv venv
source venv/bin/activate        # Mac/Linux
venv\Scripts\activate           # Windows
pip install -r requirements.txt
```

## 📤 Entrega

Entregad el enlace al repositorio de GitHub, que debe ser accesible (público o compartido). Debe contener:

- El notebook de la Parte I.
- El diagrama ER, los notebooks ejecutables de la Parte II y la documentación del modelo.
- `README.md` con las instrucciones de setup, `requirements.txt` actualizado, `.env.example` y `.gitignore`.
- Un historial de commits descriptivo, con formato Conventional Commits (`feat:`, `fix:`, `docs:`).
