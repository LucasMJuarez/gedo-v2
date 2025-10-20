# 📚 Documentación de Arquitectura - GEDO v2.0

## 🎯 Introducción

Esta carpeta contiene la documentación completa de la **Arquitectura Híbrida** propuesta para el sistema GEDO (Gestión Electrónica de Documentos Oficiales) del Gobierno de la Ciudad de Buenos Aires.

La arquitectura híbrida combina:
- **Monolito Modular**: Para módulos simples y componentes compartidos
- **Microfrontends**: Para módulos complejos, autónomos y escalables

---

## 📖 Documentos Disponibles

### 1. [**Visión General**](./01-VISION-GENERAL.md)
**Tiempo de lectura**: 15 minutos

Introducción a la arquitectura híbrida, componentes principales y flujos de datos.

**Contenido**:
- ¿Qué es la arquitectura híbrida?
- Componentes principales (Shell, Módulos, Microfrontends)
- Diagramas de arquitectura
- Flujos de navegación
- Ventajas del enfoque híbrido

**Para quién**: Project Managers, Tech Leads, Arquitectos

---

### 2. [**Shell Application**](./02-SHELL-APPLICATION.md)
**Tiempo de lectura**: 25 minutos

Documentación técnica completa de la aplicación orquestadora.

**Contenido**:
- Responsabilidades de la Shell
- Estructura de carpetas
- Implementación técnica (Module Federation)
- Ciclo de vida de carga
- Configuración de Vite
- Providers y Context

**Para quién**: Desarrolladores Frontend Senior, Tech Leads

---

### 3. [**Microfrontends**](./03-MICROFRONTENDS.md)
**Tiempo de lectura**: 30 minutos

Guía completa para crear, desarrollar y desplegar microfrontends.

**Contenido**:
- Cuándo crear un microfrontend (criterios)
- Estructura de carpetas
- Module Federation remoto
- Bootstrap pattern
- Desarrollo standalone
- Build y deployment
- Versionado
- Debugging

**Para quién**: Desarrolladores Frontend, DevOps

---

### 4. [**Comunicación**](./04-COMUNICACION.md)
**Tiempo de lectura**: 35 minutos

Patrones y mejores prácticas de comunicación entre módulos.

**Contenido**:
- Event Bus (implementación completa)
- Shared State con Zustand
- Props drilling
- Custom Events
- Casos de uso reales
- Catálogo de eventos estándar
- Debugging de eventos
- Best practices

**Para quién**: Desarrolladores Frontend, Arquitectos

---

## 🎓 Ruta de Aprendizaje Recomendada

### **Para Project Managers / Product Owners**
```
1. Visión General (01) → 15 min
2. Leer sección "Ventajas" de cada documento → 10 min

Total: 25 minutos
```

### **Para Arquitectos / Tech Leads**
```
1. Visión General (01) → 15 min
2. Shell Application (02) → 25 min
3. Microfrontends (03) → 30 min
4. Comunicación (04) → 20 min (enfoque en patrones)

Total: 90 minutos
```

### **Para Desarrolladores Frontend**
```
1. Visión General (01) → 15 min
2. Shell Application (02) → 25 min (implementación)
3. Microfrontends (03) → 30 min (completo)
4. Comunicación (04) → 35 min (implementación completa)

Total: 105 minutos
```

### **Para DevOps / SRE**
```
1. Visión General (01) → 10 min (overview)
2. Microfrontends (03) → Sección "Build y Deploy" → 15 min

Total: 25 minutos
```

---

## 🏗️ Arquitectura en Resumen

```
┌─────────────────────────────────────────────────────────────┐
│              NAVEGADOR DEL USUARIO                           │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ↓
┌─────────────────────────────────────────────────────────────┐
│           🎯 SHELL APPLICATION (HOST)                        │
│  ┌──────────────────────────────────────────────────┐       │
│  │ • Autenticación (Keycloak)                       │       │
│  │ • Router (TanStack Router)                       │       │
│  │ • Event Bus                                      │       │
│  │ • Shared State (Zustand)                         │       │
│  │ • Design System (Obelisco + MUI v6)             │       │
│  │ • Layout (Header, Footer, Sidebar)               │       │
│  └──────────────────────────────────────────────────┘       │
│                                                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Dashboard  │  │   Profile    │  │   Settings   │      │
│  │  (Monolito)  │  │  (Monolito)  │  │  (Monolito)  │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                     │
       ┌─────────────┼─────────────┐
       │             │             │
       ↓             ↓             ↓
┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│   📄 MFE 1  │ │   📝 MFE 2  │ │   ✍️ MFE 3  │
│  Consultas  │ │ Generación  │ │    Firma    │
│ Expedientes │ │ Documentos  │ │   Digital   │
│             │ │             │ │             │
│ Repo: mfe-  │ │ Repo: mfe-  │ │ Repo: mfe-  │
│ consultas   │ │ generacion  │ │ firma       │
└─────────────┘ └─────────────┘ └─────────────┘
```

---

## 🔑 Conceptos Clave

### **Shell Application**
Aplicación React principal que:
- Carga primero en el navegador
- Provee servicios compartidos
- Orquesta la carga de microfrontends
- Mantiene estado global

