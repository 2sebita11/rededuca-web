# RedEduca — Plataforma escolar

**Una sola plataforma para que la escuela, los docentes y las familias estén conectados.**
Proyecto real desarrollado durante mis prácticas profesionales en **Red Impulso**, como alumno del **IES Nº 6 de Perico, Jujuy, Argentina** (2026).

🔗 **Demo en vivo:** https://impulso-rededuca-g2-app.vercel.app
🧠 **API del proyecto:** [2sebita11/rededuca-api](https://github.com/2sebita11/rededuca-api)

![Portada de RedEduca](docs/capturas/landing.png)

## El problema
En muchas escuelas la comunicación está desparramada: avisos por grupos de WhatsApp, notas en papel y asistencia en planillas. Las familias se enteran tarde de que un alumno falta o le va mal.

## La solución
RedEduca junta todo en un solo lugar y se usa desde el celular o la computadora:

- **Docentes:** toman asistencia, cargan notas y envían comunicados.
- **Familias:** ven notas, asistencia y avisos de sus hijos, con notificaciones.
- **Dirección:** tablero con el estado de toda la escuela y administración de cursos, materias, docentes y usuarios.
- Cada usuario ve **solo lo que le corresponde** según su rol.

### Funciones destacadas
| | |
|---|---|
| ⚠️ **Alertas tempranas** | Si un alumno baja su asistencia o sus notas, el sistema avisa a la familia y a la dirección. |
| 📱 **Asistencia con QR** | Cada alumno tiene un carnet digital; el docente lo escanea con la cámara y queda presente. |
| 📄 **Boletín en PDF** | Se descarga con un botón, listo para imprimir. |

| Tablero con alertas | Carnet con QR | Escaneo del docente |
|---|---|---|
| ![Tablero](docs/capturas/tablero-alertas.png) | ![Carnet](docs/capturas/carnet-qr.png) | ![Escaneo](docs/capturas/escaneo-qr.png) |

> Las capturas usan **datos de prueba** de una escuela demo; no hay datos de alumnos reales.

## Mi rol
Fui el **desarrollador de la aplicación web (frontend)**:

- Diseño e implementación de todas las pantallas, siguiendo los diseños de UX, con versión para celular y computadora.
- Inicio de sesión y permisos por rol (dirección, docente, familia).
- Asistencia (incluido el escáner QR), notas, comunicados, notificaciones, tablero y alertas.
- Boletín en PDF generado en el navegador.
- Pruebas automáticas (unitarias y de punta a punta) e integración continua: cada cambio se revisa con tests antes de publicarse.
- Publicación en Vercel y trabajo en equipo con Git y GitHub (ramas, pull requests y revisión de código).

La **API** la desarrolló principalmente mi compañera **Alicia**, y yo también participé en ella. Usamos inteligencia artificial como herramienta de apoyo para avanzar más rápido y revisar el trabajo.

## Tecnologías
**Web:** Next.js · React · TypeScript · Tailwind CSS · Vitest + Testing Library · Playwright
**API:** NestJS · TypeScript · Supabase (PostgreSQL y autenticación)
**Infraestructura:** Vercel · Render · GitHub Actions

## Créditos
Proyecto de **Red Impulso** con alumnos del IES Nº 6 de Perico (Grupo 2).
Repositorio original: [red-impulso/impulso_rededuca_g2_app](https://github.com/red-impulso/impulso_rededuca_g2_app).

---

# Guía técnica

Deploy: https://impulso-rededuca-g2-app.vercel.app

## Stack

- Next.js 16 + React 19 + TypeScript (App Router, carpeta `src/`)
- Tailwind CSS 4
- Supabase (auth)
- API propia: [`2sebita11/rededuca-api`](https://github.com/2sebita11/rededuca-api) (NestJS)
- Pruebas: Vitest + Testing Library (unitarias) y Playwright (e2e)

## Requisitos

- Node.js 20 o superior (usamos la 24)
- npm

## Instalar

```bash
npm ci
cp .env.example .env.local   # completar los valores de Supabase y la API
```

## Correr en modo desarrollo

```bash
npm run dev
```

Después abrir http://localhost:3000

El panel necesita la API (NestJS) en `NEXT_PUBLIC_API_URL`. Si el repo
`impulso_rededuca_g2_api` está clonado al lado de este (misma carpeta padre),
un solo comando levanta los dos:

```bash
npm run dev:all   # api (localhost:4000) + app (localhost:3000)
```

## Probar

```bash
npm test            # pruebas unitarias (Vitest)
npm run test:e2e    # pruebas de navegador (Playwright)
```

## Revisar el código

```bash
npm run lint        # ESLint
npm run build       # compilación de producción
```

## Estructura

```
src/
  app/            rutas (landing /, /ingresar, panel en (panel)/)
  components/     ui, layout (SiteFooter, PanelNav), brand (LogoAnimado)
  features/       pantallas por tema (alumnos, docentes, notas, asistencia…)
  config/         tokens de marca y menú por rol
  lib/            apiFetch (token + X-Institution-Id) y cliente Supabase
e2e/              pruebas Playwright
```

## CI

Cada push y PR corre lint, build, Vitest y Playwright
(`.github/workflows/ci.yml`). Si algo se rompe, el PR queda marcado.
