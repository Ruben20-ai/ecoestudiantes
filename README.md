# EcoEstudiantes (GitHub Pages)
Sitio estático para estudiantes de Economía. Incluye secciones de recursos, calculadoras básicas (inflación, PIB, elasticidad y CAGR), biblioteca y blog.

## Estructura
- `index.html` — Página principal (todo en un archivo).

## Cómo publicarlo en GitHub Pages (sin usar consola)
1. Crea una cuenta en https://github.com (si no tienes).
2. Haz clic en **New repository** (Nuevo repositorio).
3. Ponle un nombre, por ejemplo: `ecoestudiantes`. Marca **Public**.
4. Crea el repositorio con **Create repository**.
5. Sube el archivo `index.html`:
   - Presiona **Add file → Upload files**.
   - Arrastra `index.html` aquí y pulsa **Commit changes**.
6. Activa GitHub Pages:
   - Ve a **Settings → Pages** (en el menú lateral izquierdo).
   - En **Build and deployment → Source**, elige **Deploy from a branch**.
   - En **Branch** selecciona `main` y la carpeta `/ (root)`.
   - Guarda (Save).
7. Espera a que aparezca el enlace del sitio (se verá algo como `https://TU-USUARIO.github.io/ecoestudiantes`).

### Actualizar el sitio
- Modifica `index.html` y repite **Add file → Upload files** → **Commit changes**.
- La actualización se reflejará tras unos segundos.

### Errores comunes
- **404 o sitio no aparece**: confirma que el repositorio es **Public** y que activaste Pages desde `main` y `/ (root)`.
- **Página en blanco**: revisa que el archivo se llama **index.html** (extensión `.html`).
- **Cambios no se ven**: actualiza con `Ctrl + F5` (limpia caché).

### Personalización rápida
- Cambia el título en `<title>` y el encabezado del logo.
- En la sección **Recursos**, edita o añade tus enlaces (BCE, INEC, etc.).
- En **Contacto**, reemplaza `ecoestudiantes@ejemplo.com` por tu correo.
