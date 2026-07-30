# Cómo publicar este blog

1. Andá a GitHub y creá un repo nuevo llamado exactamente:
   `TU-USUARIO.github.io` (reemplazá TU-USUARIO por tu usuario real de GitHub)
   - Público, sin README (ya tenemos uno).

2. Subí estos 3 archivos/carpetas manteniendo la misma estructura:
   - `_config.yml`
   - `_posts/2026-07-30-arrancando.md`
   - `README.md`

   Podés hacerlo arrastrando los archivos en la interfaz web de GitHub
   ("Add file" → "Upload files"), o con git:

   ```
   git init
   git add .
   git commit -m "primer commit del blog"
   git branch -M main
   git remote add origin https://github.com/TU-USUARIO/TU-USUARIO.github.io.git
   git push -u origin main
   ```

3. Andá a Settings → Pages en el repo y confirmá que la fuente sea
   "Deploy from a branch" → branch `main` → carpeta `/ (root)`.

4. Esperá 1-2 minutos y tu blog va a estar en:
   `https://TU-USUARIO.github.io`

## Para escribir un post nuevo

Creá un archivo en `_posts/` con el nombre:
`AAAA-MM-DD-titulo-corto.md`

Con este encabezado obligatorio arriba de todo:

```
---
layout: post
title: "Tu título acá"
date: AAAA-MM-DD 12:00:00 -0300
---
```

Y abajo, el contenido en Markdown normal. Hacé commit y push, y en un
par de minutos aparece publicado — no hay que compilar nada a mano,
GitHub Pages lo hace solo.
