# 🎯 Shell Application - Aplicación Orquestadora

## 📋 Tabla de Contenidos
1. [¿Qué es la Shell Application?](#qué-es-la-shell-application)
2. [Responsabilidades](#responsabilidades)
3. [Estructura de Carpetas](#estructura-de-carpetas)
4. [Implementación Técnica](#implementación-técnica)
5. [Ciclo de Vida](#ciclo-de-vida)
6. [Configuración](#configuración)

---

## 🎯 ¿Qué es la Shell Application?

La **Shell Application** (también llamada **Host** o **Container**) es la aplicación principal que:
- Se ejecuta primero cuando el usuario accede al sistema
- Contiene la infraestructura compartida
- Orquesta la carga de microfrontends
- Provee servicios centralizados a todos los módulos

**Analogía**: Es como el sistema operativo de tu computadora - gestiona recursos, coordina aplicaciones, pero no hace todo el trabajo directamente.

---

## 📦 Responsabilidades

### 1. **Autenticación y Autorización**
```typescript
// Shell maneja el flujo de login
const ShellApp = () => {
  const { user, isAuthenticated, login, logout } = useAuth();
  
  if (!isAuthenticated) {
    return <LoginPage onLogin={login} />;
  }
  
  return <AppLayout user={user} onLogout={logout} />;
};
```

**¿Por qué en la Shell?**
- Token único para toda la aplicación
- Refresh token centralizado
- Single sign-on (SSO) simplificado
- Auditoría centralizada

---

### 2. **Routing Global**
```typescript
// Shell define rutas para módulos y microfrontends
const routes = [
  // Rutas internas (monolito)
  { path: '/dashboard', component: Dashboard },
  { path: '/perfil', component: UserProfile },
  
  // Rutas remotas (microfrontends)
  { path: '/consultas/*', remote: 'consultasApp' },
  { path: '/generacion/*', remote: 'generacionApp' },
  { path: '/firma/*', remote: 'firmaApp' },
];
```

**¿Por qué en la Shell?**
- URL consistentes en toda la app
- Deep linking funciona correctamente
- Browser back/forward funciona
- SEO y compartir links

---

### 3. **Layout y Navegación**
```typescript
// Header, Footer, Sidebar compartidos
<AppLayout>
  <Header user={user} onNavigate={navigate} />
  <div className="content">
    <Sidebar activeRoute={currentRoute} />
    <main>
      <Outlet /> {/* Aquí se renderizan módulos/MFEs */}
    </main>
  </div>
  <Footer />
</AppLayout>
```

**¿Por qué en la Shell?**
- UI consistente en toda la aplicación
- Navegación unificada
- Branding centralizado
- Cambios de layout afectan todo

---

### 4. **Design System y Theming**
```typescript
// Shell provee theme a todos
<ThemeProvider theme={gedoTheme}>
  <CssBaseline />
  <App />
</ThemeProvider>
```

**¿Por qué en la Shell?**
- Estilos consistentes
- Theme switching centralizado
- Componentes compartidos cargados una vez
- Menor bundle size total

---

### 5. **State Management Compartido**
```typescript
// Store global para datos compartidos
const useSharedStore = create((set) => ({
  user: null,
  notifications: [],
  selectedExpediente: null,
  
  setUser: (user) => set({ user }),
  addNotification: (notif) => set((state) => ({
    notifications: [...state.notifications, notif]
  })),
  setSelectedExpediente: (exp) => set({ selectedExpediente: exp }),
}));
```

**¿Por qué en la Shell?**
- Datos compartidos entre MFEs
- Single source of truth
- Sincronización automática
- Menos duplicación

---

### 6. **Event Bus (Comunicación)**
```typescript
// Sistema de eventos para comunicación entre MFEs
class EventBus {
  private listeners = new Map<string, Set<Function>>();
  
  emit(event: string, data: any) {
    console.log(`[EventBus] Emitting: ${event}`, data);
    this.listeners.get(event)?.forEach(fn => fn(data));
  }
  
  on(event: string, callback: Function) {
    if (!this.listeners.has(event)) {
      this.listeners.set(event, new Set());
    }
    this.listeners.get(event)!.add(callback);
  }
  
  off(event: string, callback: Function) {
    this.listeners.get(event)?.delete(callback);
  }
}

export const eventBus = new EventBus();
```

**¿Por qué en la Shell?**
- Comunicación desacoplada entre MFEs
- MFEs no necesitan conocerse entre sí
- Pub/Sub pattern
- Fácil debugging de eventos

---

### 7. **Error Handling Global**
```typescript
// Error boundary que captura errores de MFEs
<ErrorBoundary
  fallback={<ErrorPage />}
  onError={(error, errorInfo) => {
    logger.error('MFE Error:', error);
    analytics.trackError(error);
  }}
>
  <MicrofrontendLoader name="consultas" />
</ErrorBoundary>
```

**¿Por qué en la Shell?**
- Errores de un MFE no tumban toda la app
- Logging centralizado
- UI de error consistente
- Recovery strategies

---

### 8. **API Client Compartido**
```typescript
// Axios instance configurada
const apiClient = axios.create({
  baseURL: process.env.VITE_API_URL,
  timeout: 10000,
});

// Interceptors para auth
apiClient.interceptors.request.use((config) => {
  const token = getAuthToken();
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// Interceptors para refresh token
apiClient.interceptors.response.use(
  (response) => response,
  async (error) => {
    if (error.response?.status === 401) {
      await refreshAuthToken();
      return apiClient.request(error.config);
    }
    return Promise.reject(error);
  }
);
```

**¿Por qué en la Shell?**
- Auth headers automáticos
- Refresh token centralizado
- Retry logic unificado
- Logging de requests

---

## 📁 Estructura de Carpetas

```
shell-app/
├── src/
│   ├── main.tsx                    # Entry point
│   ├── App.tsx                     # Root component
│   │
│   ├── core/                       # Servicios core
│   │   ├── auth/
│   │   │   ├── AuthProvider.tsx
│   │   │   ├── useAuth.ts
│   │   │   └── authService.ts
│   │   ├── router/
│   │   │   ├── RouterProvider.tsx
│   │   │   └── routes.ts
│   │   ├── api/
│   │   │   ├── apiClient.ts
│   │   │   └── queryClient.ts
│   │   ├── eventBus/
│   │   │   └── EventBus.ts
│   │   └── store/
│   │       └── sharedStore.ts
│   │
│   ├── layout/                     # Layout components
│   │   ├── AppLayout.tsx
│   │   ├── Header.tsx
│   │   ├── Footer.tsx
│   │   └── Sidebar.tsx
│   │
│   ├── modules/                    # Módulos internos (monolito)
│   │   ├── dashboard/
│   │   │   ├── Dashboard.tsx
│   │   │   └── DashboardWidgets.tsx
│   │   ├── profile/
│   │   │   └── UserProfile.tsx
│   │   └── settings/
│   │       └── Settings.tsx
│   │
│   ├── microfrontends/             # MFE loaders
│   │   ├── MicrofrontendLoader.tsx
│   │   ├── useLoadMicrofrontend.ts
│   │   └── registry.ts             # Registro de MFEs
│   │
│   ├── shared/                     # Componentes compartidos
│   │   ├── components/
│   │   │   ├── Button.tsx
│   │   │   ├── Input.tsx
│   │   │   └── Modal.tsx
│   │   ├── hooks/
│   │   │   ├── useDebounce.ts
│   │   │   └── useLocalStorage.ts
│   │   └── utils/
│   │       ├── formatters.ts
│   │       └── validators.ts
│   │
│   ├── theme/                      # Design system
│   │   ├── theme.ts
│   │   ├── globalStyles.ts
│   │   └── components/
│   │
│   └── types/                      # TypeScript types
│       ├── auth.ts
│       ├── api.ts
│       └── shared.ts
│
├── public/
├── module-federation.config.ts     # Module Federation
├── vite.config.ts
└── package.json
```

---

## ⚙️ Implementación Técnica

### **1. Module Federation Configuration**

```typescript
// module-federation.config.ts
import { defineConfig } from '@originjs/vite-plugin-federation';

export default defineConfig({
  name: 'shell',
  remotes: {
    consultasApp: {
      external: 'https://cdn.gedo.gob.ar/mfe-consultas@latest/remoteEntry.js',
      from: 'vite',
      format: 'esm',
    },
    generacionApp: {
      external: 'https://cdn.gedo.gob.ar/mfe-generacion@latest/remoteEntry.js',
      from: 'vite',
      format: 'esm',
    },
    firmaApp: {
      external: 'https://cdn.gedo.gob.ar/mfe-firma@latest/remoteEntry.js',
      from: 'vite',
      format: 'esm',
    },
  },
  shared: {
    react: { singleton: true, eager: true },
    'react-dom': { singleton: true, eager: true },
    '@mui/material': { singleton: true },
    'react-query': { singleton: true },
  },
});
```

---

### **2. Microfrontend Loader Component**

```typescript
// src/microfrontends/MicrofrontendLoader.tsx
import { lazy, Suspense } from 'react';
import { ErrorBoundary } from 'react-error-boundary';
import { CircularProgress } from '@mui/material';

interface MFELoaderProps {
  name: string;
  fallback?: React.ReactNode;
}

const mfeRegistry = {
  consultas: lazy(() => import('consultasApp/App')),
  generacion: lazy(() => import('generacionApp/App')),
  firma: lazy(() => import('firmaApp/App')),
};

export const MicrofrontendLoader = ({ name, fallback }: MFELoaderProps) => {
  const MFEComponent = mfeRegistry[name];
  
  if (!MFEComponent) {
    return <div>Microfrontend "{name}" not found</div>;
  }
  
  return (
    <ErrorBoundary
      fallback={<ErrorFallback mfeName={name} />}
      onError={(error) => console.error(`[MFE ${name}]`, error)}
    >
      <Suspense fallback={fallback || <LoadingFallback />}>
        <MFEComponent
          user={user}
          apiClient={apiClient}
          eventBus={eventBus}
          theme={theme}
        />
      </Suspense>
    </ErrorBoundary>
  );
};

const LoadingFallback = () => (
  <div style={{ display: 'flex', justifyContent: 'center', padding: '2rem' }}>
    <CircularProgress />
    <span>Cargando módulo...</span>
  </div>
);

const ErrorFallback = ({ mfeName }: { mfeName: string }) => (
  <div style={{ padding: '2rem', textAlign: 'center' }}>
    <h2>Error al cargar {mfeName}</h2>
    <p>Por favor, intenta recargar la página</p>
    <button onClick={() => window.location.reload()}>Recargar</button>
  </div>
);
```

---

### **3. Router Integration**

```typescript
// src/core/router/routes.tsx
import { createBrowserRouter } from 'react-router-dom';
import { AppLayout } from '@/layout/AppLayout';
import { Dashboard } from '@/modules/dashboard/Dashboard';
import { MicrofrontendLoader } from '@/microfrontends/MicrofrontendLoader';

export const router = createBrowserRouter([
  {
    path: '/',
    element: <AppLayout />,
    children: [
      // Módulos internos (monolito)
      {
        path: 'dashboard',
        element: <Dashboard />,
      },
      {
        path: 'perfil',
        element: <UserProfile />,
      },
      
      // Microfrontends
      {
        path: 'consultas/*',
        element: <MicrofrontendLoader name="consultas" />,
      },
      {
        path: 'generacion/*',
        element: <MicrofrontendLoader name="generacion" />,
      },
      {
        path: 'firma/*',
        element: <MicrofrontendLoader name="firma" />,
      },
    ],
  },
]);
```

---

### **4. Context Provider Setup**

```typescript
// src/App.tsx
import { QueryClientProvider } from '@tanstack/react-query';
import { RouterProvider } from 'react-router-dom';
import { ThemeProvider } from '@mui/material/styles';
import { AuthProvider } from '@/core/auth/AuthProvider';
import { EventBusProvider } from '@/core/eventBus/EventBusProvider';
import { queryClient } from '@/core/api/queryClient';
import { theme } from '@/theme/theme';
import { router } from '@/core/router/routes';

export default function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <ThemeProvider theme={theme}>
        <AuthProvider>
          <EventBusProvider>
            <RouterProvider router={router} />
          </EventBusProvider>
        </AuthProvider>
      </ThemeProvider>
    </QueryClientProvider>
  );
}
```

---

## 🔄 Ciclo de Vida

### **1. Carga Inicial**
```
Usuario accede → https://gedo.buenosaires.gob.ar
  ↓
1. Browser descarga index.html
  ↓
2. Browser carga Shell bundle (React + core)
  ↓
3. Shell verifica autenticación
  ↓
4. Si no autenticado → LoginPage
  ↓
5. Si autenticado → AppLayout + Dashboard
```

### **2. Navegación a Microfrontend**
```
Usuario click → "Consultar Expedientes"
  ↓
1. Router detecta ruta /consultas
  ↓
2. MicrofrontendLoader busca "consultas" en registry
  ↓
3. lazy() inicia descarga del bundle remoto
  ↓
4. Module Federation resuelve dependencias compartidas
  ↓
5. Suspense muestra fallback (spinner)
  ↓
6. Bundle descargado y parseado
  ↓
7. MFE Component se monta con props de Shell
  ↓
8. MFE renderiza su UI
```

### **3. Comunicación entre MFEs**
```
MFE A emite evento
  ↓
eventBus.emit('expediente:selected', data)
  ↓
Shell Event Bus propaga
  ↓
MFE B recibe evento (si está suscrito)
  ↓
MFE B actualiza su estado
```

---

## 🛠️ Configuración

### **package.json**
```json
{
  "name": "@gedo/shell",
  "version": "2.0.0",
  "scripts": {
    "dev": "vite --port 3000",
    "build": "tsc && vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^18.3.1",
    "react-dom": "^18.3.1",
    "react-router-dom": "^6.22.0",
    "@tanstack/react-query": "^5.28.0",
    "@mui/material": "^6.1.7",
    "zustand": "^4.5.0",
    "axios": "^1.6.7"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^4.2.1",
    "@originjs/vite-plugin-federation": "^1.3.5",
    "vite": "^6.3.5",
    "typescript": "^5.4.0"
  }
}
```

### **vite.config.ts**
```typescript
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import federation from '@originjs/vite-plugin-federation';

export default defineConfig({
  plugins: [
    react(),
    federation({
      name: 'shell',
      remotes: {
        consultasApp: 'https://cdn.gedo.gob.ar/mfe-consultas@latest/remoteEntry.js',
        generacionApp: 'https://cdn.gedo.gob.ar/mfe-generacion@latest/remoteEntry.js',
        firmaApp: 'https://cdn.gedo.gob.ar/mfe-firma@latest/remoteEntry.js',
      },
      shared: {
        react: { singleton: true },
        'react-dom': { singleton: true },
        '@mui/material': { singleton: true },
      },
    }),
  ],
  server: {
    port: 3000,
    cors: true,
  },
  build: {
    target: 'esnext',
    minify: 'esbuild',
    cssCodeSplit: true,
  },
});
```

---

## ✅ Checklist de Implementación

- [ ] Configurar Module Federation
- [ ] Implementar AuthProvider
- [ ] Setup Router con rutas internas y remotas
- [ ] Crear MicrofrontendLoader component
- [ ] Implementar Event Bus
- [ ] Configurar API Client con interceptors
- [ ] Setup Theme Provider
- [ ] Crear Error Boundaries
- [ ] Implementar Layout compartido
- [ ] Testing de carga de MFEs

---

**Próximo documento**: `03-MICROFRONTENDS.md` - Cómo crear y desplegar microfrontends
