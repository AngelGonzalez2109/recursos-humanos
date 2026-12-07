# Guía para crear la presentación: Plataforma de Recursos Humanos y Vacantes

> **Instrucciones para la IA:** usa este documento como única fuente para crear una presentación de diapositivas (unas 12–16) en español. El público es general (profesores y compañeros), así que usa un lenguaje simple, sin tecnicismos innecesarios. Cada diapositiva debe tener pocas palabras, y las ideas largas van en notas del orador. Al final hay una propuesta de estructura de diapositivas y una guía de estilo visual.

---

## 1. ¿Qué es el proyecto?

Una **página web que conecta a quienes ofrecen trabajo con quienes lo buscan**.

- **Reclutadores (publicadores):** publican vacantes y revisan a los candidatos.
- **Candidatos (postulantes):** buscan vacantes y se postulan con su CV.

Lo que la distingue de una bolsa de trabajo común:
1. **Match automático:** el sistema calcula qué tan compatible es cada candidato con la vacante (en porcentaje) y se los muestra al reclutador **ordenados de mayor a menor**.
2. **Evaluación de perfil profesional:** el reclutador puede pedir un examen por áreas (lógica, números, personalidad, liderazgo, etc.) y ver los resultados de forma clara.

**Desarrollado por:** Ángel González y María Marín.

### Problema que resuelve
- Los reclutadores reciben muchos CV y pierden tiempo revisándolos uno por uno.
- Los candidatos no saben en qué estado está su solicitud.
- Evaluar a las personas de forma ordenada y comparable es difícil.

### Objetivo
Hacer más **rápido, claro y justo** el proceso de selección: ahorrar tiempo al reclutador y dar transparencia al candidato.

---

## 2. Los dos tipos de usuario

| | **Publicador (Reclutador)** | **Postulante (Candidato)** |
|---|---|---|
| Qué hace | Publica y administra vacantes | Busca vacantes y se postula |
| Pantalla principal | Panel (dashboard) | Feed de vacantes |
| Ve a los candidatos | Sí, ordenados por compatibilidad | No |
| Ve su resultado del examen | Sí | **No** (solo ve "Examen enviado") |

Al registrarse, la persona elige su rol. Cada rol solo puede entrar a sus propias pantallas.

---

## 3. Flujo completo (la historia a contar)

### Paso a paso
1. **El reclutador** se registra e inicia sesión.
2. **Publica una vacante:** puesto, descripción, salario, modalidad (presencial, remoto, híbrido) y el **perfil buscado** (edad, estudios, experiencia, habilidades). También elige qué **áreas evaluar** en el examen.
3. **El candidato** se registra, ve el feed de vacantes abiertas y abre el detalle de la que le interesa.
4. **Se postula:** sube su **CV en PDF** y declara su perfil (edad, estudios, experiencia, habilidades).
5. **El sistema calcula el match** y el reclutador ve a todos los candidatos **de mayor a menor compatibilidad**.
6. **El reclutador revisa:** abre el CV, ve el desglose del porcentaje y **cambia el estado** de la postulación (con una confirmación para evitar errores).
7. Si le interesa, lo pasa a **pruebas psicométricas**: el candidato recibe el examen, lo realiza y el reclutador ve los resultados.
8. **El candidato** consulta el estado de su solicitud en "Mis postulaciones".

### Estados de una postulación
| Estado | Quién lo asigna |
|---|---|
| **Recibida** | Automático al postularse |
| **En revisión** | Reclutador |
| **Rechazada** | Reclutador |
| **Avanzar a pruebas psicométricas** | Reclutador |

Cada cambio de estado pide confirmación: *"¿Seguro que quieres establecer este estado como…?"*

---

## 4. Pantallas principales

| Pantalla | Para quién | Qué muestra |
|---|---|---|
| Registro / Inicio de sesión | Todos | Acceso con elección de rol |
| **Panel** | Reclutador | Sus vacantes; publicar, editar, cerrar y reabrir |
| **Detalle de vacante (dueño)** | Reclutador | Candidatos ordenados por compatibilidad, desplegables, CV y cambio de estado |
| **Feed de vacantes** | Candidato | Vacantes abiertas con búsqueda |
| **Detalle de vacante** | Candidato | Información completa y botón "Postularme" |
| **Mis postulaciones** | Candidato | Estado de cada solicitud |
| **Evaluación** | Candidato | El examen por áreas con temporizador |

---

## 5. El Match automático (explicado simple)

Compara lo que **pide la vacante** con lo que **declara el candidato** y da un porcentaje de 0 a 100 %.

