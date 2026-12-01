# Banco de Conocimientos de 2.º ASIR

Sitio de apuntes y prácticas del curso 2026/2027.

[Abrir el sitio en GitHub Pages](https://adriguerretirado-stack.github.io/banco-conocimientos/)

## Vista previa local

Desde la raíz del repositorio, con Python 3.13:

```sh
python -m pip install zensical
zensical serve
```

La configuración está en `zensical.toml` y las páginas están en `docs/`. Las
nuevas páginas que deban aparecer en el menú se añaden a `nav`.

GitHub Actions ejecuta `zensical build --clean` y publica `site/` en
GitHub Pages cuando se actualiza `main`.
