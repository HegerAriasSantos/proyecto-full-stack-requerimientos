# 🎨 FRONTEND - Angular + SASS

### 1. Tecnologías Core
- **Angular 18+** (última versión estable)
- **TypeScript 5+**
- **SASS/SCSS** para estilos
- **Node.js 20+ LTS**
- **npm/pnpm/yarn** como gestor de paquetes

### 2. Arquitectura Frontend

#### 2.1 Estructura de Carpetas (Feature-Based Architecture)

```
src/
├── app/
│   ├── core/                                    # Módulo core (servicios singleton, guards, interceptors)
│   │   ├── guards/
│   │   │   ├── auth.guard.ts                    # Protege rutas que requieren autenticación
│   │   │   ├── role.guard.ts                    # Validación de roles (admin, user, etc.)
│   │   │   ├── permission.guard.ts              # Permisos granulares
│   │   │   └── unsaved-changes.guard.ts         # Previene navegación con cambios sin guardar
│   │   ├── interceptors/
│   │   │   ├── auth.interceptor.ts              # Agrega JWT token a requests
│   │   │   ├── error.interceptor.ts             # Manejo global de errores HTTP
│   │   │   ├── loading.interceptor.ts           # Control de loading spinners
│   │   │   ├── cache.interceptor.ts             # Caching de respuestas HTTP
│   │   │   └── retry.interceptor.ts             # Retry automático en fallos
│   │   ├── services/
│   │   │   ├── auth.service.ts                  # Autenticación (login, logout, refresh token)
│   │   │   ├── token.service.ts                 # Gestión de tokens (get, set, remove)
│   │   │   ├── notification.service.ts          # Toasts, snackbars, alertas
│   │   │   ├── logging.service.ts               # Logging centralizado
│   │   │   ├── storage.service.ts               # LocalStorage/SessionStorage wrapper
│   │   │   ├── error-handler.service.ts         # Error handling global
│   │   │   └── theme.service.ts                 # Gestión de temas (dark/light)
│   │   ├── models/
│   │   │   ├── user.model.ts                    # Interfaz User
│   │   │   ├── auth.model.ts                    # LoginRequest, LoginResponse, etc.
│   │   │   ├── api-response.model.ts            # Estructura de respuestas API
│   │   │   ├── pagination.model.ts              # PagedResult, PaginationParams
│   │   │   └── error.model.ts                   # ErrorResponse, ValidationError
│   │   ├── constants/
│   │   │   ├── api-endpoints.ts                 # URLs de endpoints
│   │   │   ├── app-constants.ts                 # Constantes generales
│   │   │   ├── storage-keys.ts                  # Keys de localStorage
│   │   └──  ── error-messages.ts                # Mensajes de error estandarizados
│   │
│   ├── shared/                                  # Componentes, directivas y pipes reutilizables
│   │   ├── components/
│   │   │   ├── button/
│   │   │   │   ├── button.component.ts          # Botón reutilizable
│   │   │   │   ├── button.component.html
│   │   │   │   ├── button.component.scss
│   │   │   │   └── button.component.spec.ts
│   │   │   ├── modal/
│   │   │   │   ├── modal.component.ts           # Modal genérico
│   │   │   │   ├── modal.component.html
│   │   │   │   └── modal.component.scss
│   │   │   ├── table/
│   │   │   │   ├── table.component.ts           # Tabla con paginación/filtros
│   │   │   │   ├── table.component.html
│   │   │   │   └── table.component.scss
│   │   │   ├── card/
│   │   │   │   ├── card.component.ts            # Card component
│   │   │   │   ├── card.component.html
│   │   │   │   └── card.component.scss
│   │   │   ├── loading-spinner/
│   │   │   │   ├── loading-spinner.component.ts
│   │   │   │   ├── loading-spinner.component.html
│   │   │   │   └── loading-spinner.component.scss
│   │   │   ├── pagination/
│   │   │   │   ├── pagination.component.ts
│   │   │   │   ├── pagination.component.html
│   │   │   │   └── pagination.component.scss
│   │   │   ├── breadcrumb/
│   │   │   │   ├── breadcrumb.component.ts
│   │   │   │   └── breadcrumb.component.html
│   │   │   └── confirm-dialog/
│   │   │       ├── confirm-dialog.component.ts
│   │   │       └── confirm-dialog.component.html
│   │   ├── directives/
│   │   │   ├── click-outside.directive.ts       # Detecta clicks fuera del elemento
│   │   │   ├── auto-focus.directive.ts          # Auto-focus en inputs
│   │   │   ├── debounce-click.directive.ts      # Debounce para clicks
│   │   │   ├── has-permission.directive.ts      # *hasPermission="'CREATE_USER'"
│   │   │   ├── tooltip.directive.ts             # Tooltip personalizado
│   │   │   └── lazy-load.directive.ts           # Lazy loading de imágenes
│   │   ├── pipes/
│   │   │   ├── safe-html.pipe.ts                # Sanitización de HTML
│   │   │   ├── truncate.pipe.ts                 # Truncar textos largos
│   │   │   ├── time-ago.pipe.ts                 # "hace 2 horas"
│   │   │   ├── highlight.pipe.ts                # Resaltar texto en búsquedas
│   │   │   ├── file-size.pipe.ts                # Formatear tamaños (KB, MB, GB)
│   │   │   └── filter.pipe.ts                   # Filtrado de arrays
│   │   ├── validators/
│   │   │   ├── custom-validators.ts             # Validadores personalizados
│   │   │   ├── password-strength.validator.ts   # Validar fortaleza de password
│   │   │   ├── match-fields.validator.ts        # password === confirmPassword
│   │   │   ├── url.validator.ts                 # Validar URLs
│   │   │   └── phone.validator.ts               # Validar números telefónicos
│   │   └── shared.module.ts                     # (Opcional) Módulo shared
│   │
│   ├── features/                                # Módulos por funcionalidad
│   │   ├── auth/
│   │   │   ├── components/
│   │   │   │   ├── login/
│   │   │   │   │   ├── login.component.ts       # Formulario de login
│   │   │   │   │   ├── login.component.html
│   │   │   │   │   ├── login.component.scss
│   │   │   │   │   └── login.component.spec.ts
│   │   │   │   ├── register/
│   │   │   │   │   ├── register.component.ts    # Formulario de registro
│   │   │   │   │   ├── register.component.html
│   │   │   │   │   └── register.component.scss
│   │   │   │   ├── forgot-password/
│   │   │   │   │   ├── forgot-password.component.ts
│   │   │   │   │   └── forgot-password.component.html
│   │   │   │   └── reset-password/
│   │   │   │       ├── reset-password.component.ts
│   │   │   │       └── reset-password.component.html
│   │   │   ├── services/
│   │   │   │   └── auth-api.service.ts          # Llamadas API de autenticación
│   │   │   ├── models/
│   │   │   │   └── auth-models.ts               # Modelos específicos de auth
│   │   │   ├── auth-routing.module.ts
│   │   │   └── auth.module.ts
│   │   │
│   │   ├── dashboard/
│   │   │   ├── components/
│   │   │   │   ├── dashboard/
│   │   │   │   │   ├── dashboard.component.ts   # Página principal dashboard
│   │   │   │   │   ├── dashboard.component.html
│   │   │   │   │   └── dashboard.component.scss
│   │   │   │   ├── stats-card/
│   │   │   │   │   ├── stats-card.component.ts  # Tarjetas de estadísticas
│   │   │   │   │   ├── stats-card.component.html
│   │   │   │   │   └── stats-card.component.scss
│   │   │   │   ├── chart-widget/
│   │   │   │   │   ├── chart-widget.component.ts # Gráficas
│   │   │   │   │   ├── chart-widget.component.html
│   │   │   │   │   └── chart-widget.component.scss
│   │   │   │   └── recent-activity/
│   │   │   │       ├── recent-activity.component.ts
│   │   │   │       └── recent-activity.component.html
│   │   │   ├── services/
│   │   │   │   └── dashboard.service.ts         # API calls del dashboard
│   │   │   ├── models/
│   │   │   │   └── dashboard.model.ts           # Interfaces del dashboard
│   │   │   ├── dashboard-routing.module.ts
│   │   │   └── dashboard.module.ts
│   │   │
│   │   ├── users/
│   │   │   ├── components/
│   │   │   │   ├── user-list/
│   │   │   │   │   ├── user-list.component.ts   # Lista de usuarios
│   │   │   │   │   ├── user-list.component.html
│   │   │   │   │   └── user-list.component.scss
│   │   │   │   ├── user-detail/
│   │   │   │   │   ├── user-detail.component.ts # Detalle de usuario
│   │   │   │   │   ├── user-detail.component.html
│   │   │   │   │   └── user-detail.component.scss
│   │   │   │   ├── user-form/
│   │   │   │   │   ├── user-form.component.ts   # Crear/Editar usuario
│   │   │   │   │   ├── user-form.component.html
│   │   │   │   │   └── user-form.component.scss
│   │   │   │   └── user-profile/
│   │   │   │       ├── user-profile.component.ts
│   │   │   │       ├── user-profile.component.html
│   │   │   │       └── user-profile.component.scss
│   │   │   ├── services/
│   │   │   │   └── user.service.ts              # CRUD de usuarios
│   │   │   ├── models/
│   │   │   │   └── user.model.ts                # Modelos de usuario
│   │   │   ├── users-routing.module.ts
│   │   │   └── users.module.ts
│   │   │
│   │   ├── products/                            # Ejemplo: Módulo de productos
│   │   │   ├── components/
│   │   │   │   ├── product-list/
│   │   │   │   │   ├── product-list.component.ts
│   │   │   │   │   ├── product-list.component.html
│   │   │   │   │   └── product-list.component.scss
│   │   │   │   ├── product-detail/
│   │   │   │   │   ├── product-detail.component.ts
│   │   │   │   │   ├── product-detail.component.html
│   │   │   │   │   └── product-detail.component.scss
│   │   │   │   └── product-form/
│   │   │   │       ├── product-form.component.ts
│   │   │   │       ├── product-form.component.html
│   │   │   │       └── product-form.component.scss
│   │   │   ├── services/
│   │   │   │   └── product.service.ts
│   │   │   ├── models/
│   │   │   │   └── product.model.ts
│   │   │   ├── products-routing.module.ts
│   │   │   └── products.module.ts
│   │   │
│   │   └── settings/                            # Ejemplo: Configuración
│   │       ├── components/
│   │       │   ├── settings/
│   │       │   │   ├── settings.component.ts
│   │       │   │   ├── settings.component.html
│   │       │   │   └── settings.component.scss
│   │       │   ├── profile-settings/
│   │       │   │   ├── profile-settings.component.ts
│   │       │   │   └── profile-settings.component.html
│   │       │   └── security-settings/
│   │       │       ├── security-settings.component.ts
│   │       │       └── security-settings.component.html
│   │       ├── services/
│   │       │   └── settings.service.ts
│   │       ├── settings-routing.module.ts
│   │       └── settings.module.ts
│   │
│   ├── layout/                                  # Componentes de layout
│   │   ├── header/
│   │   │   ├── header.component.ts              # Barra superior
│   │   │   ├── header.component.html
│   │   │   └── header.component.scss
│   │   ├── footer/
│   │   │   ├── footer.component.ts              # Pie de página
│   │   │   ├── footer.component.html
│   │   │   └── footer.component.scss
│   │   ├── sidebar/
│   │   │   ├── sidebar.component.ts             # Menú lateral
│   │   │   ├── sidebar.component.html
│   │   │   ├── sidebar.component.scss
│   │   │   └── sidebar-menu.config.ts           # Configuración del menú
│   │   ├── main-layout/
│   │   │   ├── main-layout.component.ts         # Layout principal (header+sidebar+content)
│   │   │   ├── main-layout.component.html
│   │   │   └── main-layout.component.scss
│   │   ├── auth-layout/
│   │   │   ├── auth-layout.component.ts         # Layout para login/register
│   │   │   ├── auth-layout.component.html
│   │   │   └── auth-layout.component.scss
│   │   └── layout.module.ts
│   │
│   ├── app.component.ts                         # Componente raíz
│   ├── app.component.html
│   ├── app.component.scss
│   ├── app.component.spec.ts
│   ├── app.config.ts                            # Configuración de la app (providers)
│   └── app.routes.ts                            # Rutas principales
│
├── assets/                                      # Recursos estáticos
│   ├── images/
│   │   ├── logo.svg
│   │   ├── avatar-placeholder.png
│   │   ├── backgrounds/
│   │   └── illustrations/
│   ├── icons/
│   │   ├── menu-icons/
│   │   └── action-icons/
│   ├── fonts/
│   │   ├── inter/
│   │   └── roboto/
│   └── i18n/                                    # Archivos de traducción
│       ├── en.json                              # Inglés
│       └── es.json                              # Español
│
├── environments/                                # Configuración por ambiente
│   ├── environment.ts                           # Development
│   ├── environment.staging.ts                   # Staging
│   └── environment.prod.ts                      # Production
│
└── styles/                                      # Estilos SASS globales
    ├── abstracts/
    │   ├── _variables.scss                      # Variables SASS (colores, tamaños)
    │   ├── _mixins.scss                         # Mixins reutilizables
    │   ├── _functions.scss                      # Funciones SASS
    │   └── _breakpoints.scss                    # Breakpoints responsive
    ├── base/
    │   ├── _reset.scss                          # CSS reset
    │   ├── _typography.scss                     # Tipografía base
    │   ├── _base.scss                           # Estilos base (html, body)
    │   └── _animations.scss                     # Animaciones globales
    ├── layout/
    │   ├── _header.scss                         # Estilos del header
    │   ├── _sidebar.scss                        # Estilos del sidebar
    │   ├── _footer.scss                         # Estilos del footer
    │   └── _grid.scss                           # Sistema de grid
    ├── themes/
    │   ├── _light-theme.scss                    # Tema claro
    │   ├── _dark-theme.scss                     # Tema oscuro
    │   └── _theme-variables.scss                # Variables de tema
    ├── vendors/
    │   └── _material-overrides.scss             # Sobrescribir estilos de Angular Material
    └── styles.scss                              # Archivo principal que importa todo
```

