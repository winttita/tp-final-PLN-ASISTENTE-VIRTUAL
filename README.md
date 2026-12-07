# PLN · Trabajo Práctico Final · Asistente virtual TUIA Hogar

Procesamiento del Lenguaje Natural, Tecnicatura Universitaria en Inteligencia Artificial (FCEIA, UNR). Segundo cuatrimestre 2026.

| Alumno | Legajo |
|---|---|
| Winter, Federico | 44101265 |

Docentes: Geary, Alan; Manson, Juan Pablo; Di Marco, Nicolás.

**Entrega:** viernes 18/12/2026, 23:59 h. Trabajo individual.

## Objetivo

Desarrollar un asistente virtual para **TUIA Hogar**, una cadena de electrodomésticos con 14 sucursales en Argentina. El asistente responde preguntas sobre uso de productos, precios y stock, opiniones de usuarios, recomendaciones, garantías, repuestos compartidos, soporte técnico, devoluciones y desempeño de vendedores.

El trabajo tiene dos ejercicios:

1. **RAG:** tres fuentes de información (base vectorial, base tabular y base de grafos), un clasificador de intención, recuperación híbrida con re-rank y un bucle conversacional con memoria.
2. **Agente ReAct:** el RAG se transforma en un agente de LangChain con las herramientas `doc_search`, `table_search`, `graph_search` y `analytics_tool`.

**Restricción:** todos los modelos de lenguaje se ejecutan de forma local dentro de Google Colab. No se usan APIs externas con clave.

## Dataset

El dataset (`fuentes_de_informacion/`) se descarga desde la carpeta de Drive de la cátedra y no se sube al repositorio.

| Archivo | Contenido |
|---|---|
| `productos.csv` | 300 productos con categoría, marca, precio, potencia, capacidad, peso, garantía y stock total |
| `ventas_historicas.csv` | 10.000 ventas (2024 a 2026) con vendedor, sucursal, descuento y cliente |
| `vendedores.csv` | 100 vendedores con sucursal, antigüedad, nivel y comisión |
| `inventario_sucursales.csv` | Stock y precio de cada producto en cada sucursal |
| `tickets_soporte.csv` | 2.000 tickets de soporte con problema, estado y garantía |
| `devoluciones.csv` | 800 devoluciones con motivo, estado y reembolso |
| `faqs.json` | Unas 3.000 preguntas frecuentes por producto |
| `manuales_productos/` | 50 manuales técnicos en Markdown |
| `resenas_usuarios/` | 5.000 reseñas de usuarios |

La asignación de cada archivo a una fuente (vectorial, tabular o grafos) y a cada ejercicio se define en el informe.

## Estructura del repositorio

```
README.md                 este archivo
requirements.txt          dependencias de Python
.gitignore
docs/
  enunciado_2026-02.pdf   consigna del TP
notebooks/                cuaderno de Colab del TP (ejecutado, sin errores)
informe/                  informe final en PDF (mínimo 15 páginas)
data/                     dataset local (ignorado por git)
outputs/                  gráficos y salidas generadas (ignorado por git)
```

La estructura se va a ir completando a medida que avance el desarrollo.

## Cómo ejecutarlo

1. Abrir el cuaderno de `notebooks/` en Google Colab con entorno de GPU.
2. Ejecutar la celda de instalación de dependencias.
3. Montar Google Drive o subir la carpeta `fuentes_de_informacion/` al entorno.
4. Ejecutar el cuaderno completo en orden.

## Entregables

- Cuaderno Jupyter (`.ipynb`) ejecutado y sin errores.
- Informe en PDF con las justificaciones de diseño, la tabla de fuentes, los resultados de las pruebas y el análisis de mejoras.
- Repositorio privado compartido solo con el equipo docente.
