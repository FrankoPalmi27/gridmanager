# Sincronización Multi-Navegador - Grid Manager

**Fecha**: 2025-10-24
**Archivo Principal**: `apps/web/src/lib/crossBrowserSync.ts`
**Estado**: Implementado y funcional

---

## 🎯 Propósito

Sistema de sincronización de datos entre **diferentes navegadores** (Chrome ↔ Edge ↔ Firefox) mediante polling de localStorage.

### ¿Por qué existe este sistema?

**BroadcastChannel NO funciona entre navegadores diferentes**, solo entre pestañas del mismo navegador. Este sistema resuelve esa limitación usando:

1. **localStorage** como medio de comunicación compartido
2. **Marcadores de timestamp** para detectar cambios
3. **Polling cada 2 segundos** para verificar actualizaciones

---

## 🏗️ Arquitectura

```
┌─────────────────────────────────────────────────────────────┐
│                    CROSS-BROWSER SYNC                        │
└─────────────────────────────────────────────────────────────┘

Chrome (Tab 1)                      Edge (Tab 1)
┌──────────────┐                  ┌──────────────┐
│ AccountsStore│                  │ AccountsStore│
└──────┬───────┘                  └──────┬───────┘
       │                                  │
       │ updateMarker()                   │ checkForUpdates()
       │                                  │
       ▼                                  ▼
┌─────────────────────────────────────────────────────┐
│              localStorage (shared)                  │
│                                                     │
│  gridmanager-sync-marker:accounts                  │
│  {                                                  │
│    storeName: "accounts",                          │
│    lastUpdate: 1729785600000,                      │
│    operation: "create",                            │
│    recordId: "acc-123"                             │
│  }                                                  │
└─────────────────────────────────────────────────────┘
       ▲                                  │
       │                                  │
       │ write marker                     │ read marker
       │                                  │ (every 2 seconds)
┌──────┴───────┐                  ┌──────▼───────┐
│   Chrome     │                  │     Edge     │
│  (writes)    │                  │   (reads)    │
└──────────────┘                  └──────────────┘
```

---

## 📁 Estructura de Marcadores

### Formato del Marcador

```typescript
interface SyncMarker {
  storeName: string;           // Ej: "accounts", "products", "sales"
  lastUpdate: number;          // Timestamp en milisegundos
  operation: 'create' | 'update' | 'delete' | 'load';
  recordId?: string;           // ID del registro afectado (opcional)
}
```

### Ejemplo Real

```typescript
// Chrome crea una cuenta nueva
accountsStore.addAccount({ name: "Banco Galicia", balance: 50000 });

// Automáticamente se escribe en localStorage:
localStorage.setItem(
  'gridmanager-sync-marker:accounts',
  JSON.stringify({
    storeName: "accounts",
    lastUpdate: 1729785600000,
    operation: "create",
    recordId: "acc-123"
  })
);

// Edge detecta el cambio 2 segundos después y ejecuta:
accountsStore.loadAccounts(); // Refresca desde localStorage/API
```

---

## 🔄 Ciclo de Vida del Sistema

### 1. Registro de Store

```typescript
// En accountsStore.ts (o cualquier store)
import { crossBrowserSync } from '@/lib/crossBrowserSync';

// Al inicializar el store
const unregister = crossBrowserSync.register(
  'accounts',
  (marker: SyncMarker) => {
    console.log('Change detected from another browser:', marker);

    // Recargar datos según la operación
    if (marker.operation === 'create' || marker.operation === 'update') {
      loadAccounts(); // Refresca la lista
    } else if (marker.operation === 'delete') {
      loadAccounts(); // Refresca para eliminar el registro
    }
  }
);

// Al desmontar (cleanup)
return () => unregister();
```

### 2. Actualización de Marcador

```typescript
// Cada vez que un store modifica datos
crossBrowserSync.updateMarker(
  'accounts',      // Nombre del store
  'create',        // Operación realizada
  'acc-123'        // ID del registro (opcional)
);
```

### 3. Detección Automática

