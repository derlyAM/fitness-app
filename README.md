# Fitness App

Aplicación móvil de seguimiento de entrenamiento físico. Permite gestionar deportes, rutinas y sesiones de ejercicio con registro histórico.

https://appetize.io/app/android/com.example.fitness_app?device=pixel7&osVersion=13.0&toolbar=true

## Stack

| Capa | Tecnología |
|---|---|
| Frontend | Flutter (iOS / Android) |
| Backend | FastAPI + Python 3.11 |
| Base de datos | PostgreSQL 16 |
| Auth | JWT (HS256, 24h) |
| Despliegue | Railway (API + DB) |

---

## Demo

- **APK Android (Appetize.io):** _pendiente de subir_
- **API en producción:** https://fitness-app-backend-production-5ea3.up.railway.app

---

## Cómo correr localmente

### Requisitos previos

- Python 3.11+, `venv`
- PostgreSQL 16 (Homebrew: `brew install postgresql@16`)
- Flutter SDK 3.x
- Xcode (para iOS) o Android Studio (para Android)

### Backend

```bash
# 1. Iniciar PostgreSQL
brew services start postgresql@16

# 2. Crear la base de datos (solo la primera vez)
psql postgres -c "CREATE DATABASE fitness_app;"

# 3. Activar entorno virtual e instalar dependencias
cd fitness-app-backend
source venv/bin/activate
pip install -r requirements.txt

# 4. Crear el archivo de entorno
echo "DATABASE_URL=postgresql://<usuario>@localhost/fitness_app" > .env
echo "SECRET_KEY=una_clave_secreta_larga" >> .env

# 5. Correr el servidor
uvicorn app.main:app --reload
```

API local: `http://localhost:8000`  
API producción: `https://fitness-app-backend-production-5ea3.up.railway.app`  
Swagger UI: `https://fitness-app-backend-production-5ea3.up.railway.app/docs`

### Frontend

```bash
cd fitness-app-frontend/fitness_app

# Instalar dependencias
flutter pub get

# Correr en dispositivo/emulador conectado
flutter run

# Build APK debug para Android
flutter build apk --debug
# APK generado en: build/app/outputs/flutter-apk/app-debug.apk
```

> **Nota:** En `lib/services/api_service.dart` ajustar `baseUrl` según el entorno:
> - Emulador Android: `http://10.0.2.2:8000`
> - iPhone en la misma red: `http://192.168.X.X:8000` (obtener IP con `ipconfig getifaddr en0`)
> - Producción: `https://fitness-app-backend-production-5ea3.up.railway.app`

### Docker (stack completo)

```bash
# Desde la raíz del proyecto
docker-compose up --build   # primera vez o tras cambios en el código
docker-compose up           # ejecuciones siguientes
docker-compose down -v      # detener y limpiar volumen de base de datos
```

Servicios:
- API: `http://localhost:8000`
- Adminer (admin DB): `http://localhost:8080` — servidor: `db`, usuario: `postgres`, contraseña: `postgres`

---

## Endpoints de la API

### Auth

| Método | Ruta | Descripción |
|---|---|---|
| POST | `/api/register` | Registrar nuevo usuario |
| POST | `/api/login` | Login → devuelve JWT |

**Body login/register:**
```json
{ "nombre": "Juan", "email": "juan@mail.com", "password": "secreto" }
```

**Respuesta login:**
```json
{ "access_token": "<jwt>", "token_type": "bearer", "usuario": { "id": 1, "nombre": "Juan", "email": "juan@mail.com" } }
```

---

### Deportes `/api/deportes`

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/deportes/` | Listar todos |
| GET | `/api/deportes/{id}` | Obtener uno |
| POST | `/api/deportes/` | Crear |
| PUT | `/api/deportes/{id}` | Editar |
| DELETE | `/api/deportes/{id}` | Eliminar |

```json
{ "nombre": "Fútbol", "icono": "⚽" }
```

---

### Ejercicios `/api/ejercicios`

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/ejercicios/deporte/{deporte_id}` | Ejercicios de un deporte |
| POST | `/api/ejercicios/` | Crear ejercicio |
| DELETE | `/api/ejercicios/{id}` | Eliminar ejercicio |

```json
{ "nombre": "Sentadilla", "descripcion": "Piernas", "deporte_id": 1 }
```

---

### Rutinas `/api/rutinas`

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/rutinas/` | Listar todas |
| GET | `/api/rutinas/{id}` | Obtener una |
| POST | `/api/rutinas/?usuario_id={id}` | Crear |
| PUT | `/api/rutinas/{id}` | Editar |
| DELETE | `/api/rutinas/{id}` | Eliminar |

```json
{ "nombre": "Rutina A", "descripcion": "Fuerza", "deporte_id": 1 }
```

---

### Sesiones `/api/sesiones`

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/sesiones/` | Listar todas |
| GET | `/api/sesiones/{id}` | Obtener una |
| GET | `/api/sesiones/deporte/{deporte_id}` | Sesiones por deporte |
| POST | `/api/sesiones/?usuario_id={id}` | Registrar sesión |
| PUT | `/api/sesiones/{id}` | Editar sesión |
| DELETE | `/api/sesiones/{id}` | Eliminar sesión |

```json
{ "rutina_id": 1, "duracion": 45, "notas": "Buen ritmo" }
```

---

## Modelo de datos

```
usuarios ──┬── rutinas ──── rutina_ejercicios ──── ejercicios
           │                                            │
           └── sesiones ─── sesion_ejercicios ──────────┘
                                   │
                           deportes (catálogo)
```

| Tabla | Propósito |
|---|---|
| `usuarios` | Autenticación (contraseña bcrypt, nunca expuesta) |
| `deportes` | Catálogo de deportes |
| `ejercicios` | Ejercicios por deporte |
| `rutinas` | Planes de entrenamiento del usuario |
| `rutina_ejercicios` | Lo que el usuario *planea* hacer (series/reps) |
| `sesiones` | Entrenamientos completados |
| `sesion_ejercicios` | Lo que el usuario *hizo* realmente |

---

## Despliegue en Railway

1. Crear proyecto en [railway.app](https://railway.app)
2. Agregar servicio PostgreSQL — Railway inyecta `DATABASE_URL` automáticamente
3. Conectar el repositorio → rama `main` → autodeploy activo
4. Agregar variable de entorno manual: `SECRET_KEY=<valor seguro>`
5. La API queda disponible en la URL pública generada por Railway
