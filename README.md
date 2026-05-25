# ⛏️ Pasadizos de la Basílica: Un viaje subterráneo

**Género:** Exploración en primera persona / Aventura / Mundo abierto tipo Minecraft

---

## 👥 Integrantes

- Edward Mancero, Matias Romero, Patrick Goyes, Alex Montero

---

## 🎮 Descripción del proyecto

Este proyecto es una adaptación del repositorio de código abierto **Minecraft4Unity** de paternostrox. Sobre esa base, se construyó un entorno de **cuevas y pasadizos subterráneos** inspirados en la leyenda de los túneles coloniales que conectan las iglesias del Centro Histórico de Quito, específicamente la **Basílica del Voto Nacional**.

El jugador controla a un **enano explorador** que recorre cavernas oscuras, iluminadas tenuemente por luces cálidas, con una atmósfera de misterio y descubrimiento.

---

## 🕹️ Controles

| Acción | Tecla |
|--------|-------|
| Moverse | `WASD` |
| Mirar alrededor | `Mouse` |
| Romper bloque | `Click izquierdo` |
| Colocar bloque | `Click derecho` |
| Abrir inventario | `E` |

---

## 🧱 Assets utilizados

### 5 bloques con materiales configurados
- **Brick** (ladrillo)
- **Stone** (piedra)
- **Magic** (bloque místico)
- **Dirt** (tierra)
- **Grass** (césped)

> Los bloques Dirt y Grass fueron creados a partir de duplicados de los originales y se les ajustó su material para diferenciarlos visualmente. Todos se encuentran en la carpeta `Assets/Items/Blocks`.

### Generación de terreno
- Sistema procedural basado en **Simplex Noise**
- Dividido en **chunks** para optimización
- El terreno genera cuevas y pasadizos, evocando los túneles coloniales de Quito

---

## 💡 Iluminación

| Tipo de luz | Función |
|-------------|---------|
| `Directional Light` | Luz principal (simula el sol filtrado) |
| `Point Light` (PuntoLuzExtra) | Luz cálida tipo antorcha |
| `Spot Light` (FocoExtra) | Luz fría direccional para contrastar |

---

## 🎨 Post-procesamiento

Se configuraron los siguientes efectos en el objeto `PostProcessing` de la escena:

| Efecto | Función |
|--------|---------|
| **Bloom** | Brillo en las luces, sensación de resplandor |
| **Vignette** | Oscurece los bordes, enfoca la atención al centro |
| **Color Grading** | Ajuste de saturación y contraste para atmósfera misteriosa |

---

## 🧙 Personaje

El jugador está representado por un **enano** (personaje de fantasía), lo que refuerza la temática de exploración subterránea y minería. El control es en **primera persona**, con cámara y movimiento fluidos.

---

## 🏛️ Inspiración cultural

La ambientación se basa en los **pasadizos coloniales del Centro de Quito**, específicamente las leyendas de túneles que conectan iglesias como la Basílica del Voto Nacional. La idea es evocar la sensación de caminar bajo tierra, descubriendo estructuras antiguas y misterios ocultos.

---

## 🛠️ Instrucciones para abrir el proyecto

1. Clonar este repositorio o descargar el ZIP
2. Abrir con **Unity 2022.3.7f1 LTS** o superior
3. En Unity Hub, agregar el proyecto desde la carpeta descargada
4. Una vez abierto, ir a `Assets/Scenes/VoxelWorld.unity`
5. Hacer doble clic en la escena y presionar el botón **Play** ▶️

> La primera apertura puede tardar unos minutos mientras Unity regenera la carpeta `Library`.

---

## 📦 Tecnologías utilizadas

- Unity 2022.3.7f1 LTS
- Post-processing Stack
- Simplex Noise para generación procedural
- Greedy Meshing para optimización
- Atlas Shader para texturas

---

## 🙏 Agradecimientos

- Repositorio de: por paternostrox
- Inspiración cultural: Pasadizos coloniales de Quito
- Universidad / curso: [Nombre de tu universidad/materia]
-El proyecto fue inspirado en un proyecto subido de un foro de codigo libre incompleto y adaptamos a nuestros requerimientos
---

## 📌 Estado del proyecto

✅ Terreno 3D procedural  
✅ 5 assets con materiales  
✅ Iluminación (Directional + Point + Spot)  
✅ Post-procesamiento (Bloom, Vignette, Color Grading)  
✅ Navegación en primera persona  
✅ Documentación completa  
✅ Repositorio público

---

## 📄 Licencia

Proyecto educativo basado en código abierto.