**Se compara:** edad (dentro del rango), nivel de estudios, grado académico, años de experiencia y habilidades.

**Reglas fáciles de explicar:**
- Solo cuentan los requisitos que la vacante define. Si no pide algo, no se evalúa.
- Si el candidato tiene **más** estudios o experiencia de los pedidos, cuenta como cumplido.
- Si tiene menos, se otorga crédito parcial (por ejemplo, 2 de 4 años de experiencia = 50 % en ese criterio).
- **Cada habilidad requerida que tiene el candidato suma 2 puntos extra**; el total nunca pasa de 100 %.
- Si la vacante no define ningún requisito, no se calcula compatibilidad y se avisa.

**Ejemplo para la diapositiva:** una vacante pide 4 años de experiencia y licenciatura. Un candidato con 4 años y licenciatura cumple al 100 %. Otro con 2 años y la misma licenciatura queda más abajo en la lista.

**Regla importante:** el orden por compatibilidad es **fijo y automático**. Con empate, va primero quien se postuló antes.

---

## 6. Evaluación de Perfil Profesional (examen por áreas)

### Cómo funciona
- El reclutador **elige, por vacante, qué áreas evaluar** (puede elegir una o varias de 11).
- El candidato recibe **10 preguntas al azar por área** y tiene **5 minutos por área**.
- Solo se puede hacer **un intento**.
- Si el tiempo se acaba, el examen se envía solo.
- Si el candidato recarga la página, **no se reinicia el reloj ni cambian las preguntas**.

### Las 11 áreas (165 preguntas en total)
- **Capacidades mentales (5):** razonamiento lógico, numérico, verbal y comprensión lectora, aptitud espacial, atención y memoria.
- **Personalidad (1):** rasgos tipo "Big Five".
- **Situaciones laborales (5):** juicio situacional, liderazgo, presión laboral, integridad, autorregulación y empatía.

### Qué ve el reclutador
- **Vista simple:** para cada área, un nivel claro: **Bajo, Medio o Alto** (sin porcentajes).
- **Vista avanzada:** una **gráfica de red (radar)** con el porcentaje de cada área. Con 1 o 2 áreas se muestran barras, porque el radar necesita al menos 3.
- Cada tarjeta de candidato alterna entre las dos vistas de forma independiente.

### Qué ve el candidato
Solo el mensaje *"Examen enviado con éxito. El reclutador ha sido notificado."* Nunca su puntaje.

### Aviso honesto (importante mencionarlo)
Es una **herramienta interna de apoyo, sin validez clínica**. No es una prueba psicológica profesional, y las preguntas son de ejemplo y no están validadas por especialistas. Sirve como referencia, no como único criterio de contratación.

---

## 7. Herramientas utilizadas (en lenguaje simple)

| Parte | Herramienta | ¿Para qué sirve? |
|---|---|---|
| Interfaz | **React** + **TypeScript** | Construir las pantallas; TypeScript ayuda a evitar errores |
| Herramienta de desarrollo | **Vite** | Hace que el proyecto cargue y compile rápido |
| Estilos | **Tailwind CSS** | Diseño visual consistente |
| Navegación | **React Router** | Moverse entre pantallas sin recargar la página |
| Servidor y datos | **Supabase** | Funciona como "el servidor" sin crear uno propio |
| ↳ Inicio de sesión | Supabase Auth | Registro y login seguros |
| ↳ Base de datos | Supabase (PostgreSQL) | Guarda usuarios, vacantes y postulaciones |
| ↳ Archivos | Supabase Storage | Guarda los CV en PDF de forma privada |
| Publicación | **Vercel** + **GitHub** | Cada cambio subido a GitHub se publica automáticamente en internet |

**Idea clave:** la aplicación es una "página de una sola pantalla" (SPA) que se comunica directamente con Supabase. No se necesitó programar un servidor propio.

---

## 8. Seguridad y privacidad

- **Cada usuario solo ve lo que le corresponde**, y esto lo garantiza la propia base de datos (no solo la interfaz). Por ejemplo, un reclutador solo ve las postulaciones de **sus** vacantes.
- **Los CV son privados:** solo se abren con un enlace temporal de 60 segundos.
- El candidato **no puede modificar ni borrar** su postulación una vez enviada.
- Las **respuestas correctas del examen están ocultas** en la base de datos: el candidato no puede verlas ni consultar sus resultados.
- Un candidato **no puede postularse dos veces** a la misma vacante.
- Las contraseñas y el acceso los gestiona Supabase Auth.

---

## 9. Diseño visual

