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

Lo externo que queda es `skillicons.dev` (los logos del stack) y `shields.io`
(las chapas de contacto). Ambos respondieron correctamente en las pruebas.

## La paleta

Azul marino y crema, sobria y formal. Si cambias un color, cámbialo en los
cinco SVG para que no se rompa la unidad.

| Uso | Color |
| :--- | :--- |
| Fondo | `#0E1623` |
| Paneles y chips | `#131D2B` · `#16202E` |
| Bordes | `#1F2D42` · `#22314A` |
| Crema (nombre, titulares) | `#E8DED0` · `#E3D9C6` · `#C6BCA4` |
| Azul acero (acentos) | `#6C9BD1` · `#4F7CAE` |
| Texto secundario | `#8FA0B5` · `#7E8FA6` · `#5C6E85` |
| Verde de disponibilidad | `#86A98F` |

Tipografía: **serif** (Georgia) solo para el nombre — es lo que da el aire
formal — y **monoespaciada** para todo lo técnico. No mezcles más fuentes.

Las animaciones son lentas y tenues a propósito (barridos de 13-15 s, opacidad
0.05). Si las aceleras o subes la opacidad, vuelve el efecto neón.

## Los assets

| Archivo | Qué es |
| :--- | :--- |
| `assets/banner.svg` | Cabecera: nombre en serif, rejilla y barrido muy tenues, prompt con cursor |
| `assets/stack.svg` | Rejilla de chips por categoría. **No está activo** — alternativa sobria a los logos de colores |
| `assets/arquitectura.svg` | Diagrama de 5 capas con pulsos de datos y barra de disponibilidad |
| `assets/divider.svg` | Separador con destello lento |
| `assets/footer.svg` | Cierre con el nombre, a juego con el banner |

### Añadir o quitar tecnologías del stack

El stack activo son los **logos de `skillicons.dev`**, en cuatro filas dentro
de la sección 02 del README. Para añadir una tecnología basta con meter su
clave en el parámetro `i=`, separada por comas:

```
https://skillicons.dev/icons?i=ts,js,cs,python,bash,powershell&theme=dark
```

El catálogo de claves está en https://skillicons.dev — `cs` es C#, `dotnet`
es .NET. Comprueba que la clave existe antes de darla por buena: si no existe,
no da error, simplemente no dibuja ese icono.

**La alternativa sin logos** (`assets/stack.svg`) está dentro de un bloque
comentado justo debajo, con la línea lista para pegar. Ahí los chips van a
mano: un `<rect>` y un `<text>` por cada uno, con ancho
`nº de caracteres × 9 + 28` y el texto centrado en su mitad. Si cambias un
nombre, recalcula el ancho o quedará descuadrado.

### Cómo funcionan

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
| 01 | `README-01-dark-tech.md` | Azul marino y crema, nombre en serif, SVG propios. **(activo)** |
| 02 | `README-02-minimalista.md` | Sobrio, tabla de stack, sin animaciones. Para reclutadores corporativos. |
| 03 | `README-03-terminal.md` | Consola: bloques de terminal y prompts `marco@dev`, en la misma paleta. |

Los estilos 02 y 03 **no usan los SVG de `assets/`**: son diseños de texto puro.
Si quieres el banner animado en ellos, copia la línea `<img ... banner.svg>`.

Para cambiar, en PowerShell desde la raíz del repositorio:

```powershell
Copy-Item variantes\README-02-minimalista.md README.md -Force
git add README.md; git commit -m "Cambiar a estilo minimalista"; git push
```

Cambia `02` por `03` o `01` según el que quieras.

## Qué editar

1. **Tu nombre** — aparece en `assets/banner.svg` y `assets/footer.svg`, y en
   el `alt=` de las dos etiquetas `<img>` del README. Acuérdate de subir el
   `?v=` después de tocar un SVG.
2. **El stack del diagrama** — `assets/arquitectura.svg`, los cinco bloques
   `INTERFAZ / LÓGICA / API / DATOS / INFRA`. Caben ~22 caracteres por línea.
3. **El stack** — los parámetros `i=` de skillicons en la sección 02 del
   README (ver arriba).
4. **Contacto** — correo y LinkedIn están en la cabecera y en la sección 05
   del README. Son cuatro sitios en total; búscalos con `grep -n linkedin`.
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

- **Name** — `Marco Gustavo Miranda Cruz`. Ahora está vacío.
- **Bio** — una línea: `Ingeniero de Sistemas · Full Stack Developer`. Ahora está vacía.
- **Location**, **Website** y **Social accounts**.
- En la portada: **Customize your pins** para fijar hasta 6 repos.
