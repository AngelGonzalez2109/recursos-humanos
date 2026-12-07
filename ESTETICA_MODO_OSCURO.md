# Estética del modo oscuro: guía visual para la presentación

> **Instrucciones para la IA:** las diapositivas deben parecer una extensión de la página web, en su **modo oscuro**. Sigue esta guía al pie de la letra. Todos los valores salen del código real del proyecto (`src/index.css` y los componentes), no son aproximaciones. Si algo no está aquí, elige la opción más sobria y discreta.

---

## 1. La idea en una frase

**Editorial, sobrio y profesional: una página de revista a la luz de una lámpara cálida.** Fondo casi negro con un matiz marrón cálido, texto en tonos crema, líneas punteadas finas y **un solo toque de color: el verde-amarillo "chartreuse"**.

**Lo que NO es:** no es el típico "dark mode tecnológico" azul/morado/neón, ni tiene sombras ni degradados. Nada de negro puro ni blanco puro.

### Cinco reglas que definen el estilo
1. **Cálido, no frío:** todos los grises tienen un matiz marrón cálido, nunca azulado.
2. **Un solo acento:** el chartreuse es el único color de marca. Úsalo con moderación.
3. **Plano:** sin sombras, sin degradados. La profundidad viene de capas de tono y de líneas punteadas.
4. **Líneas punteadas** como separadores y bordes de tarjeta.
5. **Mucho aire:** márgenes amplios y poco texto por diapositiva.

---

## 2. Paleta de colores (modo oscuro)

### Fondos (de más oscuro a más claro)
| Uso | Color | Hex |
|---|---|---|
| **Fondo de la diapositiva** | casi negro cálido | `#14110F` |
| **Tarjetas y paneles** | marrón muy oscuro | `#1C1917` |
| **Paneles interiores / datos** (un tono más profundo que la tarjeta) | casi negro | `#14110F` al 50 % sobre la tarjeta |
| **Contornos y barras vacías** | marrón oscuro | `#2A2623` |
| **Líneas de rejilla / apagados** | marrón medio | `#3A3632` |

### Texto
| Uso | Color | Hex |
|---|---|---|
| **Títulos** | crema muy claro | `#EFEEE9` |
| **Cifras grandes y destacados** | crema | `#F7F6F3` |
| **Texto de lectura** | gris crema | `#C9C8C1` |
| **Texto secundario / metadatos** | gris cálido | `#A8A7A1` |
| **Texto tenue** (solo decorativo) | gris cálido medio | `#918F89` |

### Acento (el único color de marca)
| Uso | Color | Hex |
|---|---|---|
| **Chartreuse** | verde-amarillo suave | `#E2E67D` |

### Colores de estado (solo si hacen falta, siempre con texto o icono, nunca solo el color)
| Significado | Color en oscuro | Hex |
|---|---|---|
| Bueno / alto / éxito (oliva) | | `#A9AE48` |
| Aviso / medio (ocre) | | `#D79A37` |
| Error / bajo (arcilla) | | `#D06D57` |

### Líneas y bordes
- **Línea punteada sutil:** blanco al **15 %** de opacidad sobre el fondo oscuro. Grosor: 1 px.
- **Línea punteada acentuada** (para marcar umbrales): crema al 45 %.

### Prohibido
- Negro puro `#000000` y blanco puro `#FFFFFF`.
- Azul, morado, cian o cualquier neón.
- Sombras, resplandores (*glow*) y degradados.
- Usar el chartreuse como fondo grande de toda una diapositiva.

---

## 3. Tipografía

Las tres fuentes están en **Google Fonts** (gratuitas).

| Fuente | Peso | Para qué |
|---|---|---|
| **Bricolage Grotesque** | 600 (seminegrita) | Títulos, nombres y **cifras grandes** |
| **Geist** | 400 y 500 | Texto de lectura y listas |
| **Geist Mono** | 400 | Etiquetas pequeñas, numeración y metadatos |

### Reglas tipográficas
- **Los títulos son sans-serif** (no serif, no cursivas). Espaciado entre letras ligeramente cerrado (−1 %; −2.5 % en el título principal).
- **Etiqueta editorial (la firma del estilo):** texto pequeño en **Geist Mono, MAYÚSCULAS, con las letras bien espaciadas** y en gris cálido `#A8A7A1`, colocado **encima del título**. Ejemplos: `01 · EL PROBLEMA`, `02 · FLUJO`, `03 · MATCH AUTOMÁTICO`. Úsala en **cada diapositiva** con la numeración.
- Tamaños orientativos: título de diapositiva grande (36–48 pt equivalente), subtítulos y nombres medianos, cifras destacadas muy grandes (**ver sección 6**).
- **No usar negritas pesadas** fuera de Bricolage Grotesque.
- Si las fuentes no están disponibles: una sans-serif limpia (títulos) y una monoespaciada (etiquetas).

---

## 4. Componentes visuales

### Tarjetas
- Fondo `#1C1917` (ligeramente translúcido).
- **Borde punteado de 1 px** en blanco al 15 %.
- Esquinas **casi rectas** (radio de 4 px).
- **Sin sombra.**
- Tarjeta destacada (equivalente al *hover*): borde sólido en crema al 45 % y fondo apenas más claro.

