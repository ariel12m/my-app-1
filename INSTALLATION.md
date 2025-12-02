# 🚛 Guía de Instalación - Sistema de Detección de Somnolencia

Esta guía te ayudará a instalar y configurar el sistema completo de detección de somnolencia paso a paso.

## 📋 Prerrequisitos

### Software Requerido
- **Node.js** 18+ ([Descargar](https://nodejs.org/))
- **PostgreSQL** 14+ ([Descargar](https://www.postgresql.org/download/))
- **Git** ([Descargar](https://git-scm.com/))
- **Docker** (opcional, para contenedores) ([Descargar](https://www.docker.com/))
- **Arduino IDE** (para ESP32) ([Descargar](https://www.arduino.cc/en/software))

### Hardware Requerido
- **ESP32-CAM** (módulo con cámara integrada)
- **MPU6050** (acelerómetro/giroscopio)
- **Cables jumper** y **protoboard**
- **Resistencias** y **LEDs** (opcional)
- **Buzzer** (para alertas sonoras)

## 🗂️ Estructura del Proyecto

```
drowsiness-detection-system/
├── backend/                 # API Node.js + Express
├── mobile-app/             # Aplicación React Native
├── esp32-firmware/         # Código Arduino para ESP32
├── database/               # Scripts SQL y migraciones
├── docs/                   # Documentación
├── docker-compose.yml      # Configuración Docker
└── README.md
```

## 🚀 Instalación Paso a Paso

### 1. Clonar el Repositorio

```bash
git clone https://github.com/tu-usuario/drowsiness-detection-system.git
cd drowsiness-detection-system
```

### 2. Configurar Base de Datos

#### Opción A: Instalación Local de PostgreSQL

1. **Instalar PostgreSQL** siguiendo las instrucciones de tu sistema operativo

2. **Crear la base de datos:**
```bash
# Conectar a PostgreSQL
psql -U postgres

# Crear base de datos
CREATE DATABASE dream;

# Salir de psql
\q
```

3. **Ejecutar migraciones:**
```bash
psql -U postgres -d dream -f database/migrations/001_initial_schema.sql
```

#### Opción B: Usar Docker

```bash
# Levantar solo PostgreSQL
docker-compose up -d postgres

# Esperar a que esté listo y ejecutar migraciones
sleep 10
docker exec -i drowsiness_postgres psql -U postgres -d dream < database/migrations/001_initial_schema.sql
```

### 3. Configurar Backend

1. **Navegar al directorio del backend:**
```bash
cd backend
```

2. **Instalar dependencias:**
```bash
npm install
```

3. **Configurar variables de entorno:**
```bash
# Copiar archivo de ejemplo
cp .env.example .env

# Editar .env con tus configuraciones
nano .env
```

**Configuración mínima requerida en `.env`:**
```env
DATABASE_URL="postgresql://postgres:14042004@localhost:5432/dream"
JWT_SECRET="tu_jwt_secret_muy_seguro_aqui"
PORT=3000
WEBSOCKET_PORT=3001
NODE_ENV=development
```

4. **Ejecutar el backend:**
```bash
# Modo desarrollo
npm run dev

# O modo producción
npm run build
npm start
```

5. **Verificar que funciona:**
```bash
curl http://localhost:3000/health
```

### 4. Configurar Aplicación Móvil

1. **Navegar al directorio de la app:**
```bash
cd ../mobile-app
```

2. **Instalar dependencias:**
```bash
npm install
```

3. **Configurar React Native:**

Para **Android:**
```bash
# Instalar Android SDK y configurar variables de entorno
export ANDROID_HOME=$HOME/Android/Sdk
export PATH=$PATH:$ANDROID_HOME/emulator
export PATH=$PATH:$ANDROID_HOME/tools
export PATH=$PATH:$ANDROID_HOME/tools/bin
export PATH=$PATH:$ANDROID_HOME/platform-tools
```

Para **iOS** (solo macOS):
```bash
# Instalar CocoaPods
sudo gem install cocoapods
cd ios && pod install && cd ..
```

4. **Configurar la URL del backend:**
```typescript
// src/config/constants.ts
export const API_BASE_URL = 'http://TU_IP_LOCAL:3000/api';
```

5. **Ejecutar la aplicación:**
```bash
# Android
npm run android

# iOS (solo macOS)
npm run ios
```

### 5. Configurar ESP32

1. **Instalar Arduino IDE** y las siguientes librerías:
   - ESP32 Board Package
   - ArduinoJson
   - MPU6050
   - WebSockets
   - ESP32 Camera

2. **Conexiones del hardware:**

**ESP32-CAM a MPU6050:**
```
ESP32-CAM    MPU6050
GPIO14   ->  SDA
GPIO15   ->  SCL
3.3V     ->  VCC
GND      ->  GND
```

**Conexiones adicionales:**
```
ESP32-CAM    Componente
GPIO4    ->  LED (con resistencia 220Ω)
GPIO2    ->  Buzzer
```

3. **Configurar el código:**
```cpp
// En esp32-firmware/drowsiness_detector.ino
const char* ssid = "TU_WIFI_SSID";
const char* password = "TU_WIFI_PASSWORD";
const char* serverHost = "TU_IP_LOCAL"; // IP de tu servidor
const char* esp32Id = "ESP32_001"; // ID único
```

4. **Subir el código al ESP32:**
   - Conectar ESP32 via USB
   - Seleccionar board "ESP32 Wrover Module"
   - Seleccionar puerto correcto
   - Subir código

### 6. Configuración con Docker (Alternativa)

Para una instalación más simple usando Docker:

1. **Configurar variables de entorno:**
```bash
# Crear archivo .env en la raíz del proyecto
echo "JWT_SECRET=tu_jwt_secret_muy_seguro" > .env
echo "ESP32_API_KEY=esp32_api_key_2024" >> .env
```

2. **Levantar todos los servicios:**
```bash
docker-compose up -d
```

3. **Verificar que todo funciona:**
```bash
# Verificar servicios
docker-compose ps

# Ver logs
docker-compose logs -f backend
```

## 🔧 Configuración Avanzada

### Notificaciones Push (Firebase)

1. **Crear proyecto en Firebase Console**
2. **Descargar archivo de configuración**
3. **Configurar variables de entorno:**
```env
FIREBASE_PROJECT_ID="tu-proyecto-firebase"
FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----"
FIREBASE_CLIENT_EMAIL="firebase-adminsdk-xxxxx@tu-proyecto.iam.gserviceaccount.com"
```

### Email (Nodemailer)

```env
EMAIL_HOST="smtp.gmail.com"
EMAIL_PORT=587
EMAIL_USER="tu_email@gmail.com"
EMAIL_PASS="tu_app_password"
```

### Mapas (Google Maps)

```env
GOOGLE_MAPS_API_KEY="tu_google_maps_api_key"
```

## 🧪 Verificación de la Instalación

### 1. Backend
```bash
curl http://localhost:3000/health
# Debería retornar: {"status":"OK",...}
```

### 2. Base de Datos
```bash
psql -U postgres -d dream -c "SELECT COUNT(*) FROM drivers;"
# Debería mostrar el número de conductores
```

### 3. ESP32
- LED debe encenderse al conectarse
- Monitor serial debe mostrar "Sistema inicializado correctamente"

### 4. App Móvil
- Debe mostrar pantalla de login
- Debe conectarse al backend sin errores

## 🐛 Solución de Problemas

### Error de Conexión a Base de Datos
```bash
# Verificar que PostgreSQL esté ejecutándose
sudo systemctl status postgresql

# Verificar conexión
psql -U postgres -d dream -c "SELECT NOW();"
```

### ESP32 No Se Conecta
1. Verificar credenciales WiFi
2. Verificar IP del servidor
3. Revisar monitor serial para errores

### App No Se Conecta al Backend
1. Verificar que el backend esté ejecutándose
2. Verificar IP en configuración de la app
3. Verificar firewall/permisos de red

### Problemas de Permisos en Android
```bash
# Reinstalar con permisos
adb uninstall com.drowsinessdetectionapp
npm run android
```

## 📚 Próximos Pasos

1. **Crear usuarios de prueba** en la aplicación
2. **Registrar vehículos** y asignar ESP32
3. **Configurar alertas** según necesidades
4. **Probar sistema completo** con datos reales
5. **Configurar monitoreo** en producción

## 🆘 Soporte

Si encuentras problemas durante la instalación:

1. **Revisa los logs** del componente que falla
2. **Consulta la documentación** específica de cada tecnología
3. **Verifica las versiones** de software requeridas
4. **Crea un issue** en el repositorio con detalles del error

---

¡Felicidades! 🎉 Tu sistema de detección de somnolencia está listo para usar.

