# Reserva360 Mini — proyecto base para laboratorio CI/CD

## Qué incluye este proyecto
- Aplicación web con interfaz de usuario (UI).
- API REST con endpoints de salud, consulta de habitaciones y creación de reservas.
- Lógica de negocio separada.
- Pruebas unitarias con Node.js Test Runner.
- Pruebas de API con Supertest.
- Pruebas UI/E2E con Playwright.
- Script de build que prepara los archivos estáticos en `dist/`.

## Qué NO incluye
El workflow de GitHub Actions **no está creado intencionalmente**. Es el producto que construirás durante el laboratorio.

## Requisitos
- Node.js 22 o superior
- npm
- Git
- Cuenta GitHub y un repositorio al que puedas hacer push

## Preparación local (antes del laboratorio)
```bash
npm install
npx playwright install chromium
npm run build
npm run test:unit
npm run test:api
npm run test:ui
```

Si las tres suites pasan, el proyecto está listo para integrarse en CI/CD.
Para iniciar la aplicación manualmente:
```bash
npm start
```
Abrir `http://localhost:3000`.

## Scripts disponibles
| Script | Propósito |
|---|---|
| `npm run build` | Genera `dist/` a partir de `public/` |
| `npm run test:unit` | Ejecuta pruebas unitarias |
| `npm run test:api` | Ejecuta pruebas de API |
| `npm run test:ui` | Ejecuta pruebas UI/E2E con Playwright |
| `npm start` | Inicia la aplicación |

## Estructura
- `src/domain/booking.js`: reglas de negocio y cálculo del total.
- `src/app.js`: definición de endpoints REST y publicación de la UI.
- `src/server.js`: arranque del servidor.
- `public/`: interfaz web.
- `tests/unit/`: pruebas unitarias.
- `tests/api/`: pruebas de API.
- `tests/ui/`: pruebas E2E.
- `scripts/build.js`: proceso de build.
- `playwright.config.js`: configuración de Playwright y servidor web para E2E.

## Alcance didáctico
El inventario es estático y las reservas se mantienen en memoria. No es una aplicación productiva. El objetivo es aprender a automatizar el flujo build-test-deploy.

## Pipeline implementado
El workflow `.github/workflows/ci-cd.yml` ejecuta build, las tres suites de regresión en paralelo y solicita el despliegue en Render únicamente si todas pasan. El reporte HTML de Playwright se conserva como artefacto.

### Configuración inicial y evidencia
1. Ejecutar `npm install` con Node 22 y conservar `package-lock.json` en Git (el ZIP base no lo incluye).
2. Ejecutar `npx playwright install chromium` y `npm run build && npm test`.
3. Crear un repositorio GitHub y subir el proyecto, incluyendo `.github` y `package-lock.json`.
4. Crear el servicio web en Render usando el repositorio y la configuración de `render.yaml`. Mantener el despliegue automático desactivado. Copiar el Deploy Hook del servicio.
5. En GitHub, Settings > Secrets and variables > Actions, crear el secreto `RENDER_DEPLOY_HOOK` con esa URL.
6. En Actions > Reserva360 CI/CD > Run workflow, ejecutar sobre main o master. Tomar una captura real del resumen con los jobs exitosos. Verificar adicionalmente que Render finalice el despliegue y que `/api/health` responda correctamente: el hook solo confirma la solicitud, no su finalización.

Validación realizada durante la preparación: build correcto y 5 pruebas unitarias aprobadas. La instalación de dependencias no pudo completarse por falta de acceso DNS al registro npm; API, UI y ejecución remota quedan pendientes de verificar.
