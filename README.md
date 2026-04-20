# Entre el Petróleo y la Vida — Cristo Petrolero

Proyecto de fotografía ambiental · Ambiente y Desarrollo Sostenible · Corte 2 · 2026

---

## 📁 Estructura del proyecto

```
cristo-petrolero/
├── index.html        ← página principal
├── style.css         ← todos los estilos
├── script.js         ← scroll suave
├── .gitignore
├── README.md
└── imagenes/
    ├── foto1.png     ← "El Contraste" (reemplaza con tu foto)
    ├── foto2.png     ← "El Agua Enferma" (reemplaza con tu foto)
    └── foto3.png     ← "Fe y Petróleo" (reemplaza con tu foto)
```

---

## 🖼️ Cómo agregar tus fotos

1. Abre la carpeta **`imagenes/`**
2. Copia tus 3 fotos ahí
3. Renómbralas exactamente así:
   - `foto1.png` → Vista panorámica (El Contraste)
   - `foto2.png` → Nivel del agua (El Agua Enferma)
   - `foto3.png` → Estatua con refinería de fondo (Fe y Petróleo)

> También puedes usar `.jpg` o `.jpeg` — solo cambia la extensión en `index.html`
> en las líneas donde dice `src="imagenes/foto1.png"`, etc.

---

## 🚀 Subir a GitHub

```bash
# 1. Inicia git en la carpeta del proyecto
git init

# 2. Agrega todos los archivos
git add .

# 3. Primer commit
git commit -m "primer commit - proyecto cristo petrolero"

# 4. Crea un repositorio en https://github.com/new
#    (sin README, sin .gitignore — ya los tenemos)

# 5. Conecta y sube
git remote add origin https://github.com/TU_USUARIO/cristo-petrolero.git
git branch -M main
git push -u origin main
```

---

## ▲ Desplegar en Vercel (gratis)

1. Ve a [vercel.com](https://vercel.com) e inicia sesión con tu cuenta de GitHub
2. Clic en **"Add New Project"**
3. Selecciona el repositorio `cristo-petrolero`
4. Vercel lo detecta automáticamente como HTML estático
5. Clic en **"Deploy"** — listo ✅

Tu sitio quedará en una URL como:
`https://cristo-petrolero.vercel.app`

Cada vez que hagas `git push`, Vercel actualiza el sitio automáticamente.

---

Trabajo académico · Uso estrictamente educativo
