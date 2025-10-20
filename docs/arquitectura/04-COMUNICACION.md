# 🔗 Comunicación y Coordinación entre Módulos

## 📋 Tabla de Contenidos
1. [Patrones de Comunicación](#patrones-de-comunicación)
2. [Event Bus Detallado](#event-bus-detallado)
3. [Shared State](#shared-state)
4. [Props Drilling](#props-drilling)
5. [Custom Events](#custom-events)
6. [Casos de Uso Reales](#casos-de-uso-reales)

---

## 🎯 Patrones de Comunicación

En una arquitectura híbrida, tenemos varios patrones para que los módulos se comuniquen:

```
┌─────────────────────────────────────────────────────────────┐
│                    SHELL APPLICATION                         │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐            │
│  │  Event Bus │  │   Shared   │  │    Props   │            │
│  │            │  │   Store    │  │   System   │            │
│  └─────┬──────┘  └──────┬─────┘  └─────┬──────┘            │
└────────┼─────────────────┼──────────────┼───────────────────┘
         │                 │              │
    ┌────┴────┐       ┌────┴────┐    ┌───┴────┐
    │         │       │         │    │        │
┌───▼───┐ ┌──▼────┐ ┌▼─────┐ ┌─▼───┐│ ┌──────▼──┐
│ MFE 1 │ │ MFE 2 │ │Module│ │MFE 3││ │ Module  │
│Consul.│ │Genera.│ │Dashbo│ │Firma││ │ Profile │
└───────┘ └───────┘ └──────┘ └─────┘└ └─────────┘
```

---

## 📡 Event Bus Detallado

### **Implementación Completa**

```typescript
// src/core/eventBus/EventBus.ts

export interface EventPayload {
  source: string;
  timestamp: number;
  data: any;
}

export interface EventListener {
  id: string;
  callback: (payload: EventPayload) => void;
  once?: boolean;
}

export class EventBus {
  private listeners: Map<string, EventListener[]> = new Map();
  private eventHistory: Array<{ event: string; payload: EventPayload }> = [];
  private maxHistorySize = 50;
  
  /**
   * Emitir un evento a todos los listeners
   */
  emit(event: string, data: any, source: string = 'unknown'): void {
    const payload: EventPayload = {
      source,
      timestamp: Date.now(),
      data,
    };
    
    // Guardar en historial
    this.eventHistory.push({ event, payload });
    if (this.eventHistory.length > this.maxHistorySize) {
      this.eventHistory.shift();
    }
    
    // Log para debugging
    console.log(
      `%c[EventBus] 📤 ${event}`,
      'color: #4CAF50; font-weight: bold',
      { source, data }
    );
    
    // Notificar a todos los listeners
    const eventListeners = this.listeners.get(event) || [];
    const listenersToRemove: string[] = [];
    
    eventListeners.forEach((listener) => {
      try {
        listener.callback(payload);
        
        // Si es "once", marcar para remover
        if (listener.once) {
          listenersToRemove.push(listener.id);
        }
      } catch (error) {
        console.error(`[EventBus] Error in listener for "${event}":`, error);
      }
    });
    
    // Remover listeners "once"
    if (listenersToRemove.length > 0) {
      this.listeners.set(
        event,
        eventListeners.filter(l => !listenersToRemove.includes(l.id))
      );
    }
  }
  
  /**
   * Suscribirse a un evento
   */
  on(event: string, callback: (payload: EventPayload) => void): () => void {
    const listenerId = `${event}_${Date.now()}_${Math.random()}`;
    
    if (!this.listeners.has(event)) {
      this.listeners.set(event, []);
    }
    
    this.listeners.get(event)!.push({
      id: listenerId,
      callback,
      once: false,
    });
    
    console.log(
      `%c[EventBus] 📥 Subscribed to "${event}"`,
      'color: #2196F3; font-weight: bold'
    );
    
    // Retornar función de desuscripción
    return () => this.off(event, listenerId);
  }
  
  /**
   * Suscribirse a un evento una sola vez
   */
  once(event: string, callback: (payload: EventPayload) => void): () => void {
    const listenerId = `${event}_${Date.now()}_${Math.random()}`;
    
    if (!this.listeners.has(event)) {
      this.listeners.set(event, []);
    }
    
    this.listeners.get(event)!.push({
      id: listenerId,
      callback,
      once: true,
    });
    
    return () => this.off(event, listenerId);
  }
  
  /**
   * Desuscribirse de un evento
   */
  off(event: string, listenerId: string): void {
    const eventListeners = this.listeners.get(event);
    if (!eventListeners) return;
    
    this.listeners.set(
      event,
      eventListeners.filter(l => l.id !== listenerId)
    );
    
    console.log(
      `%c[EventBus] 📤 Unsubscribed from "${event}"`,
      'color: #FF9800; font-weight: bold'
    );
  }
  
  /**
   * Obtener historial de eventos
   */
  getHistory(eventFilter?: string): Array<{ event: string; payload: EventPayload }> {
    if (eventFilter) {
      return this.eventHistory.filter(h => h.event === eventFilter);
    }
    return [...this.eventHistory];
  }
  
  /**
   * Limpiar todos los listeners
   */
  clear(): void {
    this.listeners.clear();
    console.log('%c[EventBus] 🧹 All listeners cleared', 'color: #F44336');
  }
  
  /**
   * Obtener estadísticas
   */
  getStats(): {
    totalEvents: number;
    eventTypes: string[];
    listenerCounts: Record<string, number>;
  } {
    const eventTypes = Array.from(this.listeners.keys());
    const listenerCounts: Record<string, number> = {};
    
    eventTypes.forEach(event => {
      listenerCounts[event] = this.listeners.get(event)?.length || 0;
    });
    
    return {
      totalEvents: this.eventHistory.length,
      eventTypes,
      listenerCounts,
    };
  }
}

// Instancia singleton
export const eventBus = new EventBus();
```

### **Provider para React**

```typescript
// src/core/eventBus/EventBusProvider.tsx
import React, { createContext, useContext } from 'react';
import { EventBus, eventBus } from './EventBus';

const EventBusContext = createContext<EventBus | null>(null);

export const EventBusProvider: React.FC<{ children: React.ReactNode }> = ({ children }) => {
  return (
    <EventBusContext.Provider value={eventBus}>
      {children}
    </EventBusContext.Provider>
  );
};

export const useEventBus = () => {
  const context = useContext(EventBusContext);
  if (!context) {
    throw new Error('useEventBus must be used within EventBusProvider');
  }
  return context;
};
```

### **Custom Hook para usar eventos**

```typescript
// src/core/eventBus/useEvent.ts
import { useEffect } from 'react';
import { useEventBus } from './EventBusProvider';
import { EventPayload } from './EventBus';

export const useEvent = (
  event: string,
  callback: (payload: EventPayload) => void,
  deps: any[] = []
) => {
  const eventBus = useEventBus();
  
  useEffect(() => {
    const unsubscribe = eventBus.on(event, callback);
    return unsubscribe;
  }, [event, ...deps]);
};

export const useEventOnce = (
  event: string,
  callback: (payload: EventPayload) => void
) => {
  const eventBus = useEventBus();
  
  useEffect(() => {
    const unsubscribe = eventBus.once(event, callback);
    return unsubscribe;
  }, [event]);
};
```

---

## 🎪 Casos de Uso Reales

### **Caso 1: Seleccionar Expediente**

```typescript
// ====== MFE CONSULTAS ======
// Usuario hace click en un expediente

import { useEventBus } from '@/core/eventBus/EventBusProvider';

const ConsultasPage = () => {
  const eventBus = useEventBus();
  
  const handleSelectExpediente = (expediente: Expediente) => {
    // Emitir evento
    eventBus.emit(
      'expediente:selected',
      {
        id: expediente.id,
        numero: expediente.numeroSade,
        tema: expediente.tema,
        estado: expediente.estado,
      },
      'mfe-consultas'
    );
    
    // También guardar en localStorage para persistencia
    localStorage.setItem('gedo:expediente:current', JSON.stringify(expediente));
  };
  
  return (
    <div>
      {expedientes.map(exp => (
        <ExpedienteCard
          key={exp.id}
          expediente={exp}
          onClick={() => handleSelectExpediente(exp)}
        />
      ))}
    </div>
  );
};
```

```typescript
// ====== MFE GENERACIÓN ======
// Escuchar cuando se selecciona un expediente

import { useEvent } from '@/core/eventBus/useEvent';
import { useState } from 'react';

const GeneracionPage = () => {
  const [expedienteContext, setExpedienteContext] = useState(null);
  
  // Suscribirse al evento
  useEvent('expediente:selected', (payload) => {
    console.log('[MFE Generación] Expediente recibido:', payload.data);
    setExpedienteContext(payload.data);
    
    // Mostrar notificación
    toast.info(`Expediente ${payload.data.numero} cargado`);
  });
  
  return (
    <div>
      {expedienteContext && (
        <div>
          <h3>Generando documento para:</h3>
          <p>Expediente: {expedienteContext.numero}</p>
          <p>Tema: {expedienteContext.tema}</p>
        </div>
      )}
    </div>
  );
};
```

---

### **Caso 2: Documento Generado**

```typescript
// ====== MFE GENERACIÓN ======
// Usuario genera un documento

const DocumentGenerator = () => {
  const eventBus = useEventBus();
  const navigate = useNavigate();
  
  const handleGenerateDocument = async () => {
    try {
      const documento = await apiClient.post('/documentos/generate', data);
      
      // Emitir evento de éxito
      eventBus.emit(
        'documento:generated',
        {
          documentoId: documento.id,
          expedienteId: expedienteContext.id,
          tipo: 'Resolución',
          url: documento.url,
        },
        'mfe-generacion'
      );
      
      // Navegar a firma
      navigate('/firma');
      
    } catch (error) {
      // Emitir evento de error
      eventBus.emit(
        'documento:generation:failed',
        { error: error.message },
        'mfe-generacion'
      );
    }
  };
  
  return <button onClick={handleGenerateDocument}>Generar</button>;
};
```

```typescript
// ====== MFE FIRMA ======
// Preparar documento para firma

const FirmaPage = () => {
  const [documentoParaFirmar, setDocumentoParaFirmar] = useState(null);
  
  useEvent('documento:generated', (payload) => {
    const { documentoId, url } = payload.data;
    
    // Cargar documento para firma
    setDocumentoParaFirmar({ id: documentoId, url });
    
    // Notificar al usuario
    toast.success('Documento listo para firmar');
  });
  
  return (
    <div>
      {documentoParaFirmar && (
        <DocumentoViewer
          url={documentoParaFirmar.url}
          onFirmar={() => handleFirmar(documentoParaFirmar.id)}
        />
      )}
    </div>
  );
};
```

---

### **Caso 3: Notificaciones Globales**

```typescript
// ====== SHELL ======
// Listener global de notificaciones

const AppLayout = () => {
  const [notifications, setNotifications] = useState([]);
  
  useEvent('notification:new', (payload) => {
    const notification = {
      id: Date.now(),
      ...payload.data,
      timestamp: payload.timestamp,
    };
    
    setNotifications(prev => [notification, ...prev]);
    
    // Auto-remover después de 5 segundos
    setTimeout(() => {
      setNotifications(prev => prev.filter(n => n.id !== notification.id));
    }, 5000);
  });
  
  return (
    <div>
      <Header />
      <NotificationPanel notifications={notifications} />
      <main>
        <Outlet />
      </main>
    </div>
  );
};
```

```typescript
// ====== CUALQUIER MFE ======
// Emitir notificación

const SomeComponent = () => {
  const eventBus = useEventBus();
  
  const showNotification = (message: string, type: string) => {
    eventBus.emit(
      'notification:new',
      {
        message,
        type, // 'success' | 'error' | 'warning' | 'info'
      },
      'mfe-consultas'
    );
  };
  
  return (
    <button onClick={() => showNotification('Operación exitosa', 'success')}>
      Guardar
    </button>
  );
};
```

---

## 🗄️ Shared State (Zustand)

### **Store Global**

```typescript
// src/core/store/sharedStore.ts
import { create } from 'zustand';
import { devtools, persist } from 'zustand/middleware';

interface Expediente {
  id: string;
  numero: string;
  tema: string;
  estado: string;
}

interface User {
  id: string;
  name: string;
  email: string;
  permissions: string[];
}

interface SharedState {
  // User
  user: User | null;
  setUser: (user: User | null) => void;
  
  // Expediente actual
  selectedExpediente: Expediente | null;
  setSelectedExpediente: (exp: Expediente | null) => void;
  
  // UI State
  sidebarOpen: boolean;
  toggleSidebar: () => void;
  
  // Notifications
  notifications: Array<{
    id: string;
    message: string;
    type: string;
  }>;
  addNotification: (notif: any) => void;
  removeNotification: (id: string) => void;
}

export const useSharedStore = create<SharedState>()(
  devtools(
    persist(
      (set) => ({
        // User
        user: null,
        setUser: (user) => set({ user }),
        
        // Expediente
        selectedExpediente: null,
        setSelectedExpediente: (exp) => set({ selectedExpediente: exp }),
        
        // UI
        sidebarOpen: true,
        toggleSidebar: () => set((state) => ({ sidebarOpen: !state.sidebarOpen })),
        
        // Notifications
        notifications: [],
        addNotification: (notif) => set((state) => ({
          notifications: [...state.notifications, notif],
        })),
        removeNotification: (id) => set((state) => ({
          notifications: state.notifications.filter(n => n.id !== id),
        })),
      }),
      {
        name: 'gedo-shared-storage',
        partialize: (state) => ({
          // Solo persistir estas propiedades
          user: state.user,
          selectedExpediente: state.selectedExpediente,
          sidebarOpen: state.sidebarOpen,
        }),
      }
    )
  )
);
```

### **Uso en Componentes**

```typescript
// ====== CUALQUIER COMPONENTE ======

import { useSharedStore } from '@/core/store/sharedStore';

const SomeComponent = () => {
  // Leer del store
  const user = useSharedStore((state) => state.user);
  const selectedExpediente = useSharedStore((state) => state.selectedExpediente);
  
  // Actualizar el store
  const setSelectedExpediente = useSharedStore((state) => state.setSelectedExpediente);
  
  const handleSelect = (exp) => {
    setSelectedExpediente(exp);
  };
  
  return (
    <div>
      <p>Usuario: {user?.name}</p>
      <p>Expediente: {selectedExpediente?.numero}</p>
    </div>
  );
};
```

---

## 📝 Guía de Eventos Estándar

### **Convención de Nombres**

```
[dominio]:[acción]:[estado opcional]

Ejemplos:
- expediente:selected
- expediente:updated
- documento:generated
- documento:generation:failed
- firma:completed
- firma:rejected
- user:logged:in
- user:logged:out
- notification:new
```

### **Catálogo de Eventos GEDO**

```typescript
// src/core/eventBus/events.ts

export const EVENTS = {
  // Expedientes
  EXPEDIENTE_SELECTED: 'expediente:selected',
  EXPEDIENTE_UPDATED: 'expediente:updated',
  EXPEDIENTE_DELETED: 'expediente:deleted',
  
  // Documentos
  DOCUMENTO_GENERATED: 'documento:generated',
  DOCUMENTO_GENERATION_FAILED: 'documento:generation:failed',
  DOCUMENTO_UPLOADED: 'documento:uploaded',
  
  // Firma
  FIRMA_COMPLETED: 'firma:completed',
  FIRMA_REJECTED: 'firma:rejected',
  FIRMA_PENDING: 'firma:pending',
  
  // Usuario
  USER_LOGGED_IN: 'user:logged:in',
  USER_LOGGED_OUT: 'user:logged:out',
  USER_UPDATED: 'user:updated',
  
  // Notificaciones
  NOTIFICATION_NEW: 'notification:new',
  NOTIFICATION_READ: 'notification:read',
  
  // Navegación
  NAVIGATION_CHANGED: 'navigation:changed',
  
  // UI
  SIDEBAR_TOGGLED: 'sidebar:toggled',
  THEME_CHANGED: 'theme:changed',
} as const;
```

---

## 🔍 Debugging de Eventos

### **Event Inspector Component**

```typescript
// src/shared/components/EventInspector.tsx
import { useEffect, useState } from 'react';
import { useEventBus } from '@/core/eventBus/EventBusProvider';

export const EventInspector = () => {
  const eventBus = useEventBus();
  const [history, setHistory] = useState([]);
  const [stats, setStats] = useState(null);
  
  useEffect(() => {
    const interval = setInterval(() => {
      setHistory(eventBus.getHistory());
      setStats(eventBus.getStats());
    }, 1000);
    
    return () => clearInterval(interval);
  }, []);
  
  return (
    <div style={{ position: 'fixed', bottom: 0, right: 0, background: 'white', border: '1px solid #ccc', padding: '1rem', maxHeight: '400px', overflow: 'auto' }}>
      <h3>Event Bus Inspector</h3>
      
      <div>
        <h4>Stats</h4>
        <p>Total Events: {stats?.totalEvents}</p>
        <p>Event Types: {stats?.eventTypes.length}</p>
      </div>
      
      <div>
        <h4>Recent Events</h4>
        {history.slice(-10).reverse().map((h, i) => (
          <div key={i} style={{ borderBottom: '1px solid #eee', padding: '0.5rem 0' }}>
            <strong>{h.event}</strong>
            <br />
            <small>{new Date(h.payload.timestamp).toLocaleTimeString()}</small>
            <br />
            <small>Source: {h.payload.source}</small>
          </div>
        ))}
      </div>
    </div>
  );
};
```

---

## ✅ Best Practices

### **DO ✅**
- Usar nombres descriptivos para eventos
- Incluir metadata útil en el payload
- Manejar errores en listeners
- Desuscribirse en cleanup (useEffect return)
- Documentar eventos públicos
- Usar TypeScript para payloads

### **DON'T ❌**
- Crear dependencias circulares de eventos
- Pasar objetos mutables grandes en eventos
- Abusar de eventos para todo (usar props cuando sea simple)
- Olvidar desuscribirse (memory leaks)
- Usar eventos para lógica crítica sin fallback

---

**Próximo documento**: `05-ROUTING.md` - Estrategia de navegación y deep linking
