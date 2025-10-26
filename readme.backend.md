
# ⚙️ BACKEND - .NET 8 + SQL Server

## 1. Tecnologías Core
- **.NET 8 SDK** (última versión LTS)
- **C# 12**
- **ASP.NET Core Web API**
- **Entity Framework Core 8**
- **SQL Server 2022** (o Azure SQL Database)

## 2. Arquitectura Backend - Clean Architecture / N-Layer

### 2.1 Estructura de Capas
```
Solution/
├── src/
│   ├── API/                                                    # Presentation Layer
│   │   ├── Controllers/
│   │   │   ├── AuthController.cs                              # Login, Register, RefreshToken
│   │   │   ├── UsersController.cs                             # CRUD de usuarios
│   │   │   ├── RolesController.cs                             # Gestión de roles
│   │   │   ├── PermissionsController.cs                       # Gestión de permisos
│   │   │   ├── ProductsController.cs                          # CRUD de productos
│   │   │   ├── OrdersController.cs                            # Gestión de órdenes
│   │   │   ├── CustomersController.cs                         # Gestión de clientes
│   │   │   └── ReportsController.cs                           # Reportes y estadísticas
│   │   ├── Middlewares/
│   │   │   ├── ExceptionMiddleware.cs                         # Manejo global de excepciones
│   │   │   ├── RequestLoggingMiddleware.cs                    # Logging de requests
│   │   │   ├── JwtMiddleware.cs                               # Validación de JWT
│   │   │   ├── RateLimitingMiddleware.cs                      # Rate limiting
│   │   │   └── CorrelationIdMiddleware.cs                     # Tracking de requests con ID
│   │   ├── Filters/
│   │   │   ├── ValidationFilter.cs                            # Validación automática de modelos
│   │   │   ├── AuthorizationFilter.cs                         # Filtros de autorización
│   │   │   ├── CacheFilter.cs                                 # Cache de respuestas
│   │   │   └── ApiKeyAuthFilter.cs                            # Autenticación por API Key
│   │   ├── Extensions/
│   │   │   ├── ServiceExtensions.cs                           # Registro de servicios
│   │   │   ├── SwaggerExtensions.cs                           # Configuración de Swagger
│   │   │   ├── CorsExtensions.cs                              # Configuración de CORS
│   │   │   └── AuthenticationExtensions.cs                    # Configuración de JWT
│   │   ├── Properties/
│   │   │   └── launchSettings.json                            # Configuración de launch
│   │   ├── appsettings.json                                   # Configuración general
│   │   ├── appsettings.Development.json                       # Config para desarrollo
│   │   ├── appsettings.Staging.json                           # Config para staging
│   │   ├── appsettings.Production.json                        # Config para producción
│   │   ├── Program.cs                                         # Entry point de la aplicación
│   │   └── API.csproj                                         # Archivo de proyecto
│   │
│   ├── Application/                                           # Application Layer
│   │   ├── DTOs/
│   │   │   ├── Auth/
│   │   │   │   ├── LoginRequestDto.cs                         # DTO para login
│   │   │   │   ├── LoginResponseDto.cs                        # Respuesta de login
│   │   │   │   ├── RegisterRequestDto.cs                      # DTO para registro
│   │   │   │   ├── RefreshTokenRequestDto.cs                  # DTO para refresh token
│   │   │   │   └── ChangePasswordDto.cs                       # Cambio de contraseña
│   │   │   ├── User/
│   │   │   │   ├── UserDto.cs                                 # DTO de usuario
│   │   │   │   ├── CreateUserDto.cs                           # Crear usuario
│   │   │   │   ├── UpdateUserDto.cs                           # Actualizar usuario
│   │   │   │   └── UserProfileDto.cs                          # Perfil de usuario
│   │   │   ├── Product/
│   │   │   │   ├── ProductDto.cs                              # DTO de producto
│   │   │   │   ├── CreateProductDto.cs                        # Crear producto
│   │   │   │   └── UpdateProductDto.cs                        # Actualizar producto
│   │   │   ├── Order/
│   │   │   │   ├── OrderDto.cs                                # DTO de orden
│   │   │   │   ├── CreateOrderDto.cs                          # Crear orden
│   │   │   │   └── OrderItemDto.cs                            # Items de la orden
│   │   │   └── Common/
│   │   │       ├── PagedResultDto.cs                          # Resultado paginado
│   │   │       ├── ApiResponseDto.cs                          # Respuesta estándar API
│   │   │       └── ErrorResponseDto.cs                        # Respuesta de error
│   │   ├── Interfaces/
│   │   │   ├── IAuthService.cs                                # Interface de autenticación
│   │   │   ├── ITokenService.cs                               # Interface para tokens
│   │   │   ├── IUserService.cs                                # Interface de usuarios
│   │   │   ├── IRoleService.cs                                # Interface de roles
│   │   │   ├── IProductService.cs                             # Interface de productos
│   │   │   ├── IOrderService.cs                               # Interface de órdenes
│   │   │   ├── ICustomerService.cs                            # Interface de clientes
│   │   │   ├── IEmailService.cs                               # Interface para emails
│   │   │   ├── INotificationService.cs                        # Interface de notificaciones
│   │   │   └── ICacheService.cs                               # Interface de caché
│   │   ├── Services/
│   │   │   ├── AuthService.cs                                 # Lógica de autenticación
│   │   │   ├── TokenService.cs                                # Generación y validación de tokens
│   │   │   ├── UserService.cs                                 # Lógica de negocio de usuarios
│   │   │   ├── RoleService.cs                                 # Lógica de roles
│   │   │   ├── ProductService.cs                              # Lógica de productos
│   │   │   ├── OrderService.cs                                # Lógica de órdenes
│   │   │   ├── CustomerService.cs                             # Lógica de clientes
│   │   │   ├── EmailService.cs                                # Envío de emails
│   │   │   ├── NotificationService.cs                         # Sistema de notificaciones
│   │   │   └── CacheService.cs                                # Gestión de caché
│   │   ├── Mappings/
│   │   │   ├── UserMappingProfile.cs                          # Mapeo de User
│   │   │   ├── ProductMappingProfile.cs                       # Mapeo de Product
│   │   │   ├── OrderMappingProfile.cs                         # Mapeo de Order
│   │   │   └── AuthMappingProfile.cs                          # Mapeo de Auth
│   │   ├── Validators/
│   │   │   ├── Auth/
│   │   │   │   ├── LoginRequestValidator.cs                   # Validación de login
│   │   │   │   └── RegisterRequestValidator.cs                # Validación de registro
│   │   │   ├── User/
│   │   │   │   ├── CreateUserValidator.cs                     # Validación crear usuario
│   │   │   │   └── UpdateUserValidator.cs                     # Validación actualizar usuario
│   │   │   ├── Product/
│   │   │   │   ├── CreateProductValidator.cs                  # Validación crear producto
│   │   │   │   └── UpdateProductValidator.cs                  # Validación actualizar producto
│   │   │   └── Order/
│   │   │       └── CreateOrderValidator.cs                    # Validación crear orden
│   │   ├── Exceptions/
│   │   │   ├── NotFoundException.cs                           # Entidad no encontrada
│   │   │   ├── ValidationException.cs                         # Error de validación
│   │   │   ├── UnauthorizedException.cs                       # No autorizado
│   │   │   ├── ForbiddenException.cs                          # Acceso prohibido
│   │   │   ├── BadRequestException.cs                         # Request inválido
│   │   │   └── ConflictException.cs                           # Conflicto (ej: email duplicado)
│   │   ├── Behaviors/
│   │   │   ├── ValidationBehavior.cs                          # Comportamiento de validación (MediatR)
│   │   │   ├── LoggingBehavior.cs                             # Logging de comandos/queries
│   │   │   └── PerformanceBehavior.cs                         # Monitoreo de performance
│   │   ├── Common/
│   │   │   ├── PaginationParams.cs                            # Parámetros de paginación
│   │   │   ├── SortingParams.cs                               # Parámetros de ordenamiento
│   │   │   └── BaseResponse.cs                                # Respuesta base
│   │   └── Application.csproj
│   │
│   ├── Domain/                                                # Domain Layer
│   │   ├── Entities/
│   │   │   ├── User.cs                                        # Entidad Usuario
│   │   │   ├── Role.cs                                        # Entidad Rol
│   │   │   ├── Permission.cs                                  # Entidad Permiso
│   │   │   ├── UserRole.cs                                    # Relación User-Role
│   │   │   ├── RolePermission.cs                              # Relación Role-Permission
│   │   │   ├── RefreshToken.cs                                # Token de refresco
│   │   │   ├── Product.cs                                     # Entidad Producto
│   │   │   ├── Category.cs                                    # Entidad Categoría
│   │   │   ├── Order.cs                                       # Entidad Orden
│   │   │   ├── OrderItem.cs                                   # Item de orden
│   │   │   ├── Customer.cs                                    # Entidad Cliente
│   │   │   ├── AuditLog.cs                                    # Log de auditoría
│   │   │   └── BaseEntity.cs                                  # Entidad base (Id, CreatedAt, etc.)
│   │   ├── Enums/
│   │   │   ├── OrderStatus.cs                                 # Estados de orden (Pending, Shipped, etc.)
│   │   │   ├── PaymentStatus.cs                               # Estados de pago
│   │   │   ├── UserStatus.cs                                  # Estados de usuario (Active, Inactive, etc.)
│   │   │   ├── RoleType.cs                                    # Tipos de roles (Admin, User, etc.)
│   │   │   └── PermissionType.cs                              # Tipos de permisos
│   │   ├── ValueObjects/
│   │   │   ├── Address.cs                                     # Objeto de valor para dirección
│   │   │   ├── Email.cs                                       # Objeto de valor para email
│   │   │   ├── PhoneNumber.cs                                 # Objeto de valor para teléfono
│   │   │   ├── Money.cs                                       # Objeto de valor para dinero
│   │   │   └── FullName.cs                                    # Objeto de valor para nombre completo
│   │   ├── Interfaces/
│   │   │   ├── IRepository.cs                                 # Interface genérica de repositorio
│   │   │   ├── IUserRepository.cs                             # Interface de repositorio User
│   │   │   ├── IRoleRepository.cs                             # Interface de repositorio Role
│   │   │   ├── IProductRepository.cs                          # Interface de repositorio Product
│   │   │   ├── IOrderRepository.cs                            # Interface de repositorio Order
│   │   │   ├── ICustomerRepository.cs                         # Interface de repositorio Customer
│   │   │   └── IUnitOfWork.cs                                 # Interface de Unit of Work
│   │   ├── Specifications/
│   │   │   ├── BaseSpecification.cs                           # Especificación base
│   │   │   ├── UserSpecifications.cs                          # Specs para User (ej: ActiveUsers)
│   │   │   ├── ProductSpecifications.cs                       # Specs para Product (ej: InStock)
│   │   │   └── OrderSpecifications.cs                         # Specs para Order (ej: PendingOrders)
│   │   ├── Events/
│   │   │   ├── UserCreatedEvent.cs                            # Evento de usuario creado
│   │   │   ├── OrderPlacedEvent.cs                            # Evento de orden creada
│   │   │   └── ProductStockChangedEvent.cs                    # Evento de cambio de stock
│   │   └── Domain.csproj
│   │
│   ├── Infrastructure/                                        # Infrastructure Layer
│   │   ├── Data/
│   │   │   ├── ApplicationDbContext.cs                        # DbContext principal
│   │   │   ├── Configurations/
│   │   │   │   ├── UserConfiguration.cs                       # Configuración EF de User
│   │   │   │   ├── RoleConfiguration.cs                       # Configuración EF de Role
│   │   │   │   ├── ProductConfiguration.cs                    # Configuración EF de Product
│   │   │   │   ├── OrderConfiguration.cs                      # Configuración EF de Order
│   │   │   │   ├── CustomerConfiguration.cs                   # Configuración EF de Customer
│   │   │   │   └── AuditLogConfiguration.cs                   # Configuración EF de AuditLog
│   │   │   ├── Seeds/
│   │   │   │   ├── RoleSeed.cs                                # Seed de roles iniciales
│   │   │   │   ├── PermissionSeed.cs                          # Seed de permisos
│   │   │   │   ├── UserSeed.cs                                # Seed de usuario admin
│   │   │   │   └── CategorySeed.cs                            # Seed de categorías
│   │   │   └── DbInitializer.cs                               # Inicializador de BD
│   │   ├── Repositories/
│   │   │   ├── Repository.cs                                  # Implementación genérica
│   │   │   ├── UserRepository.cs                              # Implementación User repository
│   │   │   ├── RoleRepository.cs                              # Implementación Role repository
│   │   │   ├── ProductRepository.cs                           # Implementación Product repository
│   │   │   ├── OrderRepository.cs                             # Implementación Order repository
│   │   │   └── CustomerRepository.cs                          # Implementación Customer repository
│   │   ├── UnitOfWork/
│   │   │   └── UnitOfWork.cs                                  # Implementación de Unit of Work
│   │   ├── Identity/
│   │   │   ├── IdentityService.cs                             # Servicio de identidad
│   │   │   ├── PasswordHasher.cs                              # Hash de contraseñas
│   │   │   └── JwtTokenGenerator.cs                           # Generador de JWT
│   │   ├── Caching/
│   │   │   ├── RedisCacheService.cs                           # Implementación con Redis
│   │   │   └── MemoryCacheService.cs                          # Implementación en memoria
│   │   ├── Logging/
│   │   │   └── SerilogConfiguration.cs                        # Configuración de Serilog
│   │   ├── ExternalServices/
│   │   │   ├── EmailService.cs                                # Servicio de email (SendGrid, SMTP)
│   │   │   ├── SmsService.cs                                  # Servicio de SMS (Twilio)
│   │   │   ├── StorageService.cs                              # Almacenamiento (Azure Blob, S3)
│   │   │   └── PaymentService.cs                              # Integración con pasarelas de pago
│   │   ├── BackgroundJobs/
│   │   │   ├── EmailJob.cs                                    # Job de envío de emails
│   │   │   ├── ReportGenerationJob.cs                         # Generación de reportes
│   │   │   └── DataCleanupJob.cs                              # Limpieza de datos antiguos
│   │   ├── Migrations/
│   │   │   └── [timestamp]_InitialCreate.cs                   # Migraciones EF Core
│   │   └── Infrastructure.csproj
│   │
│   └── Shared/                                                # Cross-cutting concerns
│       ├── Constants/
│       │   ├── ApiRoutes.cs                                   # Constantes de rutas API
│       │   ├── ErrorCodes.cs                                  # Códigos de error
│       │   ├── CacheKeys.cs                                   # Keys de caché
│       │   ├── AppConstants.cs                                # Constantes generales
│       │   └── ClaimTypes.cs                                  # Claims personalizados
│       ├── Helpers/
│       │   ├── PasswordHelper.cs                              # Helpers para passwords
│       │   ├── DateTimeHelper.cs                              # Helpers para fechas
│       │   ├── StringHelper.cs                                # Helpers para strings
│       │   └── FileHelper.cs                                  # Helpers para archivos
│       ├── Extensions/
│       │   ├── StringExtensions.cs                            # Extensiones para strings
│       │   ├── DateTimeExtensions.cs                          # Extensiones para DateTime
│       │   ├── EnumExtensions.cs                              # Extensiones para Enums
│       │   ├── QueryableExtensions.cs                         # Extensiones para IQueryable
│       │   └── HttpContextExtensions.cs                       # Extensiones para HttpContext
│       ├── Attributes/
│       │   ├── RequirePermissionAttribute.cs                  # Atributo para permisos
│       │   ├── AuditableAttribute.cs                          # Atributo para auditoría
│       │   └── CacheAttribute.cs                              # Atributo para caché
│       └── Shared.csproj
│
└── tests/
    ├── UnitTests/
    │   ├── Application.UnitTests/
    │   │   ├── Services/
    │   │   │   ├── AuthServiceTests.cs                        # Tests de AuthService
    │   │   │   ├── UserServiceTests.cs                        # Tests de UserService
    │   │   │   └── ProductServiceTests.cs                     # Tests de ProductService
    │   │   ├── Validators/
    │   │   │   ├── LoginRequestValidatorTests.cs              # Tests de validadores
    │   │   │   └── CreateUserValidatorTests.cs
    │   │   └── Application.UnitTests.csproj
    │   ├── Domain.UnitTests/
    │   │   ├── Entities/
    │   │   │   ├── UserTests.cs                               # Tests de entidad User
    │   │   │   └── OrderTests.cs                              # Tests de entidad Order
    │   │   ├── Specifications/
    │   │   │   └── UserSpecificationsTests.cs                 # Tests de specifications
    │   │   └── Domain.UnitTests.csproj
    │   └── Infrastructure.UnitTests/
    │       ├── Repositories/
    │       │   └── UserRepositoryTests.cs                     # Tests de repositorios
    │       └── Infrastructure.UnitTests.csproj
    │
    ├── IntegrationTests/
    │   ├── API.IntegrationTests/
    │   │   ├── Controllers/
    │   │   │   ├── AuthControllerTests.cs                     # Tests de controller Auth
    │   │   │   ├── UsersControllerTests.cs                    # Tests de controller Users
    │   │   │   └── ProductsControllerTests.cs                 # Tests de controller Products
    │   │   ├── Fixtures/
    │   │   │   └── WebApplicationFactory.cs                   # Factory para tests
    │   │   ├── Helpers/
    │   │   │   └── TestDataBuilder.cs                         # Builder de datos de prueba
    │   │   └── API.IntegrationTests.csproj
    │   └── Database.IntegrationTests/
    │       ├── RepositoryTests.cs                             # Tests de acceso a datos
    │       └── Database.IntegrationTests.csproj
    │
    └── FunctionalTests/
        ├── E2E.FunctionalTests/
        │   ├── Scenarios/
        │   │   ├── UserRegistrationScenarioTests.cs           # Test de registro E2E
        │   │   ├── OrderPlacementScenarioTests.cs             # Test de orden E2E
        │   │   └── AuthenticationFlowTests.cs                 # Test de flujo de auth E2E
        │   └── E2E.FunctionalTests.csproj
        └── Performance.Tests/
            ├── LoadTests.cs                                   # Tests de carga
            └── Performance.Tests.csproj
```

