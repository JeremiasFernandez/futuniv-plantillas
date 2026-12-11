# Plantillas de Futuniv

Universos listos para jugar que la app descarga desde la sección **Plantillas**.

## ¿Querés sumar tu plantilla?

1. Armá tu universo en Futuniv: clubes, jugadores y competiciones.
2. En **Partidas guardadas → Opciones → Exportar** bajá el archivo `.json`.
3. Abrí un [issue nuevo](../../issues/new) con:
   - el archivo `.json` adjunto (si GitHub no te deja, comprimilo en `.zip`);
   - el título y una descripción corta;
   - una imagen de portada (mejor apaisada, 16:9);
   - algunas etiquetas (por ejemplo: humor, fantasía, realista, argentina).
4. Si queda bien, la publico y aparece en la app para todos.

Por favor, no uses nombres de personas reales ni escudos o marcas de terceros: mejor versiones inventadas o en joda.

## Cómo está organizado

- `catalogo.json`: la lista que lee la app.
- `<id>.json`: cada universo, tal como se exporta desde la app.
- `fichas/<id>.json`: competiciones y clubes de cada plantilla, para la ficha de detalles.
- `portadas/`: las imágenes de cada plantilla.

Para publicar o actualizar una, desde la carpeta de la app:

    npm run plantilla -- universo.json --titulo "Título" --descripcion "De qué se trata" --imagen portada.webp --etiquetas "humor,fantasía"