- **Estilo:** editorial, sobrio y profesional, como una hoja de papel crema.
- **Colores:** tonos cálidos casi neutros, con **un solo acento amarillo-verdoso (chartreuse)**.
- **Tipografías:** Bricolage Grotesque (títulos), Geist (texto) y Geist Mono (etiquetas pequeñas).
- **Detalles:** tarjetas planas sin sombras, líneas punteadas como separadores, barra de navegación flotante tipo vidrio.
- **Modo claro y oscuro**, adaptable a celular y escritorio.
- **Animaciones sutiles:** listas que entran escalonadas, cifras de compatibilidad que cuentan hasta su valor, el radar que crece desde el centro. Cada animación comunica algo, no es decoración.

---

## 10. Estado del proyecto

**Completado:**
- Registro e inicio de sesión por roles
- Publicar, editar, cerrar y reabrir vacantes
- Feed, detalle y búsqueda de vacantes
- Postulación con CV en PDF
- Match automático con ordenamiento
- Estados de postulación con confirmación
- "Mis postulaciones"
- Examen por áreas con vista simple y avanzada
- Diseño editorial en modo claro y oscuro
- Publicado en internet (Vercel)

**Para ser honestos si preguntan (mejoras futuras):**
- Filtros avanzados en el feed de vacantes.
- Validar las preguntas del examen con especialistas en psicología.
- Notificaciones por correo al cambiar un estado.
- Documentación de instalación (README).

---

## 11. Datos para el cierre y posibles preguntas

- **Código:** repositorio público en GitHub (`AngelGonzalez2109/recursos-humanos`).
- **Tamaño:** 11 áreas de examen, 165 preguntas, 11 migraciones de base de datos, unos 64 componentes visuales y 7 pantallas, organizados por tema (auth, vacantes, postulaciones, examen, etc.).
- **¿Por qué Supabase?** Da base de datos, login y almacenamiento de archivos en un solo servicio, sin montar un servidor propio.
- **¿El porcentaje es definitivo?** No: es una **ayuda para priorizar**; la decisión final siempre la toma una persona.
- **¿Qué pasa si el reclutador cambia los requisitos?** El porcentaje de los candidatos ya postulados se recalcula con los requisitos nuevos; los datos que enviaron no cambian.
- **¿Qué pasa si se cierra una vacante?** Deja de aparecer en el feed y no admite postulaciones, pero los candidatos que ya se postularon siguen viéndola.

---

## 12. Estructura sugerida de diapositivas

1. **Portada:** nombre del proyecto, autores y una frase ("Conectando talento con oportunidades").
2. **El problema:** por qué es difícil reclutar hoy.
3. **La solución:** qué es la plataforma, en una frase y tres ideas.
4. **Dos usuarios, dos experiencias:** tabla de roles.
5. **Flujo general:** diagrama de pasos del reclutador y el candidato.
6. **Panel del reclutador:** publicar y administrar vacantes.
7. **Experiencia del candidato:** feed, detalle y postulación con CV.
8. **Match automático:** cómo se calcula y por qué ordena a los candidatos.
9. **Seguimiento de estados:** los 4 estados y la confirmación.
10. **Evaluación profesional:** áreas, tiempo y funcionamiento.
11. **Resultados para el reclutador:** vista simple (Bajo/Medio/Alto) y vista avanzada (radar).
12. **Herramientas utilizadas:** tabla simplificada con iconos o logos.
13. **Seguridad y privacidad:** qué protege a cada usuario.
14. **Diseño:** estilo editorial, colores, modo oscuro y responsive.
15. **Estado y mejoras futuras:** qué está listo y qué sigue.
16. **Cierre y preguntas:** agradecimiento y enlace al repositorio.

> **Recomendación:** incluir capturas reales de la aplicación en las diapositivas 6, 7, 8, 11 y 14. Tomarlas con datos de prueba, **sin información personal real**.

---

## 13. Guía de estilo para la presentación

- Que **imite el estilo de la propia aplicación**: fondo crema (`#f7f6f3`), texto casi negro cálido (`#1a1614`), un único acento chartreuse (`#e2e67d`).
- Títulos en **Bricolage Grotesque** y texto en **Geist** (ambas en Google Fonts); si no es posible, usar una sans-serif limpia.
- **Sin sombras ni degradados**; separadores con líneas punteadas finas.
- **Máximo 5 líneas por diapositiva**, con cifras grandes cuando ayuden (por ejemplo: "11 áreas", "165 preguntas", "5 min por área").
- Usar diagramas simples para el flujo y para el radar de resultados.
- Evitar jerga técnica en las diapositivas; dejarla para las notas del orador si hace falta.