```typescript
// Polling interno cada 2 segundos
setInterval(() => {
  checkForUpdates('accounts');
}, POLL_INTERVAL); // 2000ms

// Si lastUpdate > lastKnownTimestamp
//   → Ejecutar callback registrado
//   → Actualizar lastKnownTimestamp
```

---

## 🛠️ Métodos Principales

### `register(storeName, callback)`

Registra un store para sincronización cross-browser.

```typescript
register(storeName: string, callback: SyncCallback): () => void
```

**Parámetros**:
- `storeName`: Identificador único del store (ej: `"accounts"`)
- `callback`: Función que se ejecuta cuando se detecta un cambio

**Retorna**:
- Función de limpieza para desregistrar

**Ejemplo**:
```typescript
const unregister = crossBrowserSync.register('products', (marker) => {
  console.log(`Product ${marker.operation}: ${marker.recordId}`);
  loadProducts();
});

// Cleanup al desmontar
return () => unregister();
```

### `updateMarker(storeName, operation, recordId?)`

Escribe un marcador de sincronización en localStorage.

```typescript
updateMarker(
  storeName: string,
  operation: 'create' | 'update' | 'delete' | 'load',
  recordId?: string
): void
```

**Ejemplo**:
```typescript
// Después de crear un producto
crossBrowserSync.updateMarker('products', 'create', product.id);

// Después de actualizar
crossBrowserSync.updateMarker('products', 'update', product.id);

// Después de eliminar
crossBrowserSync.updateMarker('products', 'delete', product.id);

// Después de cargar lista completa
crossBrowserSync.updateMarker('products', 'load');
```

### `stopAll()`

Detiene todo el polling (usado en cleanup global).

```typescript
stopAll(): void
```

---

## 📊 Integración con Stores

### Ejemplo Completo: AccountsStore

```typescript
// apps/web/src/store/accountsStore.ts

import { create } from 'zustand';
import { persist } from 'zustand/middleware';
import { crossBrowserSync } from '@/lib/crossBrowserSync';

interface AccountsState {
  accounts: Account[];
  addAccount: (account: Account) => void;
  updateAccount: (id: string, data: Partial<Account>) => void;
  deleteAccount: (id: string) => void;
  loadAccounts: () => void;
}

export const useAccountsStore = create<AccountsState>()(
  persist(
    (set, get) => ({
      accounts: [],

      // Cargar cuentas
      loadAccounts: async () => {
        const accounts = await accountsApi.getAll();
        set({ accounts });

        // Notificar a otros navegadores
        crossBrowserSync.updateMarker('accounts', 'load');
      },

      // Crear cuenta
      addAccount: async (account: Account) => {
        const newAccount = await accountsApi.create(account);
        set(state => ({ accounts: [...state.accounts, newAccount] }));

        // Notificar a otros navegadores
        crossBrowserSync.updateMarker('accounts', 'create', newAccount.id);
      },

      // Actualizar cuenta
      updateAccount: async (id: string, data: Partial<Account>) => {
        await accountsApi.update(id, data);
        set(state => ({
          accounts: state.accounts.map(acc =>
            acc.id === id ? { ...acc, ...data } : acc
          )
        }));

        // Notificar a otros navegadores
        crossBrowserSync.updateMarker('accounts', 'update', id);
      },

      // Eliminar cuenta
      deleteAccount: async (id: string) => {
        await accountsApi.delete(id);
        set(state => ({
          accounts: state.accounts.filter(acc => acc.id !== id)
        }));

        // Notificar a otros navegadores
        crossBrowserSync.updateMarker('accounts', 'delete', id);
      }
    }),
    {
      name: 'gridmanager-accounts-store'
    }
  )
);

// Registrar sincronización cross-browser
crossBrowserSync.register('accounts', (marker) => {
  console.log(`[Accounts] Change detected from another browser:`, marker);

  // Recargar cuentas para reflejar cambios
  useAccountsStore.getState().loadAccounts();
});
```

---

## ⚡ Performance y Consideraciones

### Ventajas

