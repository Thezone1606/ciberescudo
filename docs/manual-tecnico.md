# Manual técnico: CiberEscudo

Para quien instala, opera y mantiene la plataforma (equipo de Ingeniería y TI de DS Intelligence). Complementa al [manual de administración](manual-administracion.md) y al [manual de usuario](manual-usuario.md).

## 1. Visión general

```
   Navegador ──HTTPS (TLS 1.3)──► NGINX ──► FRONTEND (Next.js) ──► BACKEND (Express) ──► POSTGRESQL 16
                                    │                                   ▲
                                    └───────────── /api ────────────────┘
   redes de Docker:   edge (Nginx)  ·  web (Nginx, frontend)  ·  api (Nginx, frontend, backend)  ·  data (backend, base)
```

| Capa | Tecnología |
| --- | --- |
| Interfaz | Next.js 16 (React 19), Tailwind CSS, xterm.js, dnd-kit |
| API | Node.js, Express 5, TypeScript, Prisma, Zod, JWT |
| Datos | PostgreSQL 16 |
| Borde | Nginx (TLS 1.3, cabeceras de seguridad, límite de peticiones) |
| Contenedores | Docker y Docker Compose |

El frontend incluye un **BFF** de sesión (`/api/session/*`): el token de renovación vive en una cookie `httpOnly` que el navegador nunca lee y el token de acceso (15 minutos) solo está en memoria.

## 2. Requisitos

- **Despliegue:** servidor Linux (Debian o Ubuntu) con Docker Engine y Compose v2. Puertos 80 y 443 libres (o los que configures).
- **Desarrollo:** Node.js 22 o superior, PostgreSQL 16 y Git. En Windows, los scripts de `infra/scripts` se ejecutan desde Git Bash o WSL.
- Las imágenes pesan unos 760 MB (API), 400 MB (web) y 74 MB (Nginx).

## 3. Estructura del repositorio

```
backend/    API, esquema y migraciones de Prisma, seed de los 20 retos, scripts y pruebas
frontend/   interfaz web, BFF de sesión y pruebas E2E (Playwright)
infra/      docker-compose, Nginx, certificados y scripts de operación
docs/       manuales y capturas
```

Módulos del backend (`backend/src/modules`): `auth`, `challenges`, `attempts` (motor de evaluación), `gamification` (reglas puras), `metrics`, `pilot` y `admin`.

## 4. Desarrollo local

```bash
# Backend (http://localhost:4000)
cd backend
cp .env.example .env            # revisa DATABASE_URL y los secretos
npm install
npx prisma migrate deploy
npm run db:seed                 # catálogos, 20 retos y usuarios de prueba
npm run dev

# Frontend (http://localhost:3000), en otra terminal
cd frontend
echo "BACKEND_URL=http://localhost:4000" > .env.local
npm install
npm run dev
```

Entra por `http://localhost:3000/login` (usuarios) o `/admin/login` (administración). Los usuarios de prueba (`colaborador@`, `analista@` y `secops@dsintelligence.test`) usan la contraseña de `SEED_PASSWORD` en `backend/.env`. Swagger está en `http://localhost:4000/docs` (solo en desarrollo).

## 5. Variables de entorno

### Backend (`backend/.env`)

| Variable | Descripción |
| --- | --- |
| `DATABASE_URL` | Cadena de conexión a PostgreSQL. |
| `PORT` | Puerto de la API (4000 por defecto). |
| `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET` | Secretos de firma (mínimo 32 caracteres, distintos entre sí). |
| `CORS_ORIGIN` | Origen permitido del frontend. |
| `TRUST_PROXY` | `true` detrás de Nginx, para leer la IP real. |
| `DOCS_ENABLED` | Activa Swagger (`/docs`); apagado en producción. |
| `SEED_DEMO_USERS`, `SEED_PASSWORD` | Crea los tres usuarios de prueba. Solo para pruebas. |
| `SEED_OVERWRITE` | `true` reescribe los retos existentes al sembrar. Déjalo apagado en producción: no pisa lo que el administrador editó. |
| `SIGNUP_ALLOWED_DOMAINS` | Dominios que pueden registrarse en `/registro`; `*` acepta cualquiera; vacío cierra el registro. |
| `SIGNUP_CODE` | Código opcional de registro. |

### Despliegue (`infra/.env`)

| Variable | Descripción |
| --- | --- |
| `SERVER_NAME` | Nombre con el que se accede; debe coincidir con el certificado. |
| `HTTP_PORT`, `HTTPS_PORT` | Puertos publicados (80 y 443 por defecto). |
| `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` | Base de datos. La contraseña es obligatoria. |
| `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET` | Obligatorias y distintas. |
| `SEED_DEMO_USERS`, `SEED_PASSWORD` | Solo para pruebas. |
| `SIGNUP_ALLOWED_DOMAINS`, `SIGNUP_CODE` | Registro propio (ver arriba). |

Genera los secretos así:

```bash
openssl rand -hex 24      # contraseña de la base (solo letras y números)
openssl rand -base64 48   # cada secreto JWT (deben ser distintos)
```

