# 🚛 Sistema de Detección de Somnolencia - Frontend

Una aplicación web moderna y hermosa para el sistema de detección de somnolencia en conductores de vehículos pesados.

## ✨ Características

### 🎨 Interfaz de Usuario
- **Diseño moderno** con glassmorphism y gradientes
- **Modo oscuro/claro** automático y manual
- **Responsive design** para móvil y desktop
- **Animaciones fluidas** con Framer Motion
- **Componentes accesibles** con Headless UI

### 🔧 Tecnologías
- **React 18** con TypeScript
- **Vite** para desarrollo rápido
- **Tailwind CSS** para estilos
- **React Query** para gestión de estado del servidor
- **Socket.IO** para actualizaciones en tiempo real
- **React Hook Form + Zod** para formularios robustos

### 📊 Funcionalidades
- **Dashboard en tiempo real** con métricas y gráficos
- **Gestión de conductores** y vehículos
- **Alertas de somnolencia** con notificaciones
- **Mapa interactivo** de ubicaciones (próximamente)
- **Historial de sesiones** y reportes
- **Autenticación JWT** segura

## 🚀 Instalación

### Prerrequisitos
- Node.js 18+ 
- npm o yarn
- Backend del sistema ejecutándose

### Pasos de instalación

1. **Instalar dependencias**
   ```bash
   cd frontend
   npm install
   ```

2. **Configurar variables de entorno**
   ```bash
   cp .env.example .env
   ```
   
   Edita `.env` con tus configuraciones:
   ```env
   VITE_API_BASE_URL=http://localhost:3000/api
   VITE_WEBSOCKET_URL=ws://localhost:3000
   ```

3. **Ejecutar en desarrollo**
   ```bash
   npm run dev
   ```

4. **Construir para producción**
   ```bash
   npm run build
   npm run preview
   ```

## 📁 Estructura del Proyecto

```
frontend/
├── public/                 # Archivos estáticos
├── src/
│   ├── components/         # Componentes reutilizables
│   │   ├── Layout/         # Layout y navegación
│   │   ├── UI/             # Componentes de interfaz
│   │   ├── Dashboard/      # Componentes del dashboard
│   │   └── ErrorBoundary/  # Manejo de errores
│   ├── contexts/           # Contextos de React
│   │   ├── AuthContext.tsx # Autenticación
│   │   ├── SocketContext.tsx # WebSocket
│   │   └── ThemeContext.tsx # Tema
│   ├── pages/              # Páginas de la aplicación
│   │   ├── Auth/           # Login y registro
│   │   ├── Dashboard/      # Panel principal
│   │   ├── Drivers/        # Gestión de conductores
│   │   ├── Vehicles/       # Gestión de vehículos
│   │   ├── Sessions/       # Historial de sesiones
│   │   ├── Alerts/         # Gestión de alertas
│   │   ├── Map/            # Mapa en tiempo real
│   │   ├── Settings/       # Configuración
│   │   ├── Profile/        # Perfil de usuario
│   │   └── NotFound/       # Página 404
│   ├── services/           # Servicios de API
│   │   ├── authService.ts  # Autenticación
│   │   └── dashboardService.ts # Dashboard
│   ├── config/             # Configuración
│   │   └── constants.ts    # Constantes
│   ├── App.tsx             # Componente principal
│   ├── main.tsx            # Punto de entrada
│   └── index.css           # Estilos globales
├── index.html              # HTML principal
├── package.json            # Dependencias
├── tailwind.config.js      # Configuración Tailwind
├── vite.config.ts          # Configuración Vite
└── README.md               # Este archivo
```

## 🎯 Páginas Principales

### 🔐 Autenticación
- **Login**: Interfaz elegante con glassmorphism
- **Registro**: Formulario con validación robusta

### 📊 Dashboard
- **Métricas en tiempo real**: Sesiones activas, conductores, alertas
- **Gráficos interactivos**: Timeline de alertas, distribución por tipo
- **Lista de alertas**: Alertas recientes con confirmación
- **Mapa de sesiones**: Ubicaciones en tiempo real (placeholder)

### 👥 Gestión
- **Conductores**: CRUD de conductores (en desarrollo)
- **Vehículos**: Gestión de flota y ESP32 (en desarrollo)
- **Sesiones**: Historial y análisis (en desarrollo)
- **Alertas**: Gestión detallada (en desarrollo)

