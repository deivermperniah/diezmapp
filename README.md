# diezmapp · Proyecto académico

Aplicación web para administrar sobres de diezmos, ofrendas, transferencias y reportes por iglesia.

🔗 Demo: https://diezmapp.vercel.app/

## Qué se puede hacer

- **Registrar sobres** de diezmo, pacto de amor y ofrendas por iglesia y fecha.
- **Validar montos**: el backend rechaza el guardado si el total no coincide con las transferencias.
- **Convertir bolívares a dólares** con la tasa oficial del BCV, consultada en el momento.
- **Gestionar miembros** de la iglesia activa.
- **Exportar reportes** en Excel, PDF y CSV.
- **Configurar** iglesias y ver la tasa del dólar vigente.

## Stack

- Frontend: Vue 3 + Vite + PrimeVue.
- Backend: Node.js + Express + PostgreSQL.
- Gestor de paquetes: pnpm.

## Estructura

```text
backend/
├── src/
│   ├── modules/     # iglesias, miembros, sobres, ofrendas, transferencias, reportes…
│   ├── config/      # Variables de entorno
│   ├── db/          # Pool y setup de la base de datos
│   ├── middlewares/ # Manejo de errores
│   └── services/    # Salud y conversión de moneda
frontend/
├── src/
│   ├── views/       # Dashboard, Miembros, Sobres, Reportes, Configuración, 404
│   ├── layouts/     # AppLayout (sidebar + barra superior)
│   ├── components/  # Componentes y diálogos reutilizables (ui/ para primitivos)
│   ├── services/    # Llamadas al backend
│   ├── api/         # Cliente HTTP (http.js)
│   ├── composables/ # Cálculo de montos del formulario de sobres
│   ├── router/      # Vue Router
│   ├── styles/      # Tema y estilos base
│   └── utils/       # Exportadores y utilidades de dinero/fechas
database/            # Esquema SQL
documents/           # Documentación del proyecto
```

## Puesta en marcha

PostgreSQL debe estar instalado y corriendo.

1. Instala dependencias:

   ```sh
   pnpm --dir backend install
   pnpm --dir frontend install
   ```

2. Configura el backend:

   ```sh
   cp backend/.env.example backend/.env
   pnpm --dir backend db:setup
   ```

3. Levanta backend y frontend:

   ```sh
   pnpm --dir backend dev
   pnpm --dir frontend dev --host 127.0.0.1
   ```

## Comandos

| Comando | Acción |
| :-- | :-- |
| `pnpm --dir backend dev` | Backend con recarga automática (nodemon) |
| `pnpm --dir backend start` | Backend en producción |
| `pnpm --dir frontend dev` | Dev server de Vite |
| `pnpm --dir frontend build` | Build de producción |
| `pnpm --dir frontend lint` | Lint (oxlint + eslint) |

## Rutas principales

- Frontend: `/`, `/miembros`, `/sobres`, `/reportes`, `/configuracion`. Cualquier otra ruta muestra la página 404.
- Backend: `/api/health`, `/api/iglesias`, `/api/miembros`, `/api/sobres`, `/api/monedas`, `/api/reportes`, `/api/configuracion/tasa-dolar`.