La API **se niega a arrancar** en producción si los secretos son de ejemplo o iguales entre sí.

## 6. Base de datos

- Esquema y migraciones: `backend/prisma/schema.prisma` y `backend/prisma/migrations/`. Las migraciones se aplican solas al arrancar el backend en Docker.
- Tablas principales: `departments`, `roles`, `users`, `categories`, `challenges`, `attempts`, `refresh_tokens`, `settings` (fase del piloto) y `sus_responses`.
- `attempts.phase` distingue la práctica (`PRACTICE`) del diagnóstico del piloto (`BASELINE`, `POSTTEST`); un índice único evita contestar dos veces un correo del diagnóstico.
- Nueva migración en desarrollo: edita el esquema y ejecuta `npx prisma migrate dev --name descripcion`.
- El seed (`npm run db:seed`) carga departamentos, roles, categorías, los 20 retos y los 8 de diagnóstico.

## 7. Despliegue con Docker

```bash
cd infra
cp .env.example .env
# completa SERVER_NAME, POSTGRES_PASSWORD, JWT_ACCESS_SECRET y JWT_REFRESH_SECRET
docker compose up -d --build
docker compose ps             # todos deben quedar en "healthy"
```

El primer arranque aplica las migraciones y carga los catálogos y los retos. **No crea usuarios**: crea el primer administrador (sección 8). Después entra a `https://SERVER_NAME/admin/login`.

### Certificados

La primera vez se genera un certificado **autofirmado** (el navegador avisará). Para producción coloca el de la autoridad certificadora de la empresa en `infra/certs/` como `fullchain.pem` y `privkey.pem` antes de `docker compose up`: si existen, no se genera ninguno. Para renovarlo, reemplaza los archivos y ejecuta `docker compose restart nginx`. En desarrollo puedes usar un certificado local de confianza (por ejemplo con `mkcert`).

## 8. Altas de personas

**Primer administrador** (desde `infra/`; la contraseña se pide sin eco, de 8 a 12 caracteres):

```bash
./scripts/create-admin.sh
```

En desarrollo: `npm run admin:create` en `backend/` con `ADMIN_EMAIL`, `ADMIN_NAME` y `ADMIN_PASSWORD`.

**Participantes del piloto por CSV** (columnas `correo, nombre, departamento, rol`; el rol es `COLABORADOR` o `ANALISTA`):

```bash
# Desarrollo (desde backend/)
npm run pilot:users -- participantes.csv > credenciales.csv
# Docker (desde infra/)
./scripts/import-participants.sh participantes.csv credenciales.csv
```

Si una línea tiene un error no se crea ninguna cuenta. Las contraseñas iniciales salen solo en la hoja de credenciales: entrégalas por un canal seguro y bórrala. `--reset` restablece las de cuentas existentes. También se puede invitar desde el portal de administración.

## 9. Operación

```bash
docker compose logs -f backend                        # registros
docker compose pull && docker compose up -d --build   # actualizar
./scripts/backup.sh                                   # respaldo en infra/backups/ (comprimido)
./scripts/restore.sh backups/ARCHIVO.sql.gz           # restaurar (pide confirmación)
```

- Programa `backup.sh` con cron (por ejemplo, a diario) y copia `infra/backups/` fuera del servidor. Haz un respaldo antes de actualizar.
- Los datos de la base viven en un volumen y sobreviven a `docker compose down`. **`docker compose down -v` los borra.**
- Estado de salud: `https://SERVER_NAME/healthz` (Nginx) y `/api/v1/health` (API).

## 10. Seguridad implementada

- **Solo Nginx está expuesto.** Base de datos, backend y frontend viven en redes internas sin salida a internet; la base solo la alcanza el backend.
- **TLS 1.3**, HSTS, `Content-Security-Policy`, `X-Frame-Options`, `nosniff`, `Referrer-Policy` y `Permissions-Policy`. La CSP permite estilos y scripts en línea por Next.js y xterm.js; endurecerla con *nonces* es una mejora pendiente.
- **Límite de peticiones por IP:** 5 por minuto para inicio de sesión y para registro.
- **Contenedores** de backend, frontend y Nginx sin root y con sistema de archivos de solo lectura; todos con `no-new-privileges` y sin capacidades de Linux (Postgres conserva las que necesita para arrancar).
- **Sesiones:** token de acceso de 15 minutos validado contra la base (versión de sesión y rol actual); token de renovación de un solo uso con detección de reutilización, en cookie `httpOnly`, `Secure` y `SameSite=Lax`. Cambiar o restablecer una contraseña cierra todas las sesiones.
- **Contraseñas** con argon2id. Las que elige la persona tienen de 8 a 12 caracteres.
- **Portales separados:** el inicio de sesión de administración solo admite cuentas SECOPS y el de usuarios, las demás; un rol cruzado recibe 403 sin abrir sesión.
- **La terminal es una simulación** en el navegador: un comando desconocido no genera ninguna petición al servidor.
- **Las soluciones de los retos nunca salen del servidor.**
- `/docs` responde 404 en producción y no hay usuarios de demostración por defecto.