### 🗺️ Monitoreo
- **Mapa**: Vista en tiempo real de vehículos (próximamente)
- **Reportes**: Análisis y exportación (próximamente)

## 🔧 Scripts Disponibles

```bash
# Desarrollo
npm run dev              # Servidor de desarrollo
npm run build           # Construir para producción
npm run preview         # Vista previa de producción

# Calidad de código
npm run lint            # Linter ESLint
npm run lint:fix        # Corregir errores de lint
npm run type-check      # Verificar tipos TypeScript

# Testing
npm run test            # Ejecutar tests
npm run test:ui         # Tests con interfaz
npm run test:coverage   # Cobertura de tests
```

## 🎨 Sistema de Diseño

### Colores
- **Primary**: Azul (#3B82F6) - Acciones principales
- **Secondary**: Púrpura (#8B5CF6) - Acentos
- **Success**: Verde (#10B981) - Éxito
- **Warning**: Amarillo (#F59E0B) - Advertencias
- **Error**: Rojo (#EF4444) - Errores
- **Info**: Cian (#06B6D4) - Información

### Tipografía
- **Font**: Inter (sistema)
- **Tamaños**: 2xs a 9xl
- **Pesos**: 300-800

### Animaciones
- **Entrada**: Fade-in, slide-up, scale-in
- **Transiciones**: 200-300ms suaves
- **Hover**: Scale y shadow effects
- **Loading**: Pulse y spin

## 🔌 Integración con Backend

### API Endpoints
- **Base URL**: `http://localhost:3000/api`
- **Autenticación**: JWT tokens
- **WebSocket**: `ws://localhost:3000`

### Servicios
- **authService**: Login, registro, perfil
- **dashboardService**: Métricas, alertas, sesiones

### Real-time
- **Socket.IO**: Conexión automática al autenticarse
- **Eventos**: Alertas, actualizaciones de sesión, estado de vehículos
- **Notificaciones**: Toast automáticos para alertas críticas

## 🛡️ Seguridad

### Autenticación
- **JWT tokens**: Almacenamiento seguro
- **Auto-refresh**: Renovación automática
- **Auto-logout**: En errores de autenticación

### Validación
- **Zod schemas**: Validación de formularios
- **TypeScript**: Type safety
- **Sanitización**: Prevención XSS

## 📱 Responsive Design

### Breakpoints
- **xs**: 475px - Móviles pequeños
- **sm**: 640px - Móviles
- **md**: 768px - Tablets
- **lg**: 1024px - Laptops
- **xl**: 1280px - Desktops
- **2xl**: 1536px - Pantallas grandes
- **3xl**: 1600px - Ultra wide

### Componentes
- **Sidebar**: Drawer en móvil, fijo en desktop
- **Header**: Responsive con menús colapsables
- **Cards**: Grid adaptativo
- **Tablas**: Scroll horizontal en móvil

## 🚀 Optimizaciones

### Performance
- **Lazy loading**: Páginas cargadas bajo demanda
- **Code splitting**: Chunks separados por funcionalidad
- **Tree shaking**: Eliminación de código no usado
- **Memoización**: React.memo, useCallback, useMemo

### Bundle
- **Vite**: Build tool moderno y rápido
- **Minificación**: Código comprimido
- **Compresión**: Gzip ready
- **Source maps**: Para debugging

## 🔮 Próximas Funcionalidades

### Inmediatas
- [ ] Completar páginas de gestión (conductores, vehículos)
- [ ] Integrar Leaflet para mapas interactivos
- [ ] Añadir exportación de datos (CSV/PDF)
- [ ] Implementar notificaciones push

### Futuras
- [ ] PWA con soporte offline
- [ ] Análisis avanzados con más gráficos
- [ ] Internacionalización (i18n)
- [ ] Tests automatizados completos
- [ ] Accesibilidad WCAG 2.1 AA

## 🤝 Contribución

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver `LICENSE` para más detalles.

## 👥 Autores

- **Ariel Samaniego** - *Desarrollo Frontend* - [aesamaniego@sudamericano.edu.ec]

## 🙏 Agradecimientos

- React team por el excelente framework
- Tailwind CSS por el sistema de diseño
- Framer Motion por las animaciones
- Heroicons por los iconos hermosos
- Toda la comunidad open source

---

**¡Construyendo un futuro más seguro en las carreteras! 🚛✨**

