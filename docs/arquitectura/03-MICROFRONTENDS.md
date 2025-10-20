# 📦 Microfrontends - Módulos Independientes

## 📋 Tabla de Contenidos
1. [¿Qué es un Microfrontend?](#qué-es-un-microfrontend)
2. [Cuándo crear un Microfrontend](#cuándo-crear-un-microfrontend)
3. [Estructura de un Microfrontend](#estructura-de-un-microfrontend)
4. [Implementación](#implementación)
5. [Comunicación](#comunicación)
6. [Desarrollo Local](#desarrollo-local)
7. [Build y Deploy](#build-y-deploy)

---

## 🎯 ¿Qué es un Microfrontend?

Un **Microfrontend** es una aplicación React independiente que:
- Vive en su propio repositorio
- Tiene su propio ciclo de release
- Se despliega independientemente
- Se integra dinámicamente en la Shell Application

**Analogía**: Es como una aplicación móvil que instalas desde una tienda de apps - funciona sola pero también puede comunicarse con otras apps.

---

## 🤔 Cuándo crear un Microfrontend

### ✅ **CREAR MICROFRONTEND SI:**

| Criterio | Descripción | Ejemplo GEDO |
|----------|-------------|--------------|
| **Complejidad Alta** | >10,000 líneas de código | Consultas Expedientes con 50+ filtros |
| **Equipo Dedicado** | 3+ desarrolladores full-time | Equipo de Firma Digital |
| **Release Independiente** | Ciclo propio de deploys | Generación de Documentos con templates que cambian semanalmente |
| **Alto Tráfico** | Necesita escalar separado | Reportes estadísticos con queries pesadas |
| **Tecnología Diferente** | Stack especializado | Visor de PDFs con React-PDF |
| **Dominio de Negocio Claro** | Bounded context bien definido | Módulo de Licitaciones |

### ❌ **MANTENER EN MONOLITO SI:**

| Criterio | Descripción | Ejemplo GEDO |
|----------|-------------|--------------|
| **Complejidad Baja** | <5,000 líneas de código | Dashboard con widgets |
| **Acoplamiento Alto** | Depende mucho de otros módulos | Perfil de usuario |
| **Cambios Infrecuentes** | Actualiza 1-2 veces al año | Página de ayuda/FAQ |
| **Equipo Compartido** | Mismo equipo trabaja en varios módulos | Configuraciones generales |

---

## 📁 Estructura de un Microfrontend

```
mfe-consultas-expedientes/
├── src/
│   ├── bootstrap.tsx              # Entry point real
│   ├── App.tsx                    # Root component del MFE
│   │
│   ├── pages/                     # Páginas del MFE
│   │   ├── ConsultasPage.tsx
│   │   ├── FiltrosPage.tsx
│   │   └── DetalleExpedientePage.tsx
│   │
│   ├── components/                # Componentes locales
│   │   ├── ExpedienteCard.tsx
│   │   ├── FiltroAvanzado.tsx
│   │   └── TablaResultados.tsx
│   │
│   ├── hooks/                     # Custom hooks
│   │   ├── useExpedientes.ts
│   │   └── useFiltros.ts
│   │
│   ├── services/                  # API calls
│   │   └── expedientesService.ts
│   │
│   ├── store/                     # Estado local del MFE
│   │   └── consultasStore.ts
│   │
│   ├── types/                     # TypeScript types
│   │   └── expediente.ts
│   │
│   └── utils/                     # Utilidades locales
│       └── formatters.ts
│
├── public/
├── module-federation.config.ts    # Configuración MF
├── vite.config.ts
├── package.json
└── README.md
```

---

## ⚙️ Implementación

### **1. Module Federation Config (Remoto)**

```typescript
// module-federation.config.ts
import { defineConfig } from '@originjs/vite-plugin-federation';

export default defineConfig({
  name: 'consultasApp',
  filename: 'remoteEntry.js',
  exposes: {
    './App': './src/bootstrap.tsx',
  },
  shared: {
    react: {
      singleton: true,
      requiredVersion: '^18.3.1',
    },
    'react-dom': {
      singleton: true,
      requiredVersion: '^18.3.1',
    },
    '@mui/material': {
      singleton: true,
      requiredVersion: '^6.1.7',
    },
    '@tanstack/react-query': {
      singleton: true,
    },
  },
});
```

**Explicación:**
- `name`: Identificador único del microfrontend
- `filename`: Nombre del archivo de entrada remoto
- `exposes`: Qué componentes exporta (Shell los puede importar)
- `shared`: Dependencias compartidas con Shell (se cargan una sola vez)

---

### **2. Bootstrap Pattern**

```typescript
// src/index.tsx (Entry point)
import('./bootstrap').catch(err => {
  console.error('Error loading MFE:', err);
});
```

```typescript
// src/bootstrap.tsx (Real entry)
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';

const root = ReactDOM.createRoot(
  document.getElementById('root') as HTMLElement
);

root.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

**¿Por qué este pattern?**
- Module Federation necesita que las dependencias compartidas se carguen antes
- El import dinámico asegura que React, React-DOM, etc. estén disponibles
- Evita errores de "Shared module is not available"

---

### **3. App Component (Interfaz con Shell)**

```typescript
// src/App.tsx
import { useEffect } from 'react';
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import { QueryClientProvider } from '@tanstack/react-query';
import { ConsultasPage } from './pages/ConsultasPage';

interface MFEProps {
  // Props que recibe de la Shell
  user?: {
    id: string;
    name: string;
    email: string;
    permissions: string[];
  };
  apiClient?: any;
  eventBus?: {
    emit: (event: string, data: any) => void;
    on: (event: string, callback: Function) => void;
    off: (event: string, callback: Function) => void;
  };
  theme?: any;
  basePath?: string;
}

export default function App(props: MFEProps) {
  const { user, apiClient, eventBus, theme, basePath = '/consultas' } = props;
  
  // Suscribirse a eventos de otros MFEs
  useEffect(() => {
    if (!eventBus) return;
    
    const handleExpedienteSelected = (data: any) => {
      console.log('[MFE Consultas] Expediente selected:', data);
      // Actualizar estado local si es necesario
    };
    
    eventBus.on('expediente:selected', handleExpedienteSelected);
    
    return () => {
      eventBus.off('expediente:selected', handleExpedienteSelected);
    };
  }, [eventBus]);
  
  // Emitir eventos a otros MFEs
  const handleSelectExpediente = (expediente: any) => {
    eventBus?.emit('expediente:selected', expediente);
  };
  
  return (
    <BrowserRouter basename={basePath}>
      <Routes>
        <Route path="/" element={<ConsultasPage user={user} />} />
        <Route path="/filtros" element={<FiltrosPage />} />
        <Route path="/detalle/:id" element={<DetallePage />} />
      </Routes>
    </BrowserRouter>
  );
}

// Modo standalone para desarrollo local
if (process.env.NODE_ENV === 'development' && !window.__POWERED_BY_QIANKUN__) {
  const root = ReactDOM.createRoot(
    document.getElementById('root') as HTMLElement
  );
  
  root.render(
    <App
      user={{ id: '1', name: 'Dev User', email: 'dev@test.com', permissions: [] }}
      basePath="/"
    />
  );
}
```

---

## 🔗 Comunicación entre Shell y Microfrontends

### **1. Props (Shell → MFE)**

```typescript
// Shell pasa datos al MFE via props
<MicrofrontendLoader
  name="consultas"
  props={{
    user: currentUser,
    apiClient: apiClient,
    eventBus: eventBus,
    theme: currentTheme,
  }}
/>
```

**Uso en MFE:**
```typescript
export default function App({ user, apiClient }: MFEProps) {
  // Usar directamente
  const { data } = useQuery({
    queryKey: ['expedientes'],
    queryFn: () => apiClient.get('/expedientes'),
  });
  
  return <h1>Bienvenido, {user.name}</h1>;
}
```

---

### **2. Event Bus (MFE ↔ MFE)**

```typescript
// MFE A: Emite evento
const handleSelectExpediente = (exp: Expediente) => {
  eventBus.emit('expediente:selected', {
    id: exp.id,
    numero: exp.numero,
    timestamp: Date.now(),
  });
};

// MFE B: Escucha evento
useEffect(() => {
  const handler = (data: any) => {
    setExpedienteActivo(data);
    navigate(`/detalle/${data.id}`);
  };
  
  eventBus.on('expediente:selected', handler);
  return () => eventBus.off('expediente:selected', handler);
}, []);
```

**Eventos Comunes:**
- `expediente:selected` - Expediente seleccionado
- `documento:generated` - Documento generado
- `firma:completed` - Firma completada
- `user:updated` - Usuario actualizado
- `notification:new` - Nueva notificación

---

### **3. Shared State (Zustand Store)**

```typescript
// Shell expone store global
const useSharedStore = create((set) => ({
  selectedExpediente: null,
  setSelectedExpediente: (exp) => set({ selectedExpediente: exp }),
}));

// MFE A: Actualiza estado
const { setSelectedExpediente } = useSharedStore();
setSelectedExpediente(expediente);

// MFE B: Lee estado
const { selectedExpediente } = useSharedStore();
```

---

### **4. LocalStorage (Persistencia)**

```typescript
// MFE guarda datos para otros MFEs
localStorage.setItem('gedo:expediente:current', JSON.stringify(expediente));

// Otro MFE lee
const expediente = JSON.parse(
  localStorage.getItem('gedo:expediente:current') || 'null'
);
```

---

## 🛠️ Desarrollo Local

### **Modo Standalone**

```bash
# 1. Instalar dependencias
npm install

# 2. Ejecutar en modo desarrollo
npm run dev

# 3. Acceder a http://localhost:3001
# El MFE corre independiente de la Shell
```

```typescript
// vite.config.ts para desarrollo standalone
export default defineConfig({
  server: {
    port: 3001,
    cors: true,
  },
  define: {
    'process.env.STANDALONE': JSON.stringify(true),
  },
});
```

### **Modo Integrado con Shell**

```bash
# Terminal 1: Shell
cd shell-app
npm run dev  # puerto 3000

# Terminal 2: MFE Consultas
cd mfe-consultas
npm run dev  # puerto 3001

# Terminal 3: MFE Generación
cd mfe-generacion
npm run dev  # puerto 3002
```

```typescript
// Shell apunta a localhost en desarrollo
const remotes = {
  consultasApp: process.env.NODE_ENV === 'development'
    ? 'http://localhost:3001/remoteEntry.js'
    : 'https://cdn.gedo.gob.ar/mfe-consultas@latest/remoteEntry.js',
};
```

---

## 📦 Build y Deploy

### **1. Build para Producción**

```json
// package.json
{
  "scripts": {
    "build": "tsc && vite build",
    "build:analyze": "vite build --mode analyze"
  }
}
```

```bash
npm run build
```

**Output:**
```
dist/
├── assets/
│   ├── index-abc123.js       # Bundle principal
│   ├── vendor-def456.js      # Dependencias
│   └── index-ghi789.css      # Estilos
├── remoteEntry.js            # Entry point para Module Federation
└── index.html                # Para standalone
```

---

### **2. Versionado Semántico**

```json
// package.json
{
  "name": "@gedo/mfe-consultas",
  "version": "1.2.3"  // MAJOR.MINOR.PATCH
}
```

- **MAJOR**: Cambios que rompen compatibilidad (breaking changes)
- **MINOR**: Nuevas features compatibles hacia atrás
- **PATCH**: Bug fixes

---

### **3. Deploy a CDN**

```bash
# Build
npm run build

# Deploy a S3/CloudFront
aws s3 sync dist/ s3://gedo-mfe-consultas/1.2.3/
aws cloudfront create-invalidation --distribution-id XXX --paths "/*"

# URL final
https://cdn.gedo.gob.ar/mfe-consultas@1.2.3/remoteEntry.js
```

---

### **4. Estrategias de Deploy**

#### **A. Versión Fija (Más Seguro)**
```typescript
// Shell apunta a versión específica
remotes: {
  consultasApp: 'https://cdn.gedo.gob.ar/mfe-consultas@1.2.3/remoteEntry.js'
}
```
- ✅ Control total de versiones
- ✅ Rollback fácil
- ❌ Requiere redeploy de Shell para actualizar MFE

#### **B. Versión Latest (Más Ágil)**
```typescript
// Shell apunta a @latest
remotes: {
  consultasApp: 'https://cdn.gedo.gob.ar/mfe-consultas@latest/remoteEntry.js'
}
```
- ✅ MFEs se actualizan sin tocar Shell
- ✅ Deploy más rápido
- ❌ Riesgo de breaking changes

#### **C. Versión por Ambiente (Recomendado)**
```typescript
// Shell usa variable de ambiente
const MFE_VERSION = process.env.VITE_MFE_CONSULTAS_VERSION || '1.2.3';

remotes: {
  consultasApp: `https://cdn.gedo.gob.ar/mfe-consultas@${MFE_VERSION}/remoteEntry.js`
}
```
- ✅ Flexibilidad por ambiente
- ✅ Control de versiones
- ✅ Testing de versiones específicas

---

## 🔍 Debugging

### **Herramientas Chrome DevTools**

```javascript
// Console commands
__webpack_require__.m  // Ver módulos cargados
__webpack_require__.c  // Ver caché de módulos
__webpack_require__.f  // Ver funciones de carga

// Ver qué MFEs están cargados
Object.keys(__webpack_require__.c).filter(k => k.startsWith('webpack/container'))
```

### **Module Federation DevTools**

```bash
npm install --save-dev @module-federation/dashboard-plugin
```

```typescript
// vite.config.ts
import { ModuleFederationPlugin } from '@module-federation/dashboard-plugin';

plugins: [
  ModuleFederationPlugin({
    dashboardURL: 'http://localhost:3333',
  }),
],
```

---

## ✅ Checklist de Creación de MFE

- [ ] Crear repositorio separado
- [ ] Configurar Module Federation
- [ ] Implementar Bootstrap pattern
- [ ] Definir interfaz de props
- [ ] Suscribirse a eventos relevantes
- [ ] Modo standalone funcional
- [ ] Testing unitario
- [ ] Testing de integración con Shell
- [ ] Documentar API del MFE
- [ ] Setup CI/CD pipeline
- [ ] Deploy a CDN
- [ ] Monitoreo y logs

---

## 📊 Métricas de un Buen Microfrontend

| Métrica | Valor Objetivo | Razón |
|---------|----------------|-------|
| Bundle Size | <500KB (gzipped) | Performance |
| First Load | <2 segundos | UX |
| Dependencies | <20 externas | Mantenibilidad |
| Test Coverage | >80% | Calidad |
| Build Time | <2 minutos | DX |
| Deploy Time | <5 minutos | Agilidad |

---

**Próximo documento**: `04-COMUNICACION.md` - Patrones de comunicación entre módulos