## 11. API

Prefijo `/api/v1`. Los endpoints protegidos exigen `Authorization: Bearer <token>`. En desarrollo, `/docs` muestra la documentación interactiva.

| Grupo | Endpoints |
| --- | --- |
| Autenticación | `POST /auth/login` (admite `portal`: `admin` o `user`), `POST /auth/signup`, `GET /auth/signup-info`, `POST /auth/refresh`, `POST /auth/logout`, `POST /auth/password`, `GET /auth/me` |
| Retos | `GET /categories`, `GET /challenges?track=`, `GET /challenges/:id`, `POST /challenges/:id/attempt` |
| Clasificación | `GET /metrics/leaderboard` |
| Piloto (persona) | `GET /pilot/status`, `GET /pilot/diagnostic`, `POST /pilot/diagnostic/:id`, `GET` y `POST /pilot/sus` |
| Administración (SECOPS) | `GET /admin/ping`, `GET`, `POST` y `PUT /admin/challenges`, `PATCH /admin/challenges/:id/active`, `GET /admin/filters`, `GET /admin/metrics/overview`, `GET /admin/metrics/heatmap`, `GET /admin/export`, `GET /admin/pilot`, `PUT /admin/pilot/phase`, `GET /admin/pilot/report`, `GET /admin/users`, `POST /admin/users/invite`, `PATCH /admin/users/:id`, `POST /admin/users/:id/reset-password` |
| Salud | `GET /health`, `GET /health/ready` |

## 12. Reglas de negocio que se pueden ajustar

- **Gamificación:** `backend/src/modules/gamification/rules.ts` (escudo de 5 capas con −20 por fallo, pausa de 2 minutos en 0, rachas por día calendario de la Ciudad de México, XP base 10, 25 y 50 con multiplicadores 1.2 y 1.5). Son funciones puras con pruebas.
- **Rangos:** `frontend/lib/ranks.ts` (Recluta, Centinela 50, Defensor 150, Especialista SOC 300, Guardián Forense 450; umbrales provisionales).
- **Mapa de calor:** `backend/src/modules/admin/metrics-core.ts` (verde menos de 10 %, amarillo hasta 25 %, rojo más de 25 %; celdas con menos de 5 intentos sin porcentaje).
- **Evaluadores por tipo de reto:** `backend/src/modules/attempts/evaluators.ts`.
- **Largo de contraseña:** `MIN_PASSWORD_LENGTH` y `MAX_PASSWORD_LENGTH` en `backend/src/modules/auth/auth.service.ts` y las pantallas de registro y cuenta.
- **Contenido de los retos:** se gestiona desde el portal; el contenido inicial está en `backend/prisma/seed-data/`.

## 13. Pruebas

```bash
cd backend  && npm test          # usa la base real y corre archivo por archivo
cd frontend && npm test          # pruebas unitarias
cd frontend && npm run e2e       # flujos completos con Microsoft Edge; limpia lo que crea
cd backend  && npm run build && npm start      # API compilada
cd backend  && npm run loadtest -- --connections 30 --duration 15
```

> Las pruebas con base de datos y las E2E reinician progreso y borran intentos del diagnóstico: úsalas **solo con la base de desarrollo**, nunca con un piloto en curso.

La prueba de carga crea cuentas temporales, mide la latencia contra la meta de 300 ms (p97.5) y las borra. Con 30 conexiones simultáneas dio 0 errores y p97.5 de 242 ms, en un equipo de desarrollo.

## 14. Solución de problemas

| Síntoma | Causa y solución |
| --- | --- |
| «define POSTGRES_PASSWORD en infra/.env» | Falta un valor obligatorio en `infra/.env`. |
| La API no arranca en producción | Los secretos JWT son de ejemplo o iguales: genera unos propios. |
| No inicia sesión por HTTP | La cookie de sesión es `Secure`: usa siempre `https://`. |
| El navegador bloquea el sitio | Certificado autofirmado. Usa el de la CA de la empresa, o un certificado local de confianza en desarrollo. Con HSTS, algunos navegadores no dejan continuar tras el aviso. |
| La base no conecta tras cambiar su contraseña | Postgres solo lee `POSTGRES_PASSWORD` al crear el volumen. Cámbiala con `ALTER USER` o recrea el volumen (`down -v` borra los datos). |
| La redirección de HTTP a HTTPS pierde el puerto | Solo si cambiaste `HTTPS_PORT`; entra directo a `https://SERVER_NAME:PUERTO`. |
| Error 429 al entrar o registrarse | Límite de 5 por minuto por IP: espera un minuto. |
| Los scripts de `infra/scripts` fallan en Windows | Ejecútalos desde Git Bash o WSL. |
| No aparece `/registro` o dice que está cerrado | `SIGNUP_ALLOWED_DOMAINS` está vacío. |
| El piloto no deja pasar a «Diagnóstico inicial» | No hay retos de diagnóstico activos: ejecuta el seed o actívalos en Retos. |