### Botones
| Tipo | Aspecto en oscuro |
|---|---|
| **Principal** (uno solo por diapositiva, como acción destacada) | **Píldora crema** `#F7F6F3` con texto casi negro `#1A1614` |
| **Secundario** | Rectángulo con **contorno crema de 1 px**, sin relleno |
| **Texto** | Solo texto gris crema, sin borde |
| **Peligro** | Contorno arcilla `#D06D57` |

### Etiquetas (badges)
- Píldoras pequeñas con un **anillo sutil**.
- **Etiqueta de marca (chartreuse):** fondo chartreuse al 15 %, **texto chartreuse `#E2E67D`**, anillo chartreuse al 30 %.
- **Etiqueta neutra:** fondo blanco al 6 %, texto `#C9C8C1`, anillo blanco al 15 %.
- Se usan para modalidad, habilidades y estados.

### Barra de navegación
- **Cápsula flotante tipo vidrio**: totalmente redondeada, fondo `#1C1917` al 70 % con desenfoque y borde blanco al 10 %. Si quieres un encabezado en las diapositivas, imítala sutilmente (por ejemplo, el nombre del proyecto a la izquierda y el número de diapositiva a la derecha).

### Barras de progreso
- Pista vacía `#2A2623`, relleno **crema `#F7F6F3`** (sólido, sin degradado). Para niveles: oliva, ocre o arcilla.

### Gráfica de red (radar)
- **Anillos punteados** en 25, 50, 75 y 100 %, en crema al 20 % (el 50 y el 75 más marcados, al 45 %).
- **Polígono:** relleno chartreuse al 20 % con **contorno crema** de 1.5 px.
- **Puntos** coloreados por nivel (oliva, ocre o arcilla), con un borde del color de la tarjeta.
- Etiquetas de cada eje en Geist Mono pequeño.

### Iconos
- Trazo fino y simple, en crema o gris cálido. Nunca rellenos de color llamativo.

---

## 5. Cómo se construye una diapositiva (receta)

1. **Fondo** `#14110F` liso.
2. **Etiqueta editorial** arriba a la izquierda: `0N · TEMA` en mono, mayúsculas, gris cálido.
3. **Título** en Bricolage Grotesque 600, crema `#EFEEE9`.
4. **Línea punteada** debajo del título (1 px, blanco al 15 %).
5. **Contenido** en tarjetas con borde punteado, con mucho espacio entre ellas.
6. **Un solo toque chartreuse:** una cifra, una etiqueta o el polígono del radar.
7. **Pie discreto:** "Desarrollado por Ángel González y María Marín" en mono, pequeño, gris cálido (así lo muestra la propia página).

### Diapositiva de portada
- Fondo `#14110F`, etiqueta `RECURSOS HUMANOS · VACANTES`, título muy grande en crema, subtítulo en gris cálido y los autores en mono pequeño. Un solo detalle chartreuse (por ejemplo, una etiqueta o una línea corta).

### Diapositiva de cifras
- Números enormes en Bricolage Grotesque 600 y color crema (**11** áreas, **165** preguntas, **5 min** por área), con una etiqueta mono debajo de cada uno.

### Diapositiva de cierre
- Igual de sobria que la portada: gracias, el enlace al repositorio en mono y nada más.

---

## 6. Proporciones y espacios

- **Márgenes generosos:** que el contenido respire; ocupar como máximo ~70 % del área útil.
- **Máximo 5 líneas de texto** por diapositiva; las cifras grandes valen más que los párrafos.
- Cifras destacadas: **30–36 pt o más** en Bricolage Grotesque.
- Separar bloques con **espacio vacío o línea punteada**, nunca con cajas pesadas.
- Esquinas casi rectas (4 px), con excepción de botones y etiquetas, que son píldoras.

---

## 7. Movimiento (si la herramienta admite animaciones)

- **Solo animaciones suaves y con sentido:** entrada con desvanecimiento y un ligero desplazamiento hacia arriba (unos 6 px), de 0.4 a 0.7 s, con salida lenta (*ease-out*).
- Elementos de una lista aparecen **escalonados** (uno tras otro, cada ~50 ms).
- Las cifras pueden **contar hasta su valor**; el radar puede **crecer desde el centro**.
- **Nada de rebotes, giros ni transiciones llamativas.** Si dudas, no animes.

---

## 8. Accesibilidad

- El texto de lectura siempre en `#C9C8C1` o más claro sobre `#14110F` (alto contraste).
- **El color nunca comunica solo:** acompaña los niveles (alto, medio, bajo) con la palabra escrita.
- Texto mínimo de un tamaño legible desde el fondo del salón; si no se lee a distancia, es demasiado pequeño.

---

## 9. Resumen rápido (para pegar en el prompt)

> Presentación en **modo oscuro editorial**: fondo `#14110F`, tarjetas `#1C1917` con **borde punteado** blanco al 15 %, sin sombras ni degradados. Títulos en **Bricolage Grotesque 600** color `#EFEEE9`, texto en **Geist** `#C9C8C1`, etiquetas en **Geist Mono MAYÚSCULAS** `#A8A7A1` con numeración ("01 · TEMA"). **Único acento: chartreuse `#E2E67D`**, usado con moderación. Botón principal: píldora crema `#F7F6F3` con texto `#1A1614`. Nunca negro ni blanco puros. Estilo sobrio, mucho aire, poco texto, cifras grandes. Pie: "Desarrollado por Ángel González y María Marín".