#### 2.1.1 Archivos de Configuración en la Raíz del Proyecto

```
proyecto-angular/
├── .vscode/
│   ├── settings.json                            # Configuración de VS Code
│   ├── extensions.json                          # Extensiones recomendadas
│   └── launch.json                              # Configuración de debug
├── .husky/
│   ├── pre-commit                               # Hook pre-commit
│   └── commit-msg                               # Validación de mensajes
├── src/                                         # (Estructura mostrada arriba)
├── .editorconfig                                # Configuración de editor
├── .eslintrc.json                               # Configuración de ESLint
├── .prettierrc                                  # Configuración de Prettier
├── .stylelintrc.json                            # Configuración de Stylelint
├── angular.json                                 # Configuración de Angular CLI
├── package.json                                 # Dependencias y scripts
├── tsconfig.json                                # Configuración de TypeScript
├── tsconfig.app.json                            # TypeScript para la app
├── tsconfig.spec.json                           # TypeScript para tests
├── karma.conf.js                                # Configuración de Karma
├── cypress.config.ts                            # Configuración de Cypress
├── docker-compose.yml                           # Docker compose
├── Dockerfile                                   # Dockerfile para producción
├── .dockerignore                                # Archivos ignorados por Docker
├── .gitignore                                   # Archivos ignorados por Git
├── README.md                                    # Documentación del proyecto
└── CONTRIBUTING.md                              # Guía de contribución
```