### 2.1.1 Archivos de Configuración en la Raíz de la Solution

```
Solution/
├── .github/
│   └── workflows/
│       ├── ci.yml                                             # GitHub Actions CI
│       └── cd.yml                                             # GitHub Actions CD
├── .vscode/
│   ├── launch.json                                            # Configuración de debug
│   ├── tasks.json                                             # Tareas de VS Code
│   └── settings.json                                          # Settings del workspace
├── docker/
│   ├── api/
│   │   └── Dockerfile                                         # Dockerfile para API
│   ├── nginx/
│   │   └── nginx.conf                                         # Configuración Nginx
│   └── sql/
│       └── init.sql                                           # Script inicial de BD
├── docs/
│   ├── architecture/
│   │   ├── architecture-diagram.png                           # Diagrama de arquitectura
│   │   └── database-diagram.png                               # Diagrama ER
│   ├── api/
│   │   └── api-documentation.md                               # Documentación API
│   └── adr/
│       └── 001-clean-architecture.md                          # Architecture Decision Record
├── scripts/
│   ├── build.sh                                               # Script de build
│   ├── deploy.sh                                              # Script de deploy
│   ├── test.sh                                                # Script de tests
│   └── migrate.sh                                             # Script de migraciones
├── src/                                                       # (Estructura detallada arriba)
├── tests/                                                     # (Estructura detallada arriba)
├── .dockerignore                                              # Archivos ignorados por Docker
├── .editorconfig                                              # Configuración de editor
├── .gitignore                                                 # Archivos ignorados por Git
├── docker-compose.yml                                         # Docker Compose
├── docker-compose.override.yml                                # Override para desarrollo
├── global.json                                                # Versión de .NET SDK
├── Directory.Build.props                                      # Props compartidas
├── Directory.Packages.props                                   # Gestión centralizada de paquetes
├── nuget.config                                               # Configuración de NuGet
├── README.md                                                  # Documentación del proyecto
├── CONTRIBUTING.md                                            # Guía de contribución
├── LICENSE                                                    # Licencia del proyecto
└── Solution.sln                                               # Archivo de solution
```

