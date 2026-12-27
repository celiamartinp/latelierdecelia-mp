# Recetas de Celia — GitHub Pages

Versión pública (para quien tenga el enlace) de la página de recetas de Celia:
970 recetas, buscador con sinónimos, filtros, colecciones y convertidor de cantidades.
Sin notas personales ni favoritos privados.

## Cómo publicarla

1. Entra en https://github.com con tu cuenta **celiamartinp**.
2. Pulsa **+** (arriba a la derecha) → **New repository**.
3. Nombre del repositorio: `recetas`. Déjalo en **Public** y pulsa **Create repository**.
4. En la página del repositorio vacío, pulsa **uploading an existing file**.
5. Arrastra **todo el contenido de esta carpeta** (`index.html`, `datos.js`, `README.md`
   y la carpeta `img` entera) a la ventana de subida. Son unos 44 MB y 972 archivos;
   puede tardar unos minutos. Si la subida web se queja por tantos archivos, sube
   primero `index.html`, `datos.js` y `README.md`, confirma con **Commit changes**,
   y después sube la carpeta `img` en dos o tres tandas con **Add file → Upload files**.
6. Pulsa **Commit changes**.
7. Ve a **Settings** (en el repositorio) → **Pages** (menú de la izquierda).
8. En **Build and deployment → Source**, elige **Deploy from a branch**.
9. En **Branch**, elige `main` y carpeta `/ (root)`. Pulsa **Save**.
10. Espera 1–3 minutos y recarga esa misma página de Settings → Pages:
    aparecerá la dirección publicada.

## Dirección resultante

https://celiamartinp.github.io/recetas/

Cualquiera con ese enlace puede ver las recetas, sin contraseña.
La página lleva `noindex`, así que no debería salir en Google.

## Actualizarla

Cuando entren recetas nuevas, se regenera esta carpeta y se vuelven a subir
los archivos cambiados con **Add file → Upload files** en el mismo repositorio.
