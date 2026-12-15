# Ocarina Academy

App web para aprender a tocar una ocarina transversal de 12 agujeros (por defecto en Do alto). Tiene digitaciones con un diagrama donde brillan los agujeros que hay que tapar, lecciones paso a paso, afinador con micrófono y reconocimiento de canciones con efectos visuales.

**Abrila acá:** https://tobini.github.io/ocarina/

Es un solo archivo (`index.html`), sin dependencias ni paso de build.

## Probarla en tu compu

El micrófono funciona en `localhost`, pero no si abrís el archivo con doble clic. Desde la carpeta:

```
python3 -m http.server 8000
```

y abrí `http://localhost:8000`.

## Publicación

Se publica con GitHub Pages desde la raíz de la rama `main`. Cada push a `main` actualiza el sitio en uno o dos minutos. Pages usa HTTPS, que es lo que exige el navegador para dar acceso al micrófono.

## Notas

- Está pensada para ocarina de 12 agujeros en Do alto. En «Lo básico» está la tabla completa de digitaciones y por qué el meñique izquierdo queda tapado desde La para arriba.
- Tus canciones se agregan en «Mis canciones» y se guardan en el navegador. Para pasarlas a otro dispositivo, usá el texto de respaldo.
- Con el micrófono prendido, la app reconoce las canciones en cualquier pestaña. Tocá en un lugar silencioso y separá las notas con la lengua («tu»).
- Chrome recuerda el permiso del micrófono si elegís «Permitir mientras visitás el sitio».
