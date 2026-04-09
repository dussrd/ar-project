# 🌐 WebAR - Mis Modelos 3D

Entorno WebAR con **AR.js + A-Frame** que permite cargar y visualizar tus propios modelos GLB/GLTF sobre superficies planas desde el celular, sin instalar ninguna app.

---

## 📁 Estructura del proyecto

```
ar-project/
├── index.html
├── README.md
└── assets/
    └── models/
        ├── modelo1.glb   ← tus archivos van aquí
        ├── modelo2.glb
        └── ...
```

---

## ➕ Cómo agregar tus propios modelos

### 1. Prepara el archivo GLB
- Formato recomendado: **GLB** (binario, todo en un solo archivo)
- Si tienes un FBX o OBJ, conviértelo gratis en [https://www.online3dviewer.com](https://www.online3dviewer.com) o en Blender
- Peso recomendado: menos de **10 MB** para que cargue rápido en móvil

### 2. Súbelo al repositorio
1. En GitHub, entra a la carpeta `assets/models/`
2. Clic en **Add file → Upload files**
3. Arrastra tu `.glb` y haz commit

### 3. Regístralo en el código
Abre `index.html` y busca esta sección (alrededor de la línea 170):

```javascript
const MODELS = [
  {
    name: "Mi Modelo 1",        // Nombre que aparece en pantalla
    file: "assets/models/modelo1.glb",  // Ruta al archivo
    icon: "📦",                 // Emoji decorativo
    scale: "1 1 1",             // Escala inicial (X Y Z)
    position: "0 0 0"           // Posición relativa
  },
  // ← Agrega aquí otro objeto con el mismo formato
];
```

Agrega una entrada por cada modelo que quieras mostrar.

---

## 🚀 Despliegue en GitHub Pages

1. Sube todos los archivos al repositorio (respetando la estructura de carpetas)
2. Ve a **Settings → Pages**
3. Source: **Deploy from a branch** → Branch: **main / (root)** → Save
4. Tu URL: `https://TU_USUARIO.github.io/ar-project/`

---

## 📱 Uso

1. Abre la URL en **Chrome** desde tu celular
2. Permite acceso a la cámara
3. Selecciona un modelo de la lista
4. Clic en **Iniciar AR**
5. Apunta a una superficie plana e iluminada

## 🎮 Controles en AR

| Botón | Función |
|-------|---------|
| ➕ | Aumentar tamaño |
| ➖ | Reducir tamaño |
| ⟳ Reset | Restaurar tamaño y posición original |
| 🔙 Modelos | Volver al selector |

---

## 🛠️ Tips para mejores resultados

- **Iluminación:** buena luz ambiente, evita superficies muy brillantes
- **Superficie:** texturizada funciona mejor que lisa/blanca
- **Modelo:** si el objeto aparece muy grande o pequeño, ajusta el `scale` en el array `MODELS`
- **Orientación:** mueve el celular lentamente al inicio para que AR.js detecte la superficie

## 🔗 Recursos para conseguir modelos GLB gratuitos

- [Sketchfab](https://sketchfab.com/search?features=downloadable&sort_by=-likeCount&type=models) — Miles de modelos descargables
- [Google Poly Archive](https://poly.pizza/) — Modelos simples y ligeros
- [Quaternius](https://quaternius.com/) — Packs gratuitos de assets
