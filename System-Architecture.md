# System Architecture

## 1. High-Level Overview

### 1.1 System Components
```mermaid
graph TB
    subgraph "Frontend Layer"
        UI[React Application]
        SM[State Management]
        WS[WebSocket Client]
    end

    subgraph "Backend Layer"
        API[Go API Server]
        WSS[WebSocket Server]
        CM[Connection Manager]
        StateM[State Manager]
    end

    subgraph "Database Layer"
        AppDB[(Application DB)]
        OracleDB[(Oracle Databases)]
    end

    UI --> |HTTP/REST| API
    UI --> |Real-time| WS
    WS --> WSS
    API --> CM
    API --> StateM
    CM --> OracleDB
    StateM --> AppDB
```

### 1.2 Key Architectural Principles
- **Stateless Architecture**: All application state is persisted and recoverable
- **Real-time Capabilities**: WebSocket integration for live updates
- **Modular Design**: Independent, replaceable components
- **Database Agnostic**: GORM-based persistence layer
- **Multi-Connection Support**: Multiple simultaneous Oracle connections
- **Secure by Design**: End-to-end security implementation

## 2. Component Interaction

### 2.1 Frontend Components
```mermaid
graph LR
    subgraph "React Application"
        LC[Layout Controller]
        RC[Router Controller]
        SC[State Controller]
        
        subgraph "Feature Modules"
            QE[Query Editor]
            OV[Object Viewer]
            PM[Package Manager]
            CM[Connection Manager]
        end
    end

    LC --> SC
    RC --> SC
    SC --> QE
    SC --> OV
    SC --> PM
    SC --> CM
```

### 2.2 Backend Services
```mermaid
graph TB
    subgraph "API Services"
        Auth[Authentication Service]
        Query[Query Service]
        Object[Object Service]
        Package[Package Service]
        State[State Service]
    end

    subgraph "Core Services"
        ConnPool[Connection Pool]
        StateManager[State Manager]
        Cache[Cache Manager]
    end

    Auth --> DB[(Application DB)]
    Query --> ConnPool
    Object --> ConnPool
    Package --> ConnPool
    State --> StateManager
    ConnPool --> Cache
```

### 2.3 Service Responsibilities

#### Authentication Service
- User authentication
- Session management
- Access control
- Direct database interaction for user data

#### State Service
- UI state persistence
- Layout state management
- User preferences
- Application settings

#### Query Service
- SQL execution
- Result set handling
- Query history
- Query validation

#### Object Service
- Database object metadata
- Object permissions
- Object content retrieval
- Object modification

#### Package Service
- Package compilation
- Source code management
- Dependency tracking
- Version control

#### Connection Pool
- Oracle connection management
- Connection pooling
- Connection state monitoring
- Query distribution

#### State Manager
- Application state persistence
- State recovery
- State synchronization
- State validation

## 3. Data Flow

### 3.1 Query Execution Flow
```mermaid
sequenceDiagram
    participant U as User
    participant FE as Frontend
    participant API as API Server
    participant CM as Connection Manager
    participant DB as Oracle DB
    participant Cache as Cache Layer

    U->>FE: Execute Query
    FE->>API: POST /api/query
    API->>CM: Execute
    CM->>DB: Run Query
    DB-->>CM: Results
    CM->>Cache: Cache Results
    CM-->>API: Return
    API-->>FE: Response
    FE->>U: Display Results
```

### 3.2 State Persistence Flow
```mermaid
sequenceDiagram
    participant C as Component
    participant SM as State Manager
    participant API as API Server
    participant DB as App Database

    C->>SM: State Change
    SM->>SM: Debounce
    SM->>API: Persist State
    API->>DB: Save
    DB-->>API: Confirm
    API-->>SM: Success
```

## 4. Technology Stack

### 4.1 Frontend Stack
- **Framework**: React 18+
- **State Management**: Redux Toolkit
- **Real-time**: WebSocket
- **UI Components**: Custom + Tabler
- **Code Editor**: CodeMirror 6
- **Build Tool**: Vite
- **Language**: TypeScript

### 4.2 Backend Stack
- **Language**: Go
- **Web Framework**: Gin
- **ORM**: GORM
- **Database Drivers**:
  - Oracle: godror
  - Application DB: Based on GORM
- **WebSocket**: gorilla/websocket
- **Authentication**: JWT

### 4.3 Database Layer
- **Application Database**: Any GORM-supported database
- **Target Databases**: Oracle (multiple versions support)
- **Caching**: Redis (optional)

## 5. Security Architecture

### 5.1 Authentication Flow
```mermaid
sequenceDiagram
    participant U as User
    participant FE as Frontend
    participant API as API Server
    participant DB as App Database

    U->>FE: Login Request
    FE->>API: Authenticate
    API->>DB: Validate
    DB-->>API: User Data
    API-->>FE: JWT Token
    FE->>FE: Store Token
```

### 5.2 Security Measures
- JWT-based authentication
- Role-based access control
- Encrypted connection strings
- SQL injection prevention
- XSS protection
- CORS configuration
- Rate limiting
- Audit logging

## 6. Scalability Considerations

### 6.1 Frontend Scalability
- Code splitting
- Lazy loading
- Virtual scrolling
- Efficient state management
- Browser storage optimization

### 6.2 Backend Scalability
- Connection pooling
- Query result caching
- Efficient state persistence
- Resource limiting
- Load balancing ready

## 7. Monitoring and Logging

### 7.1 Application Metrics
- Query performance
- State size monitoring
- Connection pool status
- API response times
- WebSocket connection status

### 7.2 Logging Strategy
- Structured logging
- Error tracking
- Audit trails
- Performance metrics
- Security events
