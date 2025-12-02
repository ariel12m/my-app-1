# 🚛 Sistema de Detección de Somnolencia para Conductores

Sistema completo de detección de somnolencia para conductores de camiones que integra ESP32, cámara, acelerómetro y una aplicación móvil.

## 📋 Arquitectura del Sistema

- **Backend**: Node.js + Express + TypeScript + Socket.IO
- **Base de Datos**: PostgreSQL
- **App Móvil**: React Native
- **Hardware**: ESP32 + Cámara + Acelerómetro MPU6050
- **Comunicación**: WebSockets en tiempo real

## 🛠️ Componentes del Proyecto

### 1. Backend (`/backend`)
- API REST para gestión de datos
- WebSockets para comunicación en tiempo real
- Conexión con PostgreSQL
- Procesamiento de alertas

### 2. App Móvil (`/mobile-app`)
- Dashboard en tiempo real
- Historial de alertas
- Mapas con geolocalización
- Notificaciones push

### 3. ESP32 (`/esp32-firmware`)
- Código para ESP32-CAM
- Integración con acelerómetro
- Algoritmos de detección
- Comunicación WiFi

### 4. Base de Datos (`/database`)
- Scripts SQL de PostgreSQL
- Migraciones
- Esquemas de datos

## 🚀 Instalación y Configuración

### Prerrequisitos
- Node.js 18+
- PostgreSQL 14+
- React Native CLI
- Arduino IDE
- ESP32 Development Board

### Configuración de la Base de Datos
```bash
# Crear base de datos
createdb dream

# Ejecutar migraciones
psql -d dream -f database/migrations/001_initial_schema.sql
```

### Backend
```bash
cd backend
npm install
npm run dev
```

### App Móvil
```bash
cd mobile-app
npm install
npx react-native run-android  # o run-ios
```

### ESP32
1. Abrir `esp32-firmware/drowsiness_detector.ino` en Arduino IDE
2. Configurar WiFi credentials
3. Subir código al ESP32

## 📊 Características

✅ **Detección en Tiempo Real**
- Análisis de ojos cerrados mediante cámara
- Detección de cabeceo con acelerómetro
- Alertas graduales por nivel de severidad

✅ **Monitoreo Completo**
- Dashboard en tiempo real
- Historial de alertas
- Geolocalización de incidentes
- Reportes para flotas

✅ **Comunicación Robusta**
- WebSockets para baja latencia
- Reconexión automática
- Manejo de errores

## 🔧 Configuración

Crear archivo `.env` en el backend:
```
DATABASE_URL="postgresql://postgres:14042004@localhost:5432/dream"
JWT_SECRET="tu_jwt_secret_aqui"
PORT=3000
WEBSOCKET_PORT=3001
```

## 📱 Uso

1. **Configurar Hardware**: Conectar ESP32 con cámara y acelerómetro
2. **Iniciar Backend**: `npm run dev` en carpeta backend
3. **Abrir App**: Ejecutar aplicación móvil
4. **Vincular Dispositivo**: Conectar ESP32 con la app
5. **Comenzar Monitoreo**: Iniciar sesión de conducción

## 🛡️ Seguridad

- Autenticación JWT
- Encriptación de datos sensibles
- Validación de entrada
- Rate limiting en APIs

## 📈 Monitoreo y Alertas

### Niveles de Alerta
1. **Nivel 1**: Ojos cerrados < 2 segundos
2. **Nivel 2**: Ojos cerrados 2-4 segundos
3. **Nivel 3**: Ojos cerrados > 4 segundos
4. **Nivel 4**: Cabeceo detectado
5. **Nivel 5**: Combinación de ambos

### Acciones por Nivel
- **1-2**: Vibración suave
- **3-4**: Alerta sonora + notificación
- **5**: Alerta máxima + contacto de emergencia

## 🤝 Contribución

1. Fork del proyecto
2. Crear rama feature (`git checkout -b feature/nueva-funcionalidad`)
3. Commit cambios (`git commit -am 'Agregar nueva funcionalidad'`)
4. Push a la rama (`git push origin feature/nueva-funcionalidad`)
5. Crear Pull Request

## 📄 Licencia

Este proyecto está bajo la Licencia MIT - ver archivo [LICENSE](LICENSE) para detalles.

## 👥 Equipo

Desarrollado para mejorar la seguridad vial en el transporte de carga.

---

⚠️ **Importante**: Este sistema es una ayuda para la detección de somnolencia, pero no reemplaza la responsabilidad del conductor de mantenerse alerta y descansar adecuadamente.