### 3. Patrones de Diseño Implementados

#### 3.1 Patrones Arquitectónicos
- **Repository Pattern** - Abstracción del acceso a datos
- **Unit of Work Pattern** - Gestión de transacciones
- **Dependency Injection** - Inversión de control
- **CQRS** (Command Query Responsibility Segregation) - Opcional para complejidad
- **MediatR** - Patrón mediator para desacoplar requests/handlers

#### 3.2 Patrones Creacionales
- **Factory Pattern** - Creación de objetos complejos
- **Builder Pattern** - Construcción de objetos paso a paso
- **Singleton Pattern** - Servicios únicos (automático con DI)

#### 3.3 Patrones Estructurales
- **Adapter Pattern** - Integración con servicios externos
- **Decorator Pattern** - Extensión de funcionalidades
- **Specification Pattern** - Consultas reutilizables

#### 3.4 Patrones Comportamentales
- **Strategy Pattern** - Algoritmos intercambiables
- **Observer Pattern** - Eventos y notificaciones
- **Chain of Responsibility** - Pipeline de middlewares

### 4. Entity Framework Core & Database

#### 4.1 Configuración EF Core
- **Code-First Approach** con Fluent API
- **DbContext** con configuraciones separadas (IEntityTypeConfiguration)
- **Migrations** para control de versiones de BD
- **Seeding** de datos iniciales
- **Query Filters** para soft delete
- **Indexes** y **Constraints** definidos

