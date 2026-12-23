# Agenda personal

App personal de organización semanal: agenda, entreno con registro de series y medidas corporales, menú y lista de la compra, repertorio de la banda y estudio para los trayectos.

## Cómo funciona

Es una web estática: un solo `index.html` con su CSS y su JavaScript, sin servidor ni base de datos.

**Los datos se guardan en el navegador del dispositivo** (`localStorage`), no en internet, salvo lo que se envíe con «Acceso de Claude» (más abajo). Cualquiera que abra la dirección web ve la app vacía: no hay nada suyo que consultar. A cambio, los datos no se sincronizan entre móvil y portátil y desaparecen si se borran los datos del navegador.

Para moverlos de un dispositivo a otro está el botón de datos (arriba a la derecha):

- **Exportar copia** descarga un `.json` con todo.
- **Importar y combinar** añade el contenido del archivo y sustituye las semanas que coincidan.
- **Restaurar** reemplaza todo lo del dispositivo por el archivo. Es lo que se usa al cambiar de móvil.

## Instalar en el móvil

Abrir la web en Chrome y elegir «Añadir a pantalla de inicio». Queda como una app y funciona sin conexión, porque el `sw.js` guarda en caché la pantalla completa.

## Archivos

| Archivo | Para qué |
|---|---|
| `index.html` | La app entera |
| `manifest.webmanifest` | Nombre, icono y colores al instalarla |
| `sw.js` | Service worker: funcionamiento sin conexión |
| `icon-*.png` | Iconos de la app |
| `img/ejercicios/*.svg` | Un muñeco por ejercicio con sus posiciones. Sale en Entreno si el ejercicio del plan trae `"figura":"<archivo>.svg"` |
| `img/*.webp` | Paisajes de cabecera, generados con código |
| `datos-iniciales.json` | Carga inicial de datos (no se sube al repositorio) |

## Privacidad

`datos-iniciales.json` y cualquier `.json` exportado quedan fuera del repositorio mediante `.gitignore`. El repositorio no debe contener agendas, menús ni registros: solo el código.

## Objetivos en el .json

```
"objetivos":{"condiciones":"","condicionesMod":"<ISO>","lista":[{
  "id":"","titulo":"","area":"entreno|cuerpo|alimentacion|estudio|banda|habito",
  "mide":"manual|medida|sesiones|hito","campo":"peso|grasa|cintura…",
  "inicio":50,"meta":80,"unidad":"kg","fecha":"AAAA-MM-DD","nota":"","principal":true,
  "estado":"activo|pausado|conseguido","creado":"AAAA-MM-DD","mod":"<ISO>",
  "registros":[{"fecha":"AAAA-MM-DD","valor":65}]}]}
```

`campo` solo acompaña a `medida`; `inicio`, a `manual` y `medida`; `hito` no lleva `meta`. Al combinar copias, cada objetivo se empareja por `id`, gana el `mod` más reciente y los registros se unen por fecha.

«Copiar para Claude» genera el mismo formato con `"tipo":"para-claude"`: objetivos, últimas 12 mediciones y entrenos desde hace tres semanas hasta la próxima, más `progreso` con el valor actual y el avance (de 0 a 1) de cada objetivo. No lleva agenda, menú, gastos, estudio ni banda.

### Envío automático

En Objetivos › «Acceso de Claude» se conecta un repositorio **privado** con una clave de GitHub (fine-grained, solo ese repositorio, permiso Contents de lectura y escritura). Desde entonces la app escribe ahí `objetivos.json`, con el contenido de «Copiar para Claude», tres segundos después de cada cambio y al abrirse. Va en un solo sentido, de la app a GitHub, y está pensado para conectar un único dispositivo.

La clave se guarda en `localStorage` bajo `semana-serrana.sync`, separada de los datos: no sale en las copias exportadas. La app rechaza los repositorios públicos.

## Publicación

GitHub Pages sirve la carpeta tal cual, sin compilar nada. Rama `main`, carpeta raíz.

## Navegación

El título de la cabecera es un desplegable: lista todas las secciones con lo que pasa hoy en cada una y deja saltar directamente a cualquier apartado (Agenda › Mes, Entreno › Medidas, Estudio › Calendario…).

El botón «+» abre el **apunte rápido**: se escribe en lenguaje normal («dentista jueves a las 17:30», «comprar café y leche», «entrega práctica 3 el 20 nov») y la app decide si es un evento, algo de la compra, una entrega o un audio, con su fecha y su hora. Se interpreta en el dispositivo, sin servidor.

## Secciones

- **Hoy**: los bloques del día, con el que está en curso resaltado, las comidas y el entreno.
- **Agenda**: la semana por días, reparto de horas y edición manual de bloques.
- **Entreno**: plan de la semana con registro de series, medidas antropométricas con su evolución, y resumen mensual de entrenamientos y medidas.
- **Objetivos**: metas con fecha y avance, y condiciones para los entrenos. Un objetivo se mide con un número apuntado a mano, con una medida corporal, con los entrenos hechos por semana o como conseguido/no conseguido.
- **Comida**: menú de cinco comidas y lista de la compra, a la que se pueden añadir productos a mano.
- **Banda**: ensayos de la semana y repertorio, con comentarios por marcha.
- **Estudio**: podcasts recomendados de la semana y biblioteca, con comentarios en cada uno.

El nombre de la carpeta y del repositorio sigue siendo `semana-serrana`, que era el nombre anterior de la app. Cambiarlo obligaría a cambiar también la dirección web.