✅ **Funciona entre navegadores diferentes** (Chrome ↔ Edge ↔ Firefox)
✅ **No requiere backend** adicional
✅ **Sincronización automática** sin intervención del usuario
✅ **Logs detallados** para debugging

### Limitaciones

⚠️ **Polling cada 2 segundos**: No es tiempo real (latencia de hasta 2s)
⚠️ **Solo sincroniza marcadores**: Los datos reales se cargan desde localStorage o API
⚠️ **No detecta cambios durante cierre**: Si un navegador está cerrado, no recibirá actualizaciones hasta que se abra de nuevo
⚠️ **localStorage compartido**: Solo funciona en el mismo dispositivo (misma máquina)

### Optimizaciones Posibles

1. **Reducir intervalo de polling** (actualmente 2000ms):
   ```typescript
   const POLL_INTERVAL = 1000; // 1 segundo
   ```

2. **Batch de actualizaciones**:
   ```typescript
   // Agregar un buffer para evitar múltiples recargas
   let updateTimeout: NodeJS.Timeout;

   const debouncedLoad = () => {
     clearTimeout(updateTimeout);
     updateTimeout = setTimeout(() => {
       loadAccounts();
     }, 500);
   };
   ```

3. **Storage event como fallback**:
   ```typescript
   // Escuchar cambios directos en localStorage (mismo navegador)
   window.addEventListener('storage', (e) => {
     if (e.key?.startsWith('gridmanager-sync-marker:')) {
       // Trigger inmediato
       checkForUpdates(storeName);
     }
   });
   ```

---

## 🧪 Testing y Debugging

### Verificar que funciona

1. **Abrir Chrome**:
   ```bash
   npm run dev
   # Crear una cuenta desde Chrome
   ```

2. **Abrir Edge** (misma URL):
   ```
   http://localhost:5001
   ```

3. **Observar consola de Edge**:
   ```
   [CrossBrowserSync] 🔔 Change detected in accounts: create
   [Accounts] Change detected from another browser: {
     storeName: "accounts",
     lastUpdate: 1729785600000,
     operation: "create",
     recordId: "acc-123"
   }
   ```

4. **Verificar que la cuenta aparece en Edge** tras ~2 segundos

### Logs Útiles

```typescript
// En crossBrowserSync.ts
console.log(`[CrossBrowserSync] 🔄 Registering store: ${storeName}`);
console.log(`[CrossBrowserSync] ✅ Marker updated for ${storeName}:`, operation);
console.log(`[CrossBrowserSync] 🔔 Change detected in ${storeName}:`, marker.operation);
console.log(`[CrossBrowserSync] ⏰ Started polling for ${storeName}`);
console.log(`[CrossBrowserSync] 🛑 Stopping all polling`);
```

---

## 🔗 Relación con Otros Sistemas

### vs BroadcastChannel

| Característica | BroadcastChannel | CrossBrowserSync |
|----------------|------------------|------------------|
| **Navegadores diferentes** | ❌ No | ✅ Sí |
| **Mismo navegador (tabs)** | ✅ Sí | ✅ Sí |
| **Latencia** | Instantáneo | ~2 segundos |
| **Complejidad** | Baja | Media |
| **Soporte** | Moderno | Universal |

**Recomendación**: Usar **ambos** en paralelo:
- BroadcastChannel para sincronización instantánea entre tabs del mismo navegador
- CrossBrowserSync para sincronización entre navegadores diferentes

### Integración con syncStorage

```typescript
// syncStorage.ts
export const loadWithSync = async (config) => {
  const data = await config.apiLoad();

  // Actualizar marcador para notificar otros navegadores
  crossBrowserSync.updateMarker(config.storeName, 'load');

  return data;
};

export const createWithSync = async (config, record) => {
  const created = await config.apiCreate(record);

  // Actualizar marcador con ID del registro creado
  crossBrowserSync.updateMarker(config.storeName, 'create', created.id);

  return created;
};
```

---

## 📋 Checklist de Implementación

### Para Agregar un Nuevo Store

