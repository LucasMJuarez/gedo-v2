# 🏛️ Arquitectura Híbrida para GEDO - Visión General

## 📋 Índice
1. [Introducción](#introducción)
2. [Componentes Principales](#componentes-principales)
3. [Diagrama de Arquitectura](#diagrama-de-arquitectura)
4. [Flujo de Datos](#flujo-de-datos)
5. [Ventajas de este Enfoque](#ventajas-de-este-enfoque)

---

## 🎯 Introducción

La **Arquitectura Híbrida** combina lo mejor de dos mundos:
- **Monolito Modular**: Para módulos simples y componentes compartidos
- **Microfrontends**: Para módulos complejos, autónomos y de alta demanda

Esta arquitectura permite **evolución gradual** sin necesidad de una reescritura completa, minimizando riesgos y optimizando costos.

---

## 🏗️ Componentes Principales

### 1. **Shell Application** (Orquestador Central)
- **Responsabilidad**: Contenedor maestro que gestiona todo el ecosistema
- **Ubicación**: Aplicación React principal que corre en el navegador
- **Función**: 
  - Cargar y orquestar microfrontends
  - Proveer servicios compartidos
  - Gestionar autenticación y autorización
  - Routing global
  - Layout compartido (Header, Footer, Sidebar)

### 2. **Módulos Internos** (Parte del Monolito)
- **Responsabilidad**: Funcionalidades simples integradas en la Shell
- **Ubicación**: Dentro del repositorio principal
- **Ejemplos**:
  - Dashboard principal
  - Perfil de usuario
  - Configuraciones básicas
  - Componentes compartidos

### 3. **Microfrontends** (Aplicaciones Independientes)
- **Responsabilidad**: Módulos complejos con autonomía completa
- **Ubicación**: Repositorios separados
- **Ejemplos**:
  - Consultas de Expedientes
  - Generación de Documentos
  - Firma Digital
  - Reportes Avanzados

---

## 📊 Diagrama de Arquitectura

```
┌─────────────────────────────────────────────────────────────────────┐
│                         NAVEGADOR DEL USUARIO                        │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ↓
┌─────────────────────────────────────────────────────────────────────┐
│                    🎯 SHELL APPLICATION (HOST)                       │
│                                                                       │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  🔐 Servicios Core                                           │   │
│  │  ├─ Authentication (Keycloak/Auth0)                          │   │
│  │  ├─ Authorization (RBAC)                                     │   │
│  │  ├─ Router (TanStack Router)                                 │   │
│  │  ├─ State Management (Zustand)                               │   │
│  │  ├─ API Client (Axios + React Query)                         │   │
│  │  └─ Event Bus (Custom Events)                                │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                       │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  🎨 Design System                                            │   │
│  │  ├─ Obelisco (Gobierno CABA)                                 │   │
│  │  ├─ Material-UI v6 Components                                │   │
│  │  ├─ Theme Provider                                            │   │
│  │  └─ Shared Components Library                                │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                       │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  📱 Layout Compartido                                        │   │
│  │  ├─ Header (Navegación principal)                            │   │
│  │  ├─ Footer (Links institucionales)                           │   │
│  │  └─ Sidebar (Menú contextual)                                │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                       │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  📦 Módulos Internos (Monolito)                              │   │
│  │  ├─ Dashboard                                                 │   │
│  │  ├─ Perfil de Usuario                                         │   │
│  │  └─ Configuraciones                                           │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                       │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  🔌 Micro Frontend Loader                                    │   │
│  │  ├─ Module Federation Config                                 │   │
│  │  ├─ Dynamic Import System                                    │   │
│  │  └─ Error Boundaries per MFE                                 │   │
│  └─────────────────────────────────────────────────────────────┘   │
└───────────────────────────────────┬─────────────────────────────────┘
                                    │
                    ┌───────────────┼───────────────┐
                    │               │               │
                    ↓               ↓               ↓
        ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐
        │   📄 MFE 1       │ │   📝 MFE 2       │ │   ✍️ MFE 3       │
        │   CONSULTAS      │ │   GENERACIÓN     │ │   FIRMA          │
        │   EXPEDIENTES    │ │   DOCUMENTOS     │ │   DIGITAL        │
        │                  │ │                  │ │                  │
        │  ┌────────────┐  │ │  ┌────────────┐  │ │  ┌────────────┐  │
        │  │ React App  │  │ │  │ React App  │  │ │  │ React App  │  │
        │  │ Bundle     │  │ │  │ Bundle     │  │ │  │ Bundle     │  │
        │  └────────────┘  │ │  └────────────┘  │ │  └────────────┘  │
        │                  │ │                  │ │                  │
        │  ┌────────────┐  │ │  ┌────────────┐  │ │  ┌────────────┐  │
        │  │ Local      │  │ │  │ Local      │  │ │  │ Local      │  │
        │  │ State      │  │ │  │ State      │  │ │  │ State      │  │
        │  └────────────┘  │ │  └────────────┘  │ │  └────────────┘  │
        │                  │ │                  │ │                  │
        │  Repo: gedo-mfe  │ │  Repo: gedo-mfe  │ │  Repo: gedo-mfe  │
        │  -consultas      │ │  -generacion     │ │  -firma          │
        └──────────────────┘ └──────────────────┘ └──────────────────┘
                    │               │               │
                    └───────────────┼───────────────┘
                                    │
                                    ↓
        ┌───────────────────────────────────────────────────────────┐
        │              🌐 API GATEWAY / BFF LAYER                    │
        │                                                             │
        │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   │
        │  │ Expedientes  │  │ Documentos   │  │ Usuarios     │   │
        │  │ Service      │  │ Service      │  │ Service      │   │
        │  └──────────────┘  └──────────────┘  └──────────────┘   │
        └───────────────────────────────────────────────────────────┘
                                    │
                                    ↓
        ┌───────────────────────────────────────────────────────────┐
        │              💾 MICROSERVICIOS BACKEND                     │
        │              (Java, .NET, Node.js, Python)                 │
        └───────────────────────────────────────────────────────────┘
```

---

## 🔄 Flujo de Datos

### **Escenario 1: Usuario navega al Dashboard (Monolito)**

```
1. Usuario → http://gedo.buenosaires.gob.ar/dashboard
2. Shell App verifica autenticación
3. Shell App renderiza módulo interno "Dashboard"
4. Dashboard hace request a API → React Query cache
5. Renderiza UI usando componentes del Design System
```

**Diagrama:**
```
Usuario
  ↓
Shell App (verifica token JWT)
  ↓
Router → /dashboard (ruta interna)
  ↓
Dashboard Component (módulo monolito)
  ↓
React Query → API Gateway → Backend
  ↓
Render con Design System Components
```

---

### **Escenario 2: Usuario navega a Consultas Expedientes (Microfrontend)**

```
1. Usuario → http://gedo.buenosaires.gob.ar/consultas
2. Shell App detecta que /consultas es un microfrontend
3. Module Federation carga dinámicamente el bundle remoto
4. Microfrontend se monta en el contenedor de la Shell
5. Microfrontend recibe contexto compartido (auth, theme, router)
6. Microfrontend renderiza su UI autónoma
```

**Diagrama:**
```
Usuario
  ↓
Shell App (verifica token JWT)
  ↓
Router → /consultas (ruta remota)
  ↓
Module Federation Loader
  ↓
Fetch Remote Bundle: https://cdn.gedo.gob.ar/mfe-consultas@1.2.3/remoteEntry.js
  ↓
Mount Microfrontend Component
  ↓
Recibe props: { user, theme, apiClient, eventBus }
  ↓
Microfrontend renderiza UI independiente
  ↓
Local State + API calls propios
```

---

### **Escenario 3: Comunicación entre Microfrontends**

```
1. MFE Consultas: Usuario selecciona expediente
2. MFE Consultas emite evento: 'expediente:selected'
3. Event Bus (Shell) propaga evento
4. MFE Generación escucha evento y actualiza su estado
5. Usuario navega a MFE Generación
6. MFE Generación ya tiene contexto del expediente
```

**Diagrama:**
```
MFE Consultas
  ↓
eventBus.emit('expediente:selected', { id: 'EX-2025-123' })
  ↓
Shell App Event Bus
  ↓
eventBus.broadcast() → todos los MFE suscritos
  ↓
MFE Generación
  ↓
eventBus.on('expediente:selected', (data) => {
  setExpedienteContext(data);
})
```

---

## ✅ Ventajas de este Enfoque

### **1. Evolución Gradual**
- Empezar con monolito simple
- Extraer microfrontends solo cuando sea necesario
- Sin necesidad de reescritura completa

### **2. Autonomía de Equipos**
- Equipos pequeños trabajan en el monolito
- Equipos dedicados para microfrontends complejos
- Menos coordinación, más velocidad

### **3. Performance Optimizado**
- Código compartido (React, MUI) cargado una vez
- Lazy loading de microfrontends
- Bundle splitting automático
- Caching eficiente

### **4. Mantenibilidad**
- Código compartido centralizado en la Shell
- Microfrontends con dependencias propias
- Actualizaciones independientes por módulo

### **5. Resiliencia**
- Error Boundary por microfrontend
- Fallo de un MFE no tumba toda la app
- Fallback UI graceful

### **6. Developer Experience**
- Desarrollo local simple (monolito)
- Microfrontends en standalone mode
- Hot Module Replacement (HMR) rápido

---

## 🎯 Próximos Documentos

1. **Shell Application**: Configuración detallada
2. **Module Federation**: Implementación técnica
3. **Comunicación**: Event Bus y Shared State
4. **Routing**: Estrategia de navegación
5. **Deployment**: CI/CD y estrategias de release
6. **Seguridad**: Autenticación y autorización
7. **Monitoreo**: Observabilidad y debugging

---

**Última actualización**: Octubre 2025  
**Versión**: 1.0.0  
**Autor**: Equipo GEDO - NTT DATA EMEAL
