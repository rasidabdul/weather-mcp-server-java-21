# Weather MCP Server - Architecture Diagrams

## System Architecture

```mermaid
graph TB
    subgraph "AI Assistant"
        A[Claude/AI Client]
    end
    
    subgraph "MCP Protocol Layer"
        B[MCP Transport]
    end
    
    subgraph "Spring Boot Application"
        C[WeatherApplication]
        D[MethodToolCallbackProvider]
        E[WeatherService]
        F[RestClient]
    end
    
    subgraph "External Services"
        G[NWS API]
    end
    
    A -->|MCP Request| B
    B -->|Tool Call| C
    C -->|Register Tools| D
    D -->|Invoke| E
    E -->|HTTP GET| F
    F -->|API Call| G
    G -->|JSON Response| F
    F -->|Parse| E
    E -->|Format| D
    D -->|Tool Response| C
    C -->|MCP Response| B
    B -->|Result| A
```

## Component Architecture

```mermaid
graph LR
    subgraph "Application Layer"
        A[WeatherApplication]
    end
    
    subgraph "Service Layer"
        B[WeatherService]
    end
    
    subgraph "Data Models"
        C[Points Record]
        D[Forecast Record]
        E[Alert Record]
    end
    
    subgraph "HTTP Client"
        F[RestClient]
    end
    
    A -->|Configures| B
    B -->|Uses| C
    B -->|Uses| D
    B -->|Uses| E
    B -->|Uses| F
```

## MCP Tool Flow

```mermaid
sequenceDiagram
    participant AI as AI Assistant
    participant MCP as MCP Server
    participant App as WeatherApplication
    participant Svc as WeatherService
    participant API as NWS API
    
    AI->>MCP: Request weather forecast
    MCP->>App: Invoke tool
    App->>Svc: getWeatherForecastByLocation(lat, lon)
    Svc->>API: GET /points/{lat},{lon}
    API-->>Svc: Points with forecast URL
    Svc->>API: GET {forecast_url}
    API-->>Svc: Forecast data
    Svc->>Svc: Format periods
    Svc-->>App: Formatted string
    App-->>MCP: Tool result
    MCP-->>AI: Weather forecast
```

## Data Flow - Forecast Request

```mermaid
flowchart TD
    A[AI Request: Get forecast for Dallas] --> B{Parse Coordinates}
    B --> C[lat: 32.7767, lon: -96.797]
    C --> D[Call /points API]
    D --> E{Response OK?}
    E -->|Yes| F[Extract forecast URL]
    E -->|No| G[Throw RestClientException]
    F --> H[Call forecast URL]
    H --> I{Response OK?}
    I -->|Yes| J[Parse Forecast JSON]
    I -->|No| G
    J --> K[Map Periods to Text]
    K --> L[Join Formatted Strings]
    L --> M[Return to AI]
    G --> N[Error to AI]
```

## Data Flow - Alert Request

```mermaid
flowchart TD
    A[AI Request: Get alerts for NY] --> B{Validate State Code}
    B --> C[state: NY]
    C --> D[Call /alerts/active/area/NY]
    D --> E{Response OK?}
    E -->|Yes| F[Parse Alert JSON]
    E -->|No| G[Throw RestClientException]
    F --> H[Extract Features]
    H --> I[Map to Formatted Text]
    I --> J[Join Alert Strings]
    J --> K[Return to AI]
    G --> L[Error to AI]
```

## Class Diagram

```mermaid
classDiagram
    class WeatherApplication {
        +main(String[] args)
        +weatherTools(WeatherService) ToolCallbackProvider
    }
    
    class WeatherService {
        -RestClient restClient
        +getWeatherForecastByLocation(double, double) String
        +getAlerts(String) String
        +main(String[] args)
    }
    
    class Points {
        +Props properties
    }
    
    class Forecast {
        +Props properties
    }
    
    class Alert {
        +List~Feature~ features
    }
    
    class RestClient {
        +get() RequestHeadersUriSpec
    }
    
    WeatherApplication --> WeatherService : uses
    WeatherService --> RestClient : uses
    WeatherService --> Points : creates
    WeatherService --> Forecast : creates
    WeatherService --> Alert : creates
```