#### 2.2 Componentes y Patrones
- **Standalone Components** para mejor tree-shaking
- **Smart/Dumb Components Pattern** (Container/Presentational)
- **Signals** para manejo de estado reactivo
- **OnPush Change Detection Strategy** para optimización
- **Deferrable Views** para lazy loading de componentes
- **NgOptimizedImage** para optimización de imágenes

### 3. Gestión de Estado
- **Angular Signals** (reactive state management nativo)

### 4. Enrutamiento y Navegación
- **Lazy Loading** de módulos
- **Route Guards** (CanActivate, CanDeactivate, CanLoad)
- **Resolvers** para pre-carga de datos
- **Preloading Strategies** personalizadas
- **Breadcrumbs** dinámicos

### 5. Formularios
- **Reactive Forms** (FormBuilder, FormGroup, FormControl)
- **Dynamic Forms** para formularios generados dinámicamente

### 6. HTTP y Comunicación API
- **HttpClient** con **Interceptors**
- **Retry Logic** y **Error Handling** centralizado
- **Caching strategies** para optimización
- **Loading states** y **Progress indicators**

### 7. Autenticación y Autorización
- **JWT Token** basado en autenticación
- **Role-Based Access Control (RBAC)**
- **Permission-Based Guards**
- **Refresh Token** mechanism

