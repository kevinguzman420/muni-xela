# 🚀 Instrucciones para Subir a GitHub

## Paso 1: Crear el repositorio en GitHub

1. Ve a https://github.com/new
2. Nombre del repositorio: `muni-xela-demo`
3. Descripción: "Demo - Plataforma Digital Municipalidad de Quetzaltenango"
4. Selecciona **Público**
5. **NO** agregues README, .gitignore ni licencia (ya están en el proyecto)
6. Click en "Create repository"

## Paso 2: Subir el proyecto

Desde la carpeta del proyecto, ejecuta:

```bash
# Inicializar Git
git init

# Agregar todos los archivos
git add .

# Hacer el primer commit
git commit -m "Initial commit: Plataforma Digital Muni Xela - Fase 1"

# Agregar el repositorio remoto (reemplaza TU-USUARIO)
git remote add origin https://github.com/TU-USUARIO/muni-xela-demo.git

# Renombrar la rama a main
git branch -M main

# Subir al repositorio
git push -u origin main
```

## Paso 3: Configurar GitHub Pages (Opcional)

### Opción A: GitHub Actions (Recomendado para Astro)

1. Ve a tu repositorio en GitHub
2. Settings > Pages
3. Source: "GitHub Actions"
4. Crea el archivo `.github/workflows/deploy.yml`:

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [ main ]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      
      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: 20
      
      - name: Install dependencies
        run: npm install
      
      - name: Build
        run: npm run build
      
      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: ./dist

  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

5. Guarda el archivo y haz push
6. El sitio estará en: `https://TU-USUARIO.github.io/muni-xela-demo`

### Opción B: Netlify (Más fácil)

1. Ve a https://app.netlify.com
2. "Add new site" > "Import an existing project"
3. Conecta tu repositorio de GitHub
4. Build command: `npm run build`
5. Publish directory: `dist`
6. Click "Deploy"

## Paso 4: Actualizar configuración (si usas GitHub Pages)

Edita `astro.config.mjs`:

```javascript
import { defineConfig } from 'astro/config';

export default defineConfig({
  site: 'https://TU-USUARIO.github.io',
  base: '/muni-xela-demo',
});
```

Haz commit y push de los cambios.

## 📝 Comandos útiles

```bash
# Ver estado
git status

# Agregar cambios
git add .

# Hacer commit
git commit -m "Mensaje descriptivo"

# Subir cambios
git push

# Ver repositorio remoto
git remote -v

# Ver ramas
git branch
```

## 🎉 ¡Listo!

Tu proyecto ahora está en GitHub y puedes compartir el enlace:
- Repositorio: `https://github.com/TU-USUARIO/muni-xela-demo`
- Demo live: `https://TU-USUARIO.github.io/muni-xela-demo` (si configuraste Pages)