### **Microfrontend**
Aplicación React independiente que:
- Vive en su propio repositorio
- Se despliega independientemente
- Se integra dinámicamente en la Shell
- Tiene su propio ciclo de vida

### **Module Federation**
Tecnología de Webpack/Vite que permite:
- Cargar código JavaScript remotamente
- Compartir dependencias (React, MUI)
- Evitar duplicación de código
- Integración en runtime (no build time)

### **Event Bus**
Sistema de mensajería que permite:
- Comunicación desacoplada entre MFEs
- Pub/Sub pattern
- Historial de eventos
- Debugging facilitado

### **Shared State**
Store global (Zustand) que:
- Mantiene datos compartidos
- Sincroniza entre módulos
- Persiste en localStorage
- Optimiza re-renders

---

## 📊 Decisión: Monolito vs Microfrontend

```mermaid
graph TD
    A[Nuevo Módulo] --> B{>10k líneas?}
    B -->|Sí| C{Equipo dedicado?}
    B -->|No| Z[Monolito]
    
    C -->|Sí| D{Release independiente?}
    C -->|No| Z
    
    D -->|Sí| E{Alto tráfico?}
    D -->|No| Z
    
    E -->|Sí| Y[Microfrontend]
    E -->|No| F{Tecnología diferente?}
    
    F -->|Sí| Y
    F -->|No| Z
    
    Y[🎯 MICROFRONTEND]
    Z[📦 MONOLITO]
```

---

## 🛠️ Stack Tecnológico

### **Shell Application**
```
- React 18.3+
- Vite 6.3+
- TypeScript 5.4+
- TanStack Router
- Zustand (State)
- React Query (Data Fetching)
- Material-UI v6
- Module Federation
```

### **Microfrontends**
```
- React 18.3+ (recomendado para consistencia)
- Vite 6.3+
- TypeScript 5.4+
- Module Federation
- Librerías propias según necesidad
```

### **Backend**
```
- Node.js + Express (BFF)
- Java/Spring Boot (Microservicios)
- PostgreSQL (Base de datos)
- Redis (Cache)
- RabbitMQ (Mensajería)
```

---

## 📈 Métricas de Éxito

| Métrica | Objetivo | Frecuencia de Medición |
|---------|----------|----------------------|
| **Performance** |
| First Load Time | <3 segundos | Semanal |
| MFE Load Time | <1 segundo | Semanal |
| Lighthouse Score | >90 | Mensual |
| **Quality** |
| Test Coverage | >80% | Por commit |
| TypeScript Strict | 100% | Por PR |
| Bundle Size | <500KB gzip | Por release |
| **Developer Experience** |
| Build Time | <2 minutos | Diario |
| Hot Reload | <1 segundo | Diario |
| **Business** |
| Deploy Frequency | 2-3 por semana | Semanal |
| Mean Time to Recovery | <1 hora | Por incidente |
| Change Failure Rate | <5% | Mensual |

---

## 🚀 Próximos Pasos

### **Para Empezar a Implementar**:

1. **Fase de Setup** (Semana 1-2)
   - [ ] Crear repositorio `gedo-shell`
   - [ ] Configurar Vite + Module Federation
   - [ ] Implementar autenticación básica
   - [ ] Setup CI/CD pipeline

2. **Fase de Foundation** (Semana 3-4)
   - [ ] Implementar Event Bus
   - [ ] Configurar Shared State
   - [ ] Crear Design System base
   - [ ] Migrar Dashboard (primer módulo)

3. **Fase de Microfrontends** (Semana 5-8)
   - [ ] Extraer Consultas como MFE
   - [ ] Implementar comunicación
   - [ ] Testing e2e
   - [ ] Deploy a staging

4. **Fase de Producción** (Semana 9+)
   - [ ] Monitoreo y observabilidad
   - [ ] Performance optimization
   - [ ] Security audit
   - [ ] Go live gradual (canary deployment)

---

## 📞 Contacto y Soporte

### **Equipo de Arquitectura**
- **Tech Lead**: [Nombre]
- **Arquitecto Frontend**: [Nombre]
- **DevOps Lead**: [Nombre]

### **Canales de Comunicación**
- **Slack**: #gedo-arquitectura
- **Email**: gedo-tech@nttdata.com
- **Wiki**: https://wiki.nttdata.com/gedo

### **Reuniones**
- **Daily Standup**: 9:30 AM
- **Architecture Review**: Viernes 14:00
- **Demo**: Cada 2 semanas

---

## 📄 Licencia y Versionado

- **Versión de Documentación**: 1.0.0
- **Última Actualización**: Octubre 2025
- **Autor**: Equipo GEDO - NTT DATA EMEAL
- **Licencia**: Confidencial - Gobierno CABA

---

## 🔄 Changelog

### v1.0.0 (Octubre 2025)
- ✅ Documentación inicial completa
- ✅ Visión general de arquitectura híbrida
- ✅ Guía de Shell Application
- ✅ Guía de Microfrontends
- ✅ Patrones de comunicación

---

**💡 Tip**: Empieza leyendo el documento `01-VISION-GENERAL.md` para obtener una visión completa del sistema antes de profundizar en los detalles técnicos.
