# 💆 Estética App

App de gestión para profesionales de estética médica. Registra tratamientos, fichas de pacientes con fotos, análisis financiero y recordatorios de retoque.

## Funcionalidades

- **Registro de tratamientos**: botox/dysport por marca y unidades, suministros, precio cobrado, costo del producto, lugar y costo de arriendo
- **Ficha de paciente**: historial completo, fotos, resumen financiero
- **Agenda**: alertas automáticas de retoque (3, 4, 6 meses según paciente), calendario próximos 90 días
- **Finanzas**: análisis de margen por sesión, por producto, por mes y por lugar
- **Exportar a CSV**: para abrir en Excel o Google Sheets

## Deploy en Netlify (gratis)

### Paso 1: Subir a GitHub

```bash
# En tu computador, crea una carpeta con estos archivos y ejecuta:
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/estetica-app.git
git push -u origin main
```

### Paso 2: Conectar con Netlify

1. Ve a [netlify.com](https://netlify.com) y crea cuenta gratis
2. Click en **"Add new site"** → **"Import an existing project"**
3. Conecta tu cuenta de GitHub
4. Selecciona el repositorio `estetica-app`
5. Netlify detectará automáticamente la configuración:
   - **Build command**: `npm run build`
   - **Publish directory**: `dist`
6. Click **"Deploy site"**

En ~2 minutos tendrás una URL tipo `https://tu-app.netlify.app` que funciona en iPhone/Android en Chrome y Safari.

### Actualizar la app

Cada vez que hagas cambios:
```bash
git add .
git commit -m "Cambios"
git push
```
Netlify redeploya automáticamente.

## Uso local (desarrollo)

```bash
npm install
npm run dev
```

## Datos

Los datos se guardan en `localStorage` del navegador del dispositivo. Para no perder datos al limpiar el navegador, usa la función **Exportar CSV** regularmente desde la sección Finanzas.

> **Tip**: En iPhone/Safari, ve a la URL de tu app → icono compartir → "Agregar a pantalla de inicio" para tenerla como app nativa.