#### 4.2 Optimizaciones EF Core
- **AsNoTracking()** para consultas de solo lectura
- **Include/ThenInclude** para eager loading
- **Projection** con Select para reducir payload
- **Compiled Queries** para consultas frecuentes
- **Batch Operations** con EFCore.BulkExtensions

### 5. Base de Datos SQL Server

#### 5.1 Diseño de Base de Datos
```
Tablas principales (ejemplo sistema de gestión):
├── Users                       # Usuarios del sistema
├── Roles                       # Roles de usuario
├── UserRoles                   # Relación muchos a muchos
├── Permissions                 # Permisos granulares
├── RolePermissions             # Permisos por rol
├── AuditLogs                   # Auditoría de cambios
├── RefreshTokens               # Tokens de refresco
└── [Entidades de negocio]      # Según dominio específico
```

#### 5.2 Características de BD
- **Primary Keys** (GUID o INT con IDENTITY)
- **Foreign Keys** con CASCADE/RESTRICT según negocio
- **Indexes** en columnas de búsqueda frecuente
- **Unique Constraints** donde aplique
- **Check Constraints** para validaciones de datos
- **Triggers** para auditoría automática (opcional)
- **Stored Procedures** para lógica compleja (opcional)
- **Views** para consultas complejas recurrentes

