# Frontend Component Architecture

## 1. Component Hierarchy
```mermaid
graph TD
    A[App] --> B[AuthWrapper]
    B --> C[MainLayout]
    
    C --> D[NavigationBar]
    C --> E[Sidebar]
    C --> F[MainContent]
    
    D --> D1[ServerSelector]
    D --> D2[SchemaSelector]
    D --> D3[UserMenu]
    
    E --> E1[IconBar]
    E --> E2[ObjectExplorer]
    
    F --> F1[TabManager]
    
    F1 --> G1[QueryTab]
    F1 --> G2[ObjectTab]
    F1 --> G3[PackageTab]
    
    E2 --> E2A[TreeView]
    E2 --> E2B[SearchBar]
    
    G1 --> H1[QueryEditor]
    G1 --> H2[ResultsPanel]
    
    G2 --> I1[ObjectProperties]
    G2 --> I2[ObjectData]
    G2 --> I3[ObjectDDL]
    
    G3 --> J1[PackageOverview]
    G3 --> J2[PackageSpec]
    G3 --> J3[PackageBody]
```

## 2. Component Specifications

### Core Layout Components

#### MainLayout
```typescript
interface MainLayoutProps {
  children: React.ReactNode;
}

interface MainLayoutState {
  sidebarWidth: number;
  sidebarCollapsed: boolean;
  iconBarCollapsed: boolean;
}
```

**Responsibilities:**
- Overall layout management
- Sidebar resizing
- Layout state persistence
- Theme context provider

#### NavigationBar
```typescript
interface NavigationBarProps {
  onServerChange: (serverId: string) => void;
  onSchemaChange: (schema: string) => void;
}

interface NavigationBarState {
  currentServer: ServerConfig;
  currentSchema: string;
  userMenuOpen: boolean;
}
```

**Responsibilities:**
- Server/Schema selection
- User menu handling
- Global actions

### Sidebar Components

#### ObjectExplorer
```typescript
interface ObjectExplorerProps {
  schema: string;
  onObjectSelect: (object: DatabaseObject) => void;
}

interface ObjectExplorerState {
  expandedNodes: string[];
  selectedObject: string | null;
  searchTerm: string;
  loading: boolean;
}
```

**Responsibilities:**
- Database object navigation
- Search functionality
- Tree state management
- Object selection handling

### Tab Management

#### TabManager
```typescript
interface TabManagerProps {
  initialTabs?: Tab[];
}

interface TabState {
  tabs: Tab[];
  activeTabId: string;
  tabHistory: string[];
}

interface Tab {
  id: string;
  type: 'query' | 'object' | 'package';
  title: string;
  data: TabData;
  isDirty: boolean;
}
```

**Responsibilities:**
- Tab creation/deletion
- Tab state persistence
- Tab switching
- History management

### Feature Components

#### QueryTab
```typescript
interface QueryTabProps {
  tabId: string;
  initialQuery?: string;
}

interface QueryTabState {
  editorContent: string;
  executing: boolean;
  results: QueryResult | null;
  splitPanePosition: number;
}
```

**Responsibilities:**
- Query editing
- Execution handling
- Results display
- Split pane management

#### ObjectTab
```typescript
interface ObjectTabProps {
  object: DatabaseObject;
  tabId: string;
}

interface ObjectTabState {
  activeView: 'properties' | 'data' | 'ddl';
  dataState: {
    pagination: PaginationState;
    sorting: SortingState;
    filters: Filter[];
  };
}
```

**Responsibilities:**
- Object metadata display
- Data grid management
- DDL viewing
- State persistence

## 3. State Management

### Global State Slices
```typescript
interface RootState {
  app: {
    theme: ThemeConfig;
    layout: LayoutState;
    connections: ConnectionState;
  };
  
  tabs: {
    items: Tab[];
    active: string;
    history: string[];
  };
  
  explorer: {
    expandedNodes: string[];
    selectedObject: string | null;
    searchTerm: string;
  };
}
```

### Component-Level State
- Use local state for UI-specific states
- Use Redux for shared/persistent states
- Implement state persistence middleware

## 4. Event Handling

### Global Events
```typescript
type AppEvent =
  | 'CONNECTION_CHANGE'
  | 'SCHEMA_CHANGE'
  | 'OBJECT_SELECT'
  | 'QUERY_EXECUTE'
  | 'TAB_CLOSE'
  | 'STATE_PERSIST';
```

### Event Flow
```mermaid
sequenceDiagram
    participant U as User
    participant C as Component
    participant R as Redux
    participant A as API
    
    U->>C: Action
    C->>R: Dispatch
    R->>A: API Call
    A-->>R: Response
    R-->>C: State Update
```

## 5. Component Communication

### Props vs State
- Props for component configuration
- State for component behavior
- Redux for shared state
- Context for theme/settings

### State Persistence Strategy
```typescript
interface PersistenceConfig {
  key: string;
  debounce: number;
  storage: 'local' | 'session' | 'remote';
}

// Usage
const usePersistentState = <T>(
  key: string,
  initialState: T,
  config: PersistenceConfig
): [T, (value: T) => void];
```
