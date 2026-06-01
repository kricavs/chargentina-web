# CH Argentina — Guía de publicación en Vercel (vía GitHub)

Esta guía describe cómo dejar la web publicada con una URL temporal de Vercel
para revisión del cliente, sin costo y sin configurar hosting definitivo.

---

## Estructura del proyecto

```
ch-web/
├── index.html              ← Página principal (toda la web en un archivo)
├── catalogo/
│   └── CH-Catalogo-Tecnico.pdf   ← Catálogo técnico descargable
├── vercel.json             ← Configuración de Vercel (ya incluida)
├── .gitignore
└── DEPLOY.md               ← Esta guía
```

---

## Paso 1 — Crear repositorio en GitHub

1. Ir a [github.com/new](https://github.com/new)
2. Nombre del repositorio: `ch-argentina-web` (o el que prefieras)
3. Visibilidad: **Private** (recomendado para cliente)
4. No marcar ninguna opción adicional → clic en **Create repository**

---

## Paso 2 — Subir los archivos

**Opción A — Desde el navegador (más simple):**

1. En la página del repo recién creado, clic en **uploading an existing file**
2. Arrastrar todos los archivos de la carpeta `ch-web/` (incluyendo la subcarpeta `catalogo/`)
3. Escribir un mensaje de commit: `Primera versión web CH Argentina`
4. Clic en **Commit changes**

**Opción B — Desde terminal (si tenés Git instalado):**

```bash
cd ruta/a/ch-web
git init
git add .
git commit -m "Primera versión web CH Argentina"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/ch-argentina-web.git
git push -u origin main
```

---

## Paso 3 — Conectar con Vercel

1. Ir a [vercel.com](https://vercel.com) → Iniciar sesión con tu cuenta de GitHub
2. Clic en **Add New → Project**
3. Importar el repositorio `ch-argentina-web`
4. Configuración del proyecto:
   - **Framework Preset:** Other (sin framework, es HTML estático)
   - **Root Directory:** dejar en blanco (o `.`)
   - **Build Command:** dejar vacío
   - **Output Directory:** dejar vacío
5. Clic en **Deploy**

Vercel detecta automáticamente que es un sitio estático y lo publica en ~30 segundos.

---

## Paso 4 — URL temporal de revisión

Una vez desplegado, Vercel genera una URL del estilo:

```
https://ch-argentina-web.vercel.app
```

Esa URL es la que le enviás al cliente para revisión. Es pública, no requiere
login y funciona en cualquier dispositivo.

Cada vez que subís un cambio a GitHub, Vercel lo actualiza automáticamente
en minutos. No hay que hacer nada extra.

---

## Cuando esté listo el dominio definitivo

### Opción A — Dominio propio (chargentina.com.ar)

1. En el dashboard de Vercel → tu proyecto → **Settings → Domains**
2. Agregar `chargentina.com.ar` y `www.chargentina.com.ar`
3. Vercel muestra los registros DNS a configurar en el panel del registrador del dominio
4. Una vez propagado (2-24hs), la web queda en el dominio definitivo

### Opción B — Migrar a hosting tradicional

Si en el futuro prefieren hosting cPanel/Plesk, simplemente copiás
los archivos de la carpeta `ch-web/` al `public_html/` del servidor.
No hay dependencias de node ni base de datos — es HTML puro.

---

## Pendientes antes del lanzamiento definitivo

- [ ] Reemplazar `catalogo/CH-Catalogo-Tecnico.pdf` con la versión actualizada del catálogo (mismo nombre de archivo, misma ruta — la web no necesita ningún cambio)
- [ ] Crear casilla `info@chargentina.com.ar` — el formulario de contacto ya está configurado para esa dirección y se activa solo con el primer envío
- [ ] Actualizar `_next` en el formulario si el dominio definitivo cambia (línea ~960 del index.html)
- [ ] Agregar fotos reales de productos cuando estén editadas (reemplazar placeholders)
- [ ] Configurar dominio `chargentina.com.ar` en Vercel o migrar a hosting definitivo

---

## Formulario de contacto — cómo funciona

El formulario usa **FormSubmit.co**, un servicio gratuito sin registro ni backend.

**Activación (se hace sola):**
Cuando se envíe el primer formulario desde la web, FormSubmit enviará un
email de confirmación a `info@chargentina.com.ar`. Al hacer clic en ese
email, el formulario queda activado y todas las consultas llegan a esa casilla.

**Sin activación, los formularios no llegan** — pero la web funciona igual.
El usuario ve el mensaje de "enviando" correctamente.

---

*Generado por Claude · CH Argentina Web v1.0 · Mayo 2025*