#### 5.3 Diagrama ER - Entidades Comunes
```sql
-- Tabla de Auditoría (Base para herencia)
CREATE TABLE BaseEntity (
    Id UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
    CreatedAt DATETIME2 NOT NULL DEFAULT GETUTCDATE(),
    CreatedBy UNIQUEIDENTIFIER NULL,
    UpdatedAt DATETIME2 NULL,
    UpdatedBy UNIQUEIDENTIFIER NULL,
    IsDeleted BIT NOT NULL DEFAULT 0,
    DeletedAt DATETIME2 NULL
)

-- Sistema de Usuarios y Roles
Users ─────< UserRoles >───── Roles
  │                             │
  │                             │
  ↓                             ↓
RefreshTokens          RolePermissions
                              │
                              ↓
                        Permissions
```

### 6. API Design & RESTful Principles
- **RESTful API** con convenciones estándar
- **Versionado de API** (URL o Header based)
- **Paginación** (PagedResult<T>)
- **Filtros, Ordenamiento y Búsqueda**
- **HATEOAS** (opcional para madurez nivel 3)
- **Content Negotiation** (JSON, XML)

### 7. Autenticación y Autorización

#### 7.1 JWT Authentication
- **JWT Bearer Token** authentication
- **Refresh Token** mechanism
- **Token expiration** y renovación
- **Claims-based authorization**

