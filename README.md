# Anatomía 3D

Atlas interactivo de anatomía humana en 3D, para celular y computadora. Funciona en el navegador, se puede instalar como app y sigue funcionando sin conexión después de la primera visita.

## Qué incluye

- **Cuerpo humano:** piel translúcida, esqueleto, vasos y órganos. Al tocar un órgano se abre su vista detallada.
- **Corazón:** latido, válvulas que se abren y cierran, flujo de sangre, sistema eléctrico y vista por dentro.
- **Pulmones:** respiración con diafragma, árbol bronquial, flujo de aire y vista ampliada de los alvéolos.
- **Cerebro:** lóbulos (con opción de colorearlos), cerebelo, tronco, estructuras internas y señales nerviosas animadas.
- **Riñones:** corte del riñón, vasos, uréter y una nefrona ampliada con sangre y orina en movimiento.
- **Ginecología:**
  - Anatomía de útero, trompas, ovarios, cuello uterino y vagina.
  - Ciclo menstrual día por día, con una gráfica de hormonas.
  - Fecundación e implantación animadas.
  - Embarazo de la semana 4 a la 40.
  - Quistes, tumores y otras enfermedades.
  - Estudios ginecológicos.
- **Evaluación:** exámenes de opción múltiple que se generan al azar en cada intento.
- **Realidad virtual:** modo visor para gafas tipo cardboard y WebXR para visores como Meta Quest.

## Cómo funcionan los exámenes

1. Abre **Examen**, elige los temas y la cantidad de preguntas (10, 15 o 20) y toca **Generar examen nuevo**.
2. Cada examen recibe un **código**, por ejemplo `K7Q2M-10-HLB`. El mismo código siempre produce el mismo examen.
3. Para aplicar el mismo examen a todo un grupo, el profesor genera uno y comparte el código. Cada estudiante lo escribe en **¿Te dieron un código?**.
4. Al terminar se muestran la calificación, la revisión de cada pregunta con su explicación y un botón para copiar los resultados.

El código tiene tres partes: cinco caracteres al azar, el número de preguntas y los temas (C cuerpo, H corazón, L pulmones, B cerebro, R riñones, G ginecología).

Los resultados se guardan solo en el dispositivo del estudiante. Para recogerlos, cada estudiante usa **Copiar resultados** y los envía al profesor.

## Publicar en GitHub Pages

1. Crea un repositorio nuevo en GitHub, por ejemplo `anatomia-3d`.
2. Sube todos los archivos de esta carpeta a la raíz del repositorio, incluido el archivo oculto `.nojekyll`.
3. En el repositorio entra a **Settings → Pages**.
4. En **Source** elige **Deploy from a branch**, la rama `main` y la carpeta `/ (root)`. Guarda.
5. En uno o dos minutos la app estará en `https://TU-USUARIO.github.io/anatomia-3d/`.

Con la línea de comandos:

```bash
git init
git add .
git commit -m "Anatomía 3D"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/anatomia-3d.git
git push -u origin main
```

## Instalar como app

- **Android (Chrome):** abre la página y toca **Instalar app** o **Agregar a la pantalla principal**.
- **iPhone (Safari):** toca **Compartir → Agregar a inicio**.
- **Computadora (Chrome o Edge):** usa el ícono de instalar en la barra de direcciones.

## Archivos

| Archivo | Para qué sirve |
| --- | --- |
| `index.html` | Toda la app: interfaz, modelos 3D y contenido |
| `manifest.webmanifest` | Nombre, colores e íconos para instalarla |
| `sw.js` | Guarda la app para usarla sin conexión |
| `icons/` | Íconos de la app |
| `.nojekyll` | Hace que GitHub Pages sirva los archivos tal cual |

## Tecnología

- [three.js](https://threejs.org/) r128 para el 3D, cargado desde cdnjs y jsDelivr.
- Los modelos se generan con código; no hay archivos 3D externos.
- Para cambiar a modelos anatómicos reales en formato `.glb`, se pueden cargar con `GLTFLoader` y conectarlos a las mismas funciones de selección, etiquetas e información.

## Aviso

El contenido es educativo y no reemplaza la consulta con un profesional de la salud.