## Deployment Architecture

```mermaid
graph TB
    subgraph "Runtime Environment"
        A[Java 17 JVM]
        
        subgraph "Spring Boot Application"
            B[Embedded Server]
            C[MCP Server]
            D[WeatherService]
        end
    end
    
    subgraph "External Dependencies"
        E[NWS API<br/>api.weather.gov]
    end
    
    subgraph "File System"
        F[application.yml]
        G[Log Files]
    end
    
    A --> B
    B --> C
    C --> D
    D -->|HTTPS| E
    B -.->|Read| F
    B -.->|Write| G
```

## Error Handling Flow

```mermaid
flowchart TD
    A[Tool Method Called] --> B{Try API Call}
    B -->|Success| C[Parse Response]
    B -->|Network Error| D[RestClientException]
    B -->|Timeout| D
    C -->|Valid JSON| E[Format Data]
    C -->|Invalid JSON| F[Parse Error]
    E --> G[Return Result]
    D --> H[Propagate to MCP]
    F --> H
    H --> I[Error Response to AI]
    G --> J[Success Response to AI]
```

## Configuration Flow

```mermaid
flowchart LR
    A[application.yml] --> B[Spring Boot]
    B --> C[Application Context]
    C --> D[WeatherApplication Bean]
    C --> E[WeatherService Bean]
    D --> F[ToolCallbackProvider Bean]
    F --> G[MCP Server]
    E --> H[RestClient Instance]
```

## Key Architectural Patterns

### 1. Dependency Injection
- Spring manages bean lifecycle
- Constructor injection in WeatherService
- Bean configuration in WeatherApplication

### 2. Service Layer Pattern
- Business logic isolated in WeatherService
- Clear separation from application configuration
- Reusable service methods

### 3. Data Transfer Objects
- Java Records for immutable data models
- JSON mapping via Jackson annotations
- Type-safe API responses

### 4. Tool Provider Pattern
- Methods annotated with @Tool
- Automatic discovery via MethodToolCallbackProvider
- Metadata-driven tool registration

### 5. REST Client Pattern
- Centralized HTTP client configuration
- Fluent API for requests
- Automatic JSON deserialization

## Technology Stack

```mermaid
graph TB
    subgraph "Framework Layer"
        A[Spring Boot 3.5.5]
        B[Spring AI 1.0.0]
    end
    
    subgraph "Language & Runtime"
        C[Java 17]
        D[JVM]
    end
    
    subgraph "Build & Dependencies"
        E[Gradle 8.x]
        F[Maven Central]
    end
    
    subgraph "Libraries"
        G[Spring Web]
        H[Jackson]
        I[JUnit 5]
    end
    
    C --> D
    E --> F
    A --> G
    A --> H
    B --> A
    E --> A
    E --> B
```

## Scalability Considerations

### Current Limitations
- Synchronous blocking I/O
- No connection pooling configuration
- No caching layer
- Single-threaded request handling

### Potential Improvements
- Reactive programming with WebFlux
- Redis caching layer
- Connection pool tuning
- Async tool execution
- Load balancing for multiple instances

## Security Architecture

```mermaid
flowchart TD
    A[External Request] --> B{MCP Protocol}
    B --> C[Spring Security?]
    C -->|Not Implemented| D[Direct Access]
    D --> E[WeatherService]
    E --> F{Input Validation?}
    F -->|Not Implemented| G[Direct API Call]
    G --> H[NWS API]
    
    style C fill:#ff9999
    style F fill:#ff9999
```

**Note:** Red boxes indicate missing security layers that should be implemented.