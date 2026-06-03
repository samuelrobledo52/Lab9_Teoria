# Laboratorio 9 - Simulacion del album real

Proyecto para el Laboratorio 9 de MM3014 Teoria de Probabilidades. Se simula el llenado del album real del Mundial 2026 con 980 estampas, 7 estampas por sobre, precio de Q9.50 por sobre individual y cajas de Q975 con 104 sobres.

## Estructura

- `Lab09_Album_Real.ipynb`: notebook principal con preguntas, simulaciones, tablas, graficas e interpretaciones.
- `reporte_lab09.md`: reporte en Markdown listo para convertir a PDF.
- `requirements.txt`: dependencias necesarias.
- `graficas/`: carpeta donde el notebook guarda las graficas generadas.

## Instalar dependencias

```bash
pip install -r requirements.txt
```

## Ejecutar el notebook

```bash
jupyter notebook Lab09_Album_Real.ipynb
```

Luego ejecutar todas las celdas desde arriba hacia abajo. El codigo usa `np.random.seed(2026)` para que los resultados sean reproducibles.

## Exportar el reporte a PDF

Si se tiene Pandoc instalado:

```bash
pandoc reporte_lab09.md -o reporte_lab09.pdf
```

Tambien se puede abrir `reporte_lab09.md` en un editor como VS Code o copiarlo a Word/Google Docs para exportarlo como PDF.