#### 7.2 Identity & Security
- **ASP.NET Core Identity** o implementación custom
- **Password Hashing** (BCrypt o PBKDF2)
- **Role-Based Authorization** [Authorize(Roles = "Admin")]
- **Policy-Based Authorization** para lógica compleja
- **Two-Factor Authentication (2FA)** - opcional

### 8. Validación y Manejo de Errores

#### 8.1 Validación
- **FluentValidation** para validación de DTOs
- **Data Annotations** como alternativa
- **Validation Pipeline** con MediatR

#### 8.2 Error Handling
- **Global Exception Middleware**
- **Custom Exception Types** (NotFoundException, ValidationException, etc.)
- **Problem Details** (RFC 7807)
- **Structured Logging** de errores

### 9. Logging y Monitoring

#### 9.1 Logging
- **Serilog** o **NLog**
- **Structured Logging** (JSON format)
- **Log Levels** apropiados (Debug, Info, Warning, Error, Critical)
- **Correlation IDs** para tracking de requests

#### 9.2 Sinks de Logging
- **File Sink** (logs locales)
- **SQL Server Sink** (logs en BD)
- **Elasticsearch** + **Kibana** (ELK Stack)
- **Azure Application Insights** (cloud monitoring)

### 10. Seguridad Backend

#### 10.1 Medidas de Seguridad
- **HTTPS** enforcement
- **CORS** configurado correctamente
- **Rate Limiting** para prevenir abuse
- **SQL Injection** protection (EF Core automático)
- **XSS Protection** headers
- **Data Encryption** (datos sensibles en BD)
- **Environment Variables** para secrets
- **Azure Key Vault** o **AWS Secrets Manager** (opcional)

