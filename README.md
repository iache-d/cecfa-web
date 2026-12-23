# CECFA — Sitio web

Sitio institucional de la **Coordinadora de Estudiantes de Ciencias Físicas y Astronómicas**,
organización nacional de estudiantes de pregrado en Chile que organiza congresos, workshops y
conversatorios de divulgación científica.

> 🚧 **En desarrollo.** La estructura y el diseño están terminados; seguimos completando los
> contenidos.

---

## Estructura

Sitio estático, sin frameworks ni proceso de compilación: HTML, CSS y JavaScript sin
dependencias. Se sirve tal cual desde cualquier alojamiento estático.

| Página | Contenido |
|---|---|
| `index.html` | Portada: presentación, estadísticas, historia de los congresos, reseñas e inscripciones |
| `nosotros.html` | Qué es la organización y cómo funciona |
| `miembros.html` | Directiva, comisión de ética, representantes, colaborantes y seniors |
| `universidades.html` | Casas de estudio participantes |
| `ponentes.html` | Quienes han expuesto en los eventos, con buscador |
| `eventos/` | Una página por cada congreso y workshop |
| `noticias.html` | Novedades internas y de divulgación científica |
| `contacto.html` | Vías de contacto y documentos |
| `404.html` | Página de error |

```
css/styles.css      Hoja de estilos completa, con temas día y noche
js/main.js          Toda la interactividad del sitio
js/tema.js          Aplica el tema día o noche antes de dibujar la página
img/                Recursos gráficos
```

---

## Interactividad

Todo está implementado a mano en [`js/main.js`](./js/main.js), sin librerías externas:

| Función | Descripción |
|---|---|
| **Campo de estrellas** | Canvas con estrellas en coordenadas de *página*, no de pantalla: al hacer scroll se recorre el cielo. Cada estrella tiene su propio parpadeo y deriva. |
| **Phi orbital** | Logo SVG con dos órbitas que giran a velocidad crucero y aceleran suavemente al pasar el cursor, con el símbolo meciéndose sobre su base. |
| **Scroll suave** | Implementado con `requestAnimationFrame` y una curva de suavizado cúbica, descontando la altura de la barra de navegación. |
| **Revelado al scroll** | `IntersectionObserver` que muestra cada sección al entrar en pantalla. |
| **Contadores animados** | Las cifras de la portada suben desde cero al hacerse visibles. |
| **Cuenta regresiva** | Lee la fecha del atributo `data-deadline` y se actualiza cada segundo. |
| **Tema día / noche** | Preferencia guardada en `localStorage` y aplicada antes del primer pintado, para que no haya parpadeo al cargar. |

### Accesibilidad

El sitio respeta `prefers-reduced-motion`. Cuando el sistema operativo pide reducir el
movimiento, las estrellas se dibujan estáticas —sin parpadeo ni deriva, redibujándose solo al
hacer scroll—, las secciones aparecen ya visibles y los contadores muestran su valor final de
inmediato. La cuenta regresiva se mantiene, por tratarse de información y no de decoración.

---

## Ver el sitio localmente

No requiere instalación. Basta servir la carpeta con cualquier servidor estático:

```bash
python -m http.server 8080
```

Y abrir [http://localhost:8080](http://localhost:8080).

> Abrir los archivos con doble clic (`file://`) también funciona en su mayor parte, pero es
> preferible un servidor local para que las rutas se comporten igual que en producción.

---

## Tecnologías

HTML5 · CSS3 · JavaScript sin dependencias · Canvas API · IntersectionObserver
