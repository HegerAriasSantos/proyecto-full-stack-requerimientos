
# 📊 DIAGRAMA DE BASE DE DATOS (Ejemplo Completo)

## Sistema de Gestión Empresarial - Diagrama ER

```
┌─────────────────────────────────────────────────────────────────────┐
│                    SISTEMA DE AUTENTICACIÓN                          │
└─────────────────────────────────────────────────────────────────────┘

╔═══════════════╗           ╔═══════════════╗           ╔═══════════════╗
║    Users      ║           ║   UserRoles   ║           ║    Roles      ║
╠═══════════════╣           ╠═══════════════╣           ╠═══════════════╣
║ PK Id         ║───────┐   ║ PK UserId     ║─────────→ ║    PK Id      ║
║    Username   ║       └──→║ PK RoleId     ║←───────── ║    Name       ║
║    Email      ║           ╚═══════════════╝           ║    Descrip.   ║
║    Password   ║                                       ║    IsActive   ║
║    FirstName  ║                                       ╚═══════════════╝
║    LastName   ║                                              │
║    IsActive   ║                                              │
║    CreatedAt  ║                                              ↓
║    UpdatedAt  ║           ╔═══════════════════════╗   ╔══════════════╗
╚═══════════════╝           ║   RolePermissions     ║   ║ Permissions  ║
       │                    ╠═══════════════════════╣   ╠══════════════╣
       │                    ║ PK RoleId             ║───║ PK Id        ║
       ↓                    ║ PK PermissionId       ║   ║    Name      ║
╔═══════════════╗           ╚═══════════════════════╝   ║    Resource  ║
║ RefreshTokens ║                                       ║    Action    ║
╠═══════════════╣                                       ╚══════════════╝
║ PK Id         ║
║ FK UserId     ║
║    Token      ║
║    ExpiresAt  ║
║    CreatedAt  ║
║    RevokedAt  ║
║    IsRevoked  ║
╚═══════════════╝

┌─────────────────────────────────────────────────────────────────────┐
│                    MÓDULO DE NEGOCIO (Ejemplo)                       │
└─────────────────────────────────────────────────────────────────────┘

╔═══════════════╗           ╔═══════════════╗           ╔═══════════════╗
║   Products    ║           ║   OrderItems  ║           ║    Orders     ║
╠═══════════════╣           ╠═══════════════╣           ╠═══════════════╣
║ PK Id         ║←────────→ ║ PK Id         ║───────→   ║ PK Id         ║
║    Name       ║           ║ FK ProductId  ║           ║ FK CustomerId ║
║    SKU        ║           ║ FK OrderId    ║           ║    OrderNo    ║
║    Price      ║           ║    Quantity   ║           ║    Total      ║
║    Stock      ║           ║    UnitPrice  ║           ║    Status     ║
║ FK CategoryId ║           ║    Subtotal   ║           ║    OrderDate  ║
║    IsActive   ║           ╚═══════════════╝           ║    ShippedAt  ║
║    CreatedAt  ║                                       ╚═══════════════╝
╚═══════════════╝                                              │
       │                                                       ↓
       ↓                                           ╔═══════════════════╗
╔═══════════════╗                                 ║    Customers      ║
║  Categories   ║                                 ╠═══════════════════╣
╠═══════════════╣                                 ║ PK Id             ║
║ PK Id         ║                                 ║ FK UserId         ║
║    Name       ║                                 ║    CompanyName    ║
║    Descrip.   ║                                 ║    ContactName    ║
║ FK ParentId   ║ (self-reference)                ║    Phone          ║
╚═══════════════╝                                 ║    Address        ║
                                                  ║    City           ║
                                                  ║    Country        ║
┌─────────────────────────────────────────────┐   ╚═══════════════════╝
│            AUDITORÍA                        │
└─────────────────────────────────────────────┘

╔═══════════════════════════════════╗
║         AuditLogs                 ║
╠═══════════════════════════════════╣
║ PK Id                             ║
║ FK UserId                         ║
║    EntityName                     ║
║    EntityId                       ║
║    Action (Insert/Update/Delete)  ║
║    OldValues (JSON)               ║
║    NewValues (JSON)               ║
║    Timestamp                      ║
║    IpAddress                      ║
║    UserAgent                      ║
╚═══════════════════════════════════╝
```

### Scripts SQL de Ejemplo

```sql
-- Tabla Base Audit (para herencia)
CREATE TABLE BaseAuditEntity (
    Id UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
    CreatedAt DATETIME2 NOT NULL DEFAULT GETUTCDATE(),
    CreatedBy UNIQUEIDENTIFIER NULL,
    UpdatedAt DATETIME2 NULL,
    UpdatedBy UNIQUEIDENTIFIER NULL,
    IsDeleted BIT NOT NULL DEFAULT 0,
    DeletedAt DATETIME2 NULL,
    DeletedBy UNIQUEIDENTIFIER NULL
);

-- Usuarios
CREATE TABLE Users (
    Id UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
    Username NVARCHAR(50) NOT NULL UNIQUE,
    Email NVARCHAR(100) NOT NULL UNIQUE,
    PasswordHash NVARCHAR(255) NOT NULL,
    FirstName NVARCHAR(50) NOT NULL,
    LastName NVARCHAR(50) NOT NULL,
    IsActive BIT NOT NULL DEFAULT 1,
    EmailConfirmed BIT NOT NULL DEFAULT 0,
    PhoneNumber NVARCHAR(20) NULL,
    TwoFactorEnabled BIT NOT NULL DEFAULT 0,
    LockoutEnd DATETIME2 NULL,
    AccessFailedCount INT NOT NULL DEFAULT 0,
    CreatedAt DATETIME2 NOT NULL DEFAULT GETUTCDATE(),
    UpdatedAt DATETIME2 NULL,
    CONSTRAINT CK_Users_Email CHECK (Email LIKE '%@%.%')
);

-- Roles
CREATE TABLE Roles (
    Id UNIQUEIDENTIFIER PRIMARY KEY DEFAULT NEWID(),
    Name NVARCHAR(50) NOT NULL UNIQUE,
    Description NVARCHAR(200) NULL,
    IsActive BIT NOT NULL DEFAULT 1,
    CreatedAt DATETIME2 NOT NULL DEFAULT GETUTCDATE()
);

-- Relación UserRoles
CREATE TABLE UserRoles (
    UserId UNIQUEIDENTIFIER NOT NULL,
    RoleId UNIQUEIDENTIFIER NOT NULL,
    AssignedAt DATETIME2 NOT NULL DEFAULT GETUTCDATE(),
    PRIMARY KEY (UserId, RoleId),
    FOREIGN KEY (UserId) REFERENCES Users(Id) ON DELETE CASCADE,
    FOREIGN KEY (RoleId) REFERENCES Roles(Id) ON DELETE CASCADE
);

-- Índices de rendimiento
CREATE INDEX IX_Users_Email ON Users(Email);
CREATE INDEX IX_Users_Username ON Users(Username);
CREATE INDEX IX_UserRoles_UserId ON UserRoles(UserId);
CREATE INDEX IX_UserRoles_RoleId ON UserRoles(RoleId);
```
