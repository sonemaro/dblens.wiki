# State Management

## 1. Overview

### 1.1 State Categories
```mermaid
graph TD
    subgraph "Application State"
        US[User State]
        CS[Connection State]
        LS[Layout State]
        TS[Tab State]
        ES[Editor State]
    end

    US --> |Contains| UP[User Preferences]
    CS --> |Contains| CD[Connection Details]
    LS --> |Contains| LC[Layout Configuration]
    TS --> |Contains| TC[Tab Content]
    ES --> |Contains| EC[Editor Content]
```

### 1.2 State Hierarchy
```
└── Root State
    ├── User
    │   ├── Authentication
    │   └── Preferences
    │
    ├── Connections
    │   ├── Servers
    │   ├── Current Connection
    │   └── Schema Selection
    │
    ├── Layout
    │   ├── Sidebar State
    │   ├── Panel Dimensions
    │   └── Component Visibility
    │
    ├── Tabs
    │   ├── Open Tabs
    │   ├── Active Tab
    │   └── Tab History
    │
    └── Editors
        ├── Content
        ├── Cursor Position
        └── Scroll State
```

## 2. State Models

### 2.1 User State
```typescript
interface UserState {
    id: number;
    preferences: {
        theme: 'light' | 'dark';
        editorSettings: {
            fontSize: number;
            tabSize: number;
            keyMap: string;
            lineWrapping: boolean;
        };
        layoutSettings: {
            sidebarWidth: number;
            editorHeight: number;
        };
    };
}
```

### 2.2 Connection State
```typescript
interface ConnectionState {
    servers: {
        id: number;
        name: string;
        host: string;
        port: number;
        service: string;
        username: string;
    }[];
    currentServer: number | null;
    currentSchema: string | null;
    status: 'connected' | 'disconnected' | 'error';
}
```

### 2.3 Layout State
```typescript
interface LayoutState {
    sidebar: {
        width: number;
        isCollapsed: boolean;
        lastWidth: number;
    };
    panels: {
        [panelId: string]: {
            height: number;
            width: number;
            isVisible: boolean;
            position: number;
        };
    };
    objectTree: {
        expandedNodes: string[];
        selectedNode: string | null;
        scrollPosition: number;
    };
}
```

### 2.4 Tab State
```typescript
interface TabState {
    tabs: {
        [tabId: string]: {
            id: string;
            type: 'query' | 'object' | 'package';
            title: string;
            timestamp: number;
            state: {
                content?: string;
                objectName?: string;
                objectType?: string;
                cursorPosition?: {
                    line: number;
                    ch: number;
                };
                scrollPosition?: number;
            };
        };
    };
    activeTab: string | null;
    tabOrder: string[];
}
```

## 3. State Persistence Strategy

### 3.1 Database Schema
```sql
-- Example GORM-compatible structures

-- User Preferences
type UserPreference struct {
    gorm.Model
    UserID      uint
    Category    string
    Key         string
    Value       string
}

-- Layout State
type LayoutState struct {
    gorm.Model
    UserID      uint
    Component   string
    State       json.RawMessage
    UpdatedAt   time.Time
}

-- Tab State
type TabState struct {
    gorm.Model
    UserID      uint
    TabID       string
    Type        string
    Title       string
    State       json.RawMessage
    IsActive    bool
    Position    int
    UpdatedAt   time.Time
}
```

### 3.2 Persistence Flow
```mermaid
sequenceDiagram
    participant C as Component
    participant R as Redux Store
    participant A as API
    participant D as Database

    C->>R: State Change
    R->>R: Update Local State
    R->>A: Persist State (Debounced)
    A->>D: Save State
    D-->>A: Confirm
    A-->>R: Success/Error
```

## 4. State Recovery

### 4.1 Recovery Process
```mermaid
sequenceDiagram
    participant App as Application
    participant API as API
    participant DB as Database
    participant Store as Redux Store

    App->>API: Initialize
    API->>DB: Fetch User State
    DB-->>API: User Preferences
    API->>DB: Fetch Layout State
    DB-->>API: Layout Configuration
    API->>DB: Fetch Tab State
    DB-->>API: Open Tabs
    API-->>App: Combined State
    App->>Store: Initialize Store
    Store-->>App: Ready
```

### 4.2 Recovery Priority
1. User Authentication
2. User Preferences
3. Connection Settings
4. Layout State
5. Tab State
6. Editor Content

## 5. State Synchronization

### 5.1 Debounce Strategy
```typescript
interface DebouncedState {
    key: string;
    value: any;
    timestamp: number;
    retryCount: number;
}

const DEBOUNCE_DELAYS = {
    layout: 500,    // Layout changes
    editor: 1000,   // Editor content
    tabs: 300,      // Tab changes
    preferences: 200 // User preferences
};
```

### 5.2 Conflict Resolution
```typescript
interface StateVersion {
    component: string;
    version: number;
    timestamp: number;
    state: any;
}

const resolveConflict = (local: StateVersion, remote: StateVersion): StateVersion => {
    if (local.version > remote.version) return local;
    if (local.version < remote.version) return remote;
    return local.timestamp > remote.timestamp ? local : remote;
};
```

## 6. Performance Considerations

### 6.1 State Optimization
- Selective persistence based on state importance
- Compression for large state objects
- Cleanup of obsolete state
- Batch updates for related state changes

### 6.2 Storage Optimization
```typescript
interface StorageStrategy {
    immediate: string[]; // States requiring immediate persistence
    debounced: string[]; // States that can be debounced
    batched: string[];   // States that can be batched
    lazy: string[];      // States that can be persisted during idle time
}
```
