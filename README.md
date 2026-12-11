# Plantillas de Futuniv

Universos listos para jugar que la app descarga desde la sección **Plantillas**.

- `catalogo.json`: la lista que lee la app.
- `<id>.json`: cada universo, tal como se exporta desde la app.
- `portadas/`: las imágenes de cada plantilla.

Para agregar o actualizar una, desde la carpeta de la app:

    npm run plantilla -- universo.json --titulo "Título" --descripcion "De qué se trata" --imagen portada.webp
