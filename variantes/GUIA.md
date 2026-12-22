# Guía de personalización del perfil

Este repositorio es el **perfil de GitHub** de `Gustavo-rms-sys`. GitHub muestra el
`README.md` de la raíz en la portada de https://github.com/Gustavo-rms-sys

## Cambiar de estilo

Hay tres diseños listos en esta carpeta. El activo ahora es el **01 · Dark tech / neón**.

| # | Archivo | Estilo |
| :-- | :--- | :--- |
| 01 | `README-01-dark-tech.md` | Oscuro con acentos cian-violeta, banner animado, badges grandes. **(activo)** |
| 02 | `README-02-minimalista.md` | Sobrio, tipografía limpia, tabla de stack, sin animaciones. |
| 03 | `README-03-terminal.md` | Estética de consola, ASCII art, bloques `bash`, verde sobre negro. |

Para cambiar, copia la variante sobre el README de la raíz y sube el cambio:

```bash
# desde la raíz del repositorio
cp variantes/README-02-minimalista.md README.md
git add README.md && git commit -m "Cambiar a estilo minimalista" && git push
```

En PowerShell:

```powershell
Copy-Item variantes\README-02-minimalista.md README.md -Force
git add README.md; git commit -m "Cambiar a estilo minimalista"; git push
```

## Qué editar en cada diseño

1. **Nombre y titular** — el banner del estilo 01 usa `text=Gustavo%20RMS`.
   Los espacios se escriben `%20` y los símbolos van codificados en URL.
2. **Email y redes** — busca `marcommc4@gmail.com` y el bloque comentado de LinkedIn
   en la sección *Contacto*; descoméntalo y pon tu usuario.
3. **Proyectos destacados** — en los tres diseños hay un bloque comentado.
   Cuando publiques un repositorio, reemplaza `NOMBRE-DEL-REPO` por su nombre real.
4. **Stack** — quita los badges de lo que no uses. El catálogo de logos está en
   https://simpleicons.org (el nombre del icono va en `&logo=`).

## Tarjetas de estadísticas

Las tarjetas (`github-readme-stats`, `activity-graph`) se generan en servicios
externos y leen tu actividad pública. Con la cuenta recién creada mostrarán
ceros: se van llenando solas conforme publiques repos y hagas commits.

Para que cuenten también los repos privados hace falta desplegar tu propia
instancia de `github-readme-stats` con un token. Mientras tanto,
`count_private=true` solo suma los commits privados que GitHub ya expone.

## Animación de contribuciones (la "serpiente")

`.github/workflows/snake.yml` genera cada 12 horas un SVG animado del grid de
contribuciones y lo publica en la rama `output`.

1. Entra en la pestaña **Actions** del repositorio y habilita los workflows.
2. Ejecuta *Generar animación de contribuciones* a mano la primera vez
   (botón **Run workflow**).
3. Cuando termine, añade esto al README donde quieras verla:

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Gustavo-rms-sys/Gustavo-rms-sys/output/snake-dark.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Gustavo-rms-sys/Gustavo-rms-sys/output/snake-light.svg"/>
  <img src="https://raw.githubusercontent.com/Gustavo-rms-sys/Gustavo-rms-sys/output/snake-dark.svg" alt="contribuciones"/>
</picture>
```

No lo añadas antes de ejecutar el workflow: la imagen saldría rota.

## Ajustes del propio perfil (fuera del README)

Esto se edita en https://github.com/settings/profile y también luce mucho:

- **Name** — tu nombre real, no el usuario.
- **Bio** — una línea: `Full Stack Developer · Web & Systems`.
- **Location**, **Website** y **Social accounts**.
- **Foto de perfil** — cuadrada, cara visible o un logo propio.
- En la portada del perfil: **Customize your pins** para fijar hasta 6 repos.
