# Corpus: anatomía humana en 3D

Atlas interactivo de anatomía humana en 3D, para celular y computadora. Funciona en el navegador, se puede instalar como app y sigue funcionando sin conexión después de la primera visita.

## Qué incluye

- **Cuerpo real:** 27 modelos del Atlas de Referencia Humano (HRA) colocados en el mismo cuerpo, con más de 600 partes que se pueden tocar y su nombre en español y en inglés.
- **Casos clínicos reales:** tumor de células germinales con metástasis, corazón y arterias con calcio, y vasos del cerebro en un ataque cerebral, reconstruidos de tomografías de pacientes anonimizados.
- **Esqueleto del tronco** (costillas, esternón, clavículas, omóplatos, columna y pelvis) tomado de una tomografía real y ajustado al cuerpo del atlas.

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
| `models/heart.glb` | Modelo 3D realista del corazón |
| `models/hra/` | Órganos del cuerpo real (Atlas de Referencia Humano) |
| `models/casos/` | Modelos de casos clínicos |
| `.nojekyll` | Hace que GitHub Pages sirva los archivos tal cual |

## Tecnología

- [three.js](https://threejs.org/) r128 para el 3D, cargado desde cdnjs y jsDelivr.
- Las vistas detalladas animadas (corazón por dentro, pulmones, cerebro, riñones y ginecología) se generan con código.
- Los modelos del cuerpo real se simplificaron con [glTF Transform](https://gltf-transform.dev/) para que carguen rápido en celulares.

## Créditos y licencias de los modelos 3D

- **`models/hra/`**: Human Reference Atlas, HuBMAP CCF 3D Reference Object Library (Visible Human Female, v1.2). Licencia [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Repositorio: https://github.com/hubmapconsortium/ccf-3d-reference-object-library. Modificados: simplificados y comprimidos para la web.
  Cita: Browne, K., Herr II, B. W., Quardokus, E., Bueckle, A., Börner, K. *HuBMAP CCF 3D Reference Object Library*. Human Reference Atlas.
- **`models/heart.glb`**: corazón descargado de NIH 3D (https://3d.nih.gov/). Confirma su licencia en la página del modelo.
- **`models/casos/germinal.glb`**: caso PSC0042, tumor de células germinales con metástasis, descargado de NIH 3D. Confirma su licencia en la página del modelo y da el crédito que indique. Fue simplificado para la web.
- **`models/casos/cm0114.glb`**: modelo CM0114 de NIH 3D (tomografía de tórax y abdomen). Se usa como segundo caso clínico y como esqueleto del tronco. Confirma su licencia en la página del modelo. Fue convertido de X3D a GLB y simplificado.
- **Modelos realistas de pulmones, cerebro, riñón y estómago** (`models/lung_real.glb`, `models/brain_real.glb`, `models/kidney_real.glb`, `models/stomach_real.glb`): descargados por el autor de bibliotecas públicas de modelos 3D y simplificados para la web. Confirma la licencia de cada uno en su página de origen y da el crédito que pida (los modelos de Sketchfab suelen pedir atribución).
- **`models/hra_m/`**: cuerpo masculino del Atlas de Referencia Humano (HuBMAP CCF, VH Male v1.2), licencia CC BY 4.0. Se elige con el botón Mujer / Hombre o con `?cuerpo=hombre` en la dirección.
- **`models/head.glb`** (cabeza con cráneo, ojos y dientes) y **`models/encefalo.glb`** (encéfalo y médula espinal): aportados por el autor desde bibliotecas públicas de modelos 3D. Confirma su licencia en la página de origen.
- **Ojos (`models/hra/eye_*.glb`, `models/hra_m/eye_*.glb`)**: Atlas de Referencia Humano, CC BY 4.0.
- **`models/prostate.glb`**: próstata del cuerpo masculino del Atlas de Referencia Humano (HuBMAP), licencia CC BY 4.0.
- **`models/casos/stroke.glb`**: vasos del cerebro de un caso de ataque cerebral, de NIH 3D. Confirma su licencia en la página del modelo. Fue simplificado para la web.

## Aviso

El contenido es educativo y no reemplaza la consulta con un profesional de la salud.
