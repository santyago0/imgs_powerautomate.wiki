
# Guía : Vite + jQuery + DataTables con despliegue en GitHub Pages

Esta guía le permitirá crear una aplicación con **Vite**, **jQuery** y **DataTables**, y publicarla fácilmente usando **GitHub Pages**.

---

## Paso 1: Crear el proyecto con Vite

```bash
npm create vite@latest app01 -- --template vanilla
cd app01
npm install
```

---

## Paso 2: Instalar jQuery y DataTables

```bash
npm install jquery datatables.net datatables.net-dt
```

---

## Paso 3: Estructura recomendada del proyecto

```
app01/
├── index.html
├── src/main.js
├── vite.config.js
├── public/
│   └── dataTables.dataTables.min.css
├── package.json
└── node_modules/
```

---

## Paso 4: Crear el contenido de los archivos

### `index.html`

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <title>Tabla con jQuery y DataTables</title>
  <link rel="stylesheet" href="/dataTables.dataTables.min.css" />
</head>
<body>
  <h1>Tabla con jQuery y DataTables</h1>
  <table id="tabla-ejemplo" class="display">
    <thead>
      <tr><th>Nombre</th><th>Edad</th></tr>
    </thead>
    <tbody>
      <tr><td>Ana</td><td>21</td></tr>
      <tr><td>Luis</td><td>22</td></tr>
    </tbody>
  </table>
  <script type="module" src="src/main.js"></script>
</body>
</html>
```

---

### `main.js`

```js
import $ from 'jquery';
import dt from 'datatables.net-dt';

$(document).ready(function () {
  $('#tabla-ejemplo').DataTable();
});
```

---

### `vite.config.js`

* Este archivo se debe crear en la raíz de la carpeta

```js
import { defineConfig } from 'vite';

export default defineConfig({
  base: '/app01/',
});
```

---

## Paso 5: Agregar hoja de estilo de DataTables

* Copie el archivo CSS desde `node_modules` a `public/`:
* Si la carpeta public existe, no usar el mkdir

```bash
mkdir public
cp node_modules/datatables.net-dt/css/dataTables.dataTables.min.css public/
```

---

## Paso 6: Configurar scripts para desplegar

### Instalar `gh-pages`

```bash
npm install --save-dev gh-pages
```

### En `package.json`, agregue:

```json
"scripts": {
  "dev": "vite",
  "build": "vite build",
  "preview": "vite preview",
  "deploy": "gh-pages -d dist"
}
```

---

## Paso 7: Desplegar en GitHub Pages

### Crear un proyecto en GitHub con el mismo nombre del proyecto creado con Vite

### Inicialice el repositorio

```bash
git init
git add .
git commit -m "Proyecto Vite con jQuery y DataTables"
git remote add origin https://github.com/usuario/app01.git
git branch -M main
git push -u origin main
```

> Reemplace `usuario` con su nombre de usuario en GitHub.

---

### Compile y despliegue

```bash
npm run build
npm run deploy
```

---

## 🌐 Paso 8: Configurar GitHub Pages

1. Vaya a `Settings > Pages` en GitHub
2. Seleccione la rama `gh-pages`
3. Use la carpeta raíz `/`

Su app estará disponible en:

```
https://usuario.github.io/app01/
```

---

## ✅ Resultado final

- jQuery funcionando
- DataTables con estilos aplicados
- Página disponible en línea

---
