# Alberto Mancheño · Tapeo de mercado

Web pública con la carta, pensada para verse en el móvil escaneando el QR de las mesas.

## Cómo cambiar la carta

Todo el contenido vive en `carta.json`:

- **Cambiar un precio**: busca el plato y cambia el número en `precios` (orden: tapa, media, ración; en vinos, botella o copa/botella). `null` significa que ese formato no se sirve.
- **Añadir un fuera de carta**: añade un plato a la lista `fueraDeCarta`, por ejemplo `{"nombre": "Atún rojo a la brasa", "precios": [14]}`. Aparece arriba del todo en su propia tarjeta. Para quitarlo, borra esa línea.
- **Fotos**: sube las imágenes a la carpeta `fotos/`.

Solo pueden editar este repositorio las personas con acceso de escritura. Al guardar un cambio, la web pública se actualiza sola en unos minutos. El QR no cambia nunca.