#### 10.2 Best Practices
- **Input Validation** en todos los endpoints
- **Output Encoding**
- **Least Privilege Principle**
- **Security Headers** (HSTS, CSP, X-Frame-Options)

### 11. Caching
- **In-Memory Caching** (IMemoryCache)
- **Distributed Caching** (Redis)
- **Response Caching**
- **Cache Invalidation** strategies

### 12. Background Jobs & Messaging (Opcional)
- **Hangfire** para jobs programados
- **Quartz.NET** como alternativa
- **RabbitMQ** o **Azure Service Bus** para messaging
- **SignalR** para comunicación real-time

### 13. Testing Backend (Opcional)

#### 13.1 Tipos de Tests
- **Unit Tests** con xUnit/NUnit/MSTest
- **Integration Tests** con WebApplicationFactory
- **Mocking** con Moq o NSubstitute
- **Test Fixtures** para datos de prueba
- Cobertura mínima: **80%**

#### 13.2 Test Patterns
- **AAA Pattern** (Arrange, Act, Assert)
- **Test Data Builders** para objetos complejos
- **In-Memory Database** para testing (SQLite)

### 14. Documentation
- **Swagger/OpenAPI** (Swashbuckle)
- **XML Documentation Comments**
- **API Examples** con Swashbuckle.AspNetCore.Filters
- **Postman Collections** exportadas
- **Architecture Decision Records (ADR)**

### 15. Performance & Optimization

#### 15.1 API Performance
- **Async/Await** en todos los métodos I/O
- **Response Compression** (Gzip/Brotli) (opcional)
- **Connection Pooling** (automático en EF Core)
- **Lazy Loading** deshabilitado (explícito es mejor) (opcional)
- **Pagination** obligatoria en listados

### 15.2 Database Performance (Opcional)
- **Query Optimization** con Execution Plans
- **Proper Indexing Strategy**
- **Database Connection Pooling**
- **Read Replicas** para escalabilidad (opcional)

### 16. Build, Deploy & DevOps (Opcional)

#### 16.1 CI/CD Pipeline
- **GitHub Actions** / **Azure DevOps** / **GitLab CI**
- **Automated Testing** en pipeline
- **Code Quality** gates (SonarQube)
- **Security Scanning** (SAST/DAST)

#### 16.2 Containerization
- **Docker** images
- **Docker Compose** para desarrollo local
- **Kubernetes** para orchestration (producción)
- **Health Checks** endpoints

#### 16.3 Environments
- **Development** (local)
- **Staging** (pre-producción)
- **Production** (producción)
- **Configuration Management** por environment

### 17. Extras Profesionales
- **Health Checks** (Microsoft.Extensions.Diagnostics.HealthChecks)
- **API Gateway** (Ocelot) para microservicios
- **gRPC** para comunicación interna eficiente
- **GraphQL** como alternativa a REST (opcional)
- **Elasticsearch** para búsquedas avanzadas
- **Redis** para caching distribuido
- **MinIO** o **Azure Blob Storage** para archivos