- [ ] Importar `crossBrowserSync` en el archivo del store
- [ ] Registrar el store con `crossBrowserSync.register()`
- [ ] Definir callback que recarga datos
- [ ] Agregar `updateMarker()` después de cada mutación:
  - [ ] `create` → después de `addX()`
  - [ ] `update` → después de `updateX()`
  - [ ] `delete` → después de `deleteX()`
  - [ ] `load` → después de `loadX()`
- [ ] Probar en dos navegadores diferentes
- [ ] Verificar logs en consola

### Ejemplo Mínimo

```typescript
// 1. Importar
import { crossBrowserSync } from '@/lib/crossBrowserSync';

// 2. Registrar (fuera del store)
crossBrowserSync.register('mystore', (marker) => {
  useMyStore.getState().loadData();
});

// 3. Actualizar marcadores en cada mutación
addItem: async (item) => {
  const created = await api.create(item);
  set(state => ({ items: [...state.items, created] }));

  crossBrowserSync.updateMarker('mystore', 'create', created.id);
}
```

---

## 🚨 Errores Comunes

### Error 1: "No se sincronizan los cambios"

**Causa**: No se está llamando `updateMarker()` después de mutaciones

**Solución**:
```typescript
// ❌ Incorrecto
addAccount: async (account) => {
  await accountsApi.create(account);
  set({ accounts: [...get().accounts, account] });
  // Falta: crossBrowserSync.updateMarker(...)
}

// ✅ Correcto
addAccount: async (account) => {
  await accountsApi.create(account);
  set({ accounts: [...get().accounts, account] });
  crossBrowserSync.updateMarker('accounts', 'create', account.id);
}
```

### Error 2: "Se recarga infinitamente"

**Causa**: El callback de `register()` vuelve a disparar `updateMarker()`

**Solución**:
```typescript
// ❌ Incorrecto (loop infinito)
crossBrowserSync.register('accounts', (marker) => {
  loadAccounts(); // Esto dispara updateMarker() de nuevo
});

loadAccounts: async () => {
  const accounts = await api.getAll();
  set({ accounts });
  crossBrowserSync.updateMarker('accounts', 'load'); // Loop!
}

// ✅ Correcto (evitar updateMarker en recargas automáticas)
loadAccounts: async (fromSync = false) => {
  const accounts = await api.getAll();
  set({ accounts });

  // Solo actualizar marcador si NO viene de sync
  if (!fromSync) {
    crossBrowserSync.updateMarker('accounts', 'load');
  }
}

crossBrowserSync.register('accounts', (marker) => {
  loadAccounts(true); // Pasar flag para evitar loop
});
```

### Error 3: "No funciona en producción"

**Causa**: localStorage puede estar deshabilitado o limpio

**Solución**:
```typescript
// Agregar validación en crossBrowserSync.ts
if (typeof window === 'undefined' || !window.localStorage) {
  console.warn('[CrossBrowserSync] localStorage not available');
  return;
}
```

---

## 🎯 Próximos Pasos

### Stores Pendientes de Integración

- [ ] `productsStore` - Sincronizar productos entre navegadores
- [ ] `salesStore` - Sincronizar ventas entre navegadores
- [ ] `customersStore` - Sincronizar clientes entre navegadores
- [ ] `suppliersStore` - Sincronizar proveedores entre navegadores

### Mejoras Futuras

1. **WebSocket para tiempo real** (eliminar polling):
   ```typescript
   const ws = new WebSocket('wss://api.gridmanager.com/sync');
   ws.onmessage = (event) => {
     const marker = JSON.parse(event.data);
     triggerCallback(marker);
   };
   ```

2. **Sincronización multi-dispositivo**:
   - Requiere backend para persistir marcadores
   - Usar Firebase Realtime Database o Supabase Realtime

3. **Conflict resolution**:
   - Detectar modificaciones concurrentes
   - Implementar "last write wins" o merge strategies

---

**Última actualización**: 2025-10-24
**Estado**: Implementado y funcional
**Siguiente revisión**: Después de integrar con todos los stores
