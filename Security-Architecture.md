# Security Architecture

## 1. Authentication System

### 1.1 Authentication Flow
```mermaid
sequenceDiagram
    participant U as User
    participant FE as Frontend
    participant API as API Server
    participant DB as Database

    U->>FE: Login Request
    FE->>API: POST /api/auth/login
    API->>DB: Validate Credentials
    DB-->>API: User Data
    API->>API: Generate JWT
    API-->>FE: JWT Token + User Info
    FE->>FE: Store Token in Memory
```

### 1.2 Data Models
```go
// User Model
type User struct {
    gorm.Model
    Username     string `gorm:"uniqueIndex"`
    Password     string // Hashed password
    LastLoginAt  time.Time
}

// Login Request
type LoginRequest struct {
    Username string `json:"username" binding:"required"`
    Password string `json:"password" binding:"required"`
}

// Login Response
type LoginResponse struct {
    Token     string `json:"token"`
    Username  string `json:"username"`
}
```

## 2. JWT Implementation

### 2.1 Token Structure
```json
{
    "header": {
        "alg": "HS256",
        "typ": "JWT"
    },
    "payload": {
        "sub": "user_id",
        "username": "username",
        "exp": "expiration_timestamp",
        "iat": "issued_at_timestamp"
    }
}
```

### 2.2 Token Management
```go
// JWT Configuration
type JWTConfig struct {
    SecretKey     string
    TokenDuration time.Duration // e.g., 24 hours
}

// JWT Claims
type Claims struct {
    UserID   uint   `json:"sub"`
    Username string `json:"username"`
    jwt.StandardClaims
}
```

## 3. API Security

### 3.1 Authentication Middleware
```go
func AuthMiddleware() gin.HandlerFunc {
    return func(c *gin.Context) {
        token := extractToken(c)
        if !validateToken(token) {
            c.AbortWithStatus(401)
            return
        }
        
        // Add user info to context
        c.Set("user", getUserFromToken(token))
        c.Next()
    }
}
```

### 3.2 Protected Routes
```go
func SetupRoutes(r *gin.Engine) {
    // Public routes
    auth := r.Group("/api/auth")
    {
        auth.POST("/login", handleLogin)
    }

    // Protected routes
    api := r.Group("/api")
    api.Use(AuthMiddleware())
    {
        api.GET("/user", getCurrentUser)
        api.POST("/query", executeQuery)
        // ... other protected routes
    }
}
```

## 4. Frontend Security Handling

### 4.1 Token Storage
```typescript
// Auth Service
class AuthService {
    // Store token in memory only
    private static token: string | null = null;

    static setToken(token: string) {
        this.token = token;
    }

    static getToken(): string | null {
        return this.token;
    }

    static clearToken() {
        this.token = null;
    }

    static isAuthenticated(): boolean {
        return !!this.token;
    }
}
```

### 4.2 API Client Configuration
```typescript
// Axios Configuration
const apiClient = axios.create({
    baseURL: '/api',
    headers: {
        'Content-Type': 'application/json'
    }
});

// Request interceptor
apiClient.interceptors.request.use(config => {
    const token = AuthService.getToken();
    if (token) {
        config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
});

// Response interceptor
apiClient.interceptors.response.use(
    response => response,
    error => {
        if (error.response?.status === 401) {
            AuthService.clearToken();
            // Redirect to login
        }
        return Promise.reject(error);
    }
);
```
