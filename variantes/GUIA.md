# Guía de personalización del perfil

Este repositorio es el **perfil de GitHub** de `Gustavo-rms-sys`. GitHub muestra el
`README.md` de la raíz en la portada de https://github.com/Gustavo-rms-sys

## Principio de diseño: nada de servicios externos para lo importante

La primera versión dependía de cuatro servicios de terceros y tres fallaron a la vez:

| Servicio | Qué pasó |
| :--- | :--- |
| `capsule-render.vercel.app` | El banner no respondió — quedó el texto `[banner]` |
| `github-readme-activity-graph.vercel.app` | Igual, imagen rota |
| `github-readme-streak-stats.demolab.com` | El dominio ya no resuelve (`curl` sale con código 6) |
| `github-readme-stats.vercel.app` | "Could not fetch total commits" por rate limit |

Por eso el banner, los divisores, el footer y el diagrama de arquitectura son
**SVG propios en `assets/`**, servidos desde este mismo repositorio. No se caen,
no tienen rate limit y el diseño es único.

Lo único externo que queda es `skillicons.dev` (los iconos del stack) y
`shields.io` (las chapas pequeñas). Ambos respondieron correctamente.

## Los assets

| Archivo | Qué es |
| :--- | :--- |
| `assets/banner.svg` | Cabecera: rejilla animada, haz de barrido, título con glow, prompt con cursor |
| `assets/divider.svg` | Separador con destello que recorre la línea |
| `assets/arquitectura.svg` | Diagrama de 5 capas con pulsos de datos y barra de disponibilidad |
| `assets/footer.svg` | Cierre a juego con el banner |

Son SVG con animación SMIL. GitHub los sirve a través de su proxy de imágenes y
las animaciones funcionan: editas el XML a mano, sin dependencias ni build.

### Importante: la caché del proxy

GitHub cachea las imágenes **por URL**. Si editas un SVG y subes el cambio, la
portada puede seguir mostrando la versión anterior durante un buen rato.

La solución es cambiar la URL subiendo el número de versión en el README:

```html
<!-- antes -->
<img src=".../assets/arquitectura.svg?v=2" ... />
<!-- después de editar el SVG -->
<img src=".../assets/arquitectura.svg?v=3" ... />
```

Sin eso creerás que tu cambio no funcionó cuando en realidad sí se subió.

## Cambiar de estilo

Hay tres diseños. El activo es el **01 · Dark tech**.

| # | Archivo | Estilo |
| :-- | :--- | :--- |
| 01 | `README-01-dark-tech.md` | Oscuro, cian/violeta, SVG animados propios. **(activo)** |
| 02 | `README-02-minimalista.md` | Sobrio, tabla de stack, sin animaciones. Para reclutadores corporativos. |
| 03 | `README-03-terminal.md` | Consola: ASCII art, prompts `root@`, verde sobre negro. |

Los estilos 02 y 03 **no usan los SVG de `assets/`**: son diseños de texto puro.
Si quieres el banner animado en ellos, copia la línea `<img ... banner.svg>`.

Para cambiar, en PowerShell desde la raíz del repositorio:

```powershell
Copy-Item variantes\README-02-minimalista.md README.md -Force
git add README.md; git commit -m "Cambiar a estilo minimalista"; git push
```

Cambia `02` por `03` o `01` según el que quieras.

## Qué editar

1. **Tu nombre en el banner** — `assets/banner.svg`, busca `GUSTAVO RMS`
   (aparece dos veces: la capa con glow y la nítida; cambia ambas).
   Acuérdate de subir el `?v=` del README después.
2. **El stack del diagrama** — `assets/arquitectura.svg`, los cinco bloques
   `INTERFAZ / LÓGICA / API / DATOS / INFRA`. Caben ~22 caracteres por línea.
3. **Los iconos del stack** — en el README, los parámetros `i=` de
   `skillicons.dev`. El catálogo está en https://skillicons.dev
4. **LinkedIn y otras redes** — hay un bloque comentado en la sección 05.
5. **Proyectos** — bloque comentado en la sección 04; cambia `NOMBRE-DEL-REPO`.

## Reactivar las métricas

Están comentadas a propósito: con 0 repos imprimían cuatro ceros, un
"No languages data" y una cuadrícula de contribuciones vacía con una barra
verde maciza debajo. Resta más de lo que suma.

Cuando tengas repos públicos con código y algunos meses de commits,
descomenta el bloque `─── MÉTRICAS ───` de la sección 03 del README.

Dos cosas aprendidas a base de verlas fallar:

- **No pongas `include_all_commits=true`.** Es lo que provoca
  "Could not fetch total commits" en la instancia pública.
- **`count_private=true` no hace nada** sin un token propio. Para contar
  repos privados hay que desplegar tu propia instancia de `github-readme-stats`.

## Animación de contribuciones (la "serpiente")

`.github/workflows/snake.yml` sigue ejecutándose cada 12 horas y publica
`snake-dark.svg` y `snake-light.svg` en la rama `output`. Ya funciona — solo
está fuera del README hasta que el grid tenga contribuciones que mostrar.
Está dentro del mismo bloque comentado de métricas.

## Ajustes del propio perfil (fuera del README)

Esto se edita en https://github.com/settings/profile y pesa tanto como el README:

- **Name** — tu nombre real, no el usuario. Ahora está vacío.
- **Bio** — una línea: `Full Stack Developer · Web & Systems`. Ahora está vacía.
- **Location**, **Website** y **Social accounts**.
- En la portada: **Customize your pins** para fijar hasta 6 repos.
