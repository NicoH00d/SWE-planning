# SWE-planning

Guía web interactiva de **planeación de sistemas de software**, construida a partir del curso *Planeación de Sistemas de Software: DAD, CMMI y PMI*. No es la presentación puesta en una página: el contenido se reescribió con diagramas animados, ejemplos y temas que la presentación original no cubría.

> Una sola página estática. No hay build, framework ni dependencias.

## Qué incluye

- **20 capítulos**: los 15 del curso original y 5 nuevos sobre temas que suelen faltar en la práctica.
- **Diagramas SVG animados**: se dibujan al hacer scroll y algunos tienen animación continua, como el flujo Kanban, el pipeline de liberación y la cola de PRs.
- **Interactivos**: rueda de principios de DA, escalera de madurez de CMMI, selector de ciclos de vida, ley de Little, zoom del modelo C4 y slider de 4+1.
- **15 plantillas en Markdown** con botón de copiar: historia de usuario, DoR/DoD, ADR, registro de riesgos, postmortem, modelo de amenazas, plantilla de PR y otras. Aparecen al final del capítulo que les corresponde y también juntas al final de la página.
- **Test de opción múltiple** (`test.html`) con 306 preguntas (204 difíciles y 102 normales), en orden aleatorio y con filtro por capítulo.
- **Español e inglés**, **modo claro (beige) y oscuro**, **buscador** (`Ctrl K`) e índice de capítulos.
- **Accesible**: respeta `prefers-reduced-motion`, se puede usar con teclado y funciona en móvil.

## Capítulos

| # | Capítulo | # | Capítulo |
|---|---|---|---|
| 1 | Equipos de alto desempeño | 11 | Verificación (DoR y DoD) |
| 2 | Resultados repetibles (CMMI) | 12 | Midiendo equipos ágiles |
| 3 | WoW: forma de trabajo | 13 | Coordinando el trabajo del día (Kanban, WIP, Little) |
| 4 | Ciclos de vida y estimación | 14 | Verificación y validación |
| 5 | Visión, backlog y stakeholders | 15 | Mejora continua |
| 6 | Estrategias de documentación | 16 | Configuración y liberaciones ✦ |
| 7 | Estrategia técnica y modelo C4 | 17 | Operar lo que se liberó ✦ |
| 8 | Decisiones y conflictos | 18 | Seguridad y privacidad ✦ |
| 9 | Cómo trabajar mejor juntos | 19 | IA en el desarrollo ✦ |
| 10 | Estado del proyecto y valor ganado | 20 | Trabajo entre varios equipos ✦ |

✦ Capítulo nuevo, no incluido en el curso original.

## Estructura

```
index.html            Guía completa: HTML, CSS y JS en un solo archivo
test.html             Test de opción múltiple
apple-touch-icon.png  Ícono para iOS (el favicon va dentro del HTML)
vercel.json           URLs limpias y caché sin almacenamiento largo
```

Cómo funciona por dentro:

- **Diagramas**: SVG en línea. Un `IntersectionObserver` agrega la clase `.in` y las animaciones son de CSS (`stroke-dasharray`, `scale`, `opacity`). Las animaciones continuas usan `requestAnimationFrame` y se pausan fuera de pantalla.
- **Idiomas**: el español es el texto base. El inglés sale de un diccionario por nodo de texto (`const T`), de atributos `data-en` en los textos de SVG y de pares `<span class="es">` / `<span class="en">` en las secciones nuevas. La elección se guarda en `localStorage`.
- **Tema**: variables CSS con `light-dark()`, controladas por `data-theme` en `<html>`.

## Correr en local

Basta con abrir `index.html` en el navegador. Para probarlo con servidor:

```bash
npx serve .
# o
python3 -m http.server 8000
```

## Desplegar

Es un sitio estático, así que funciona en cualquier hosting (Vercel, Netlify, GitHub Pages, S3). En Vercel se importa el repo con el preset **Other**, sin comando de build ni directorio de salida, y cada push a `main` se despliega solo.

## Fuentes

- Scott Ambler y Mark Lines, *Choose Your WoW!* y la documentación de Disciplined Agile de PMI.
- ISACA, *CMMI Model V3.0*.
- PMI, *PMBOK Guide*.
- Simon Brown, *The C4 model for visualising software architecture*.
- Matthew Skelton y Manuel Pais, *Team Topologies*.
- Henrik Kniberg, analogía de la patineta a la moto (MVP incremental).
- OWASP Top 10 y modelo STRIDE de Microsoft.

El material de los capítulos 1 a 15 proviene del curso. Las secciones marcadas como complemento y los capítulos 16 a 20 son contenido agregado.