### 8. UI/UX y Librerías de Componentes
- **Angular Material** (Material Design)

### 9. Estilos SASS - Metodología
- **BEM Methodology** (Block Element Modifier)
- **7-1 Pattern** para arquitectura SASS
- **Variables CSS** + **SASS Variables**
- **Mixins** para responsive design
- **Functions** para cálculos de diseño
- **Dark/Light Theme** support

### 10. Internacionalización (i18n)
- **@angular/localize** o **ngx-translate**
- Soporte multi-idioma (ES, EN, etc.)
- Formateo de fechas, números y monedas por locale

### 11. Testing (Opcional)
- **Jasmine + Karma** (Unit Testing)
- **Jest** (alternativa moderna)
- **Cypress** o **Playwright** (E2E Testing)
- **Testing Library** para mejores prácticas
- Cobertura recomendada: **80%**

### 12. Performance y Optimización
- **Lazy Loading** de rutas y componentes
- **TrackBy** en ngFor
- **Pure Pipes** para operaciones costosas
- **OnPush Change Detection**
- **Web Vitals Optimization** (LCP, FID, CLS)
- **Service Workers** para PWA (Opcional)
- **Code Splitting** y **Bundle Optimization**

### 13. Seguridad Frontend (opcional pero recomendado)
- **Sanitización XSS** (DomSanitizer)
- **CSRF Protection**
- **Content Security Policy (CSP)**
- **Secure Cookie Handling**
- **Input Validation** en todos los formularios

### 14. Herramientas de Desarrollo
- **ESLint** + **Prettier** para linting y formateo
- **Husky** + **lint-staged** para pre-commit hooks
- **Conventional Commits** para mensajes de commit
- **Commitizen** para commits estructurados
- **Stylelint** para validación de SASS/CSS

### 15. Build y Deployment (Opcional al principio, util para CI/CD y despliegue en producción)
- **Environment Configuration** (dev, staging, prod)
- **CI/CD Pipeline** (GitHub Actions, GitLab CI, Azure DevOps)
- **Docker** containerization
- **Nginx** como servidor web
- **Compodoc** para documentación automática

### 16. Monitoring y Analytics (Opcional al principio, util para monitorear el rendimiento de la aplicación y el uso de recursos)
- **Sentry** o **LogRocket** para error tracking
- **Google Analytics** o **Matomo**
- **Performance Monitoring** (Lighthouse CI)
