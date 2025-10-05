# ?? INSTRUCCIONES PARA EL PROFESOR

## ?? Configuración Rápida del Proyecto

### 1. Prerrequisitos
- Visual Studio 2022 o VS Code
- .NET 8 SDK
- SQL Server Express (o SQL Server completo)

### 2. Configuración de Base de Datos

#### Opción A: SQL Server Express LocalDB (Recomendado para Pruebas)
1. La aplicación está configurada para usar LocalDB por defecto
2. No requiere instalación adicional si tiene Visual Studio

#### Opción B: SQL Server Express Completo
1. Instalar SQL Server Express
2. Actualizar `appsettings.json` con su cadena de conexión

### 3. Pasos de Instalación

```bash
# 1. Clonar el repositorio
git clone [URL_DEL_REPOSITORIO]
cd ConcesionarioWeb

# 2. Restaurar paquetes
dotnet restore

# 3. Crear base de datos y ejecutar migraciones
dotnet ef database update

# 4. Ejecutar la aplicación
dotnet run
```

### 4. URLs de Acceso
- **Aplicación**: https://localhost:5001
- **Swagger** (si está habilitado): https://localhost:5001/swagger

### 5. Funcionalidades a Evaluar

#### Gestión de Vehículos
- ?? **Lista**: `/Vehiculos`
- ? **Crear**: `/Vehiculos/Create`
- ??? **Ver**: `/Vehiculos/Details/{id}`
- ?? **Editar**: `/Vehiculos/Edit/{id}`
- ??? **Eliminar**: `/Vehiculos/Delete/{id}`

#### Gestión de Conductores
- ?? **Lista**: `/Conductores`
- ? **Crear**: `/Conductores/Create`
- ??? **Ver**: `/Conductores/Details/{id}`
- ?? **Editar**: `/Conductores/Edit/{id}`
- ??? **Eliminar**: `/Conductores/Delete/{id}`

#### Gestión de Tipos
- ??? **Tipos de Vehículos**: `/TipoVehiculos`
- ?? **Tipos de Conductores**: `/TipoConductores`

### 6. Datos de Prueba

El proyecto incluye un script SQL con datos de prueba en: `Scripts/DatosPrueba.sql`

**Para cargar datos manualmente:**
1. Abrir SQL Server Management Studio
2. Conectar a la base de datos `concesionario`
3. Ejecutar el script `DatosPrueba.sql`

### 7. Estructura del Proyecto

```
ConcesionarioWeb/
??? Controllers/           # Controladores MVC
??? Models/               # Modelos de datos
??? Views/                # Vistas Razor
??? Data/                 # Contexto de Entity Framework
??? Migrations/           # Migraciones de base de datos
??? wwwroot/             # Archivos estáticos (CSS, JS, imágenes)
??? Scripts/             # Scripts SQL
```

### 8. Características Técnicas Implementadas

? **ASP.NET Core 8 MVC**
? **Entity Framework Core 8**
? **SQL Server**
? **Bootstrap 5 (Responsive Design)**
? **CRUD Completo**
? **Relaciones entre Entidades**
? **Validaciones**
? **Navegación Moderna**
? **Manejo de Errores**

### 9. Posibles Problemas y Soluciones

#### Error de Conexión a BD
```bash
# Verificar que SQL Server esté ejecutándose
# Ejecutar migraciones nuevamente
dotnet ef database update
```

#### Puerto en Uso
```bash
# Cambiar puerto en launchSettings.json
# O usar:
dotnet run --urls https://localhost:OTRO_PUERTO
```

#### Problemas con LocalDB
```bash
# Verificar instalación de LocalDB
sqllocaldb info

# Crear instancia si no existe
sqllocaldb create MSSQLLocalDB
sqllocaldb start MSSQLLocalDB
```

### 10. Evaluación Sugerida

#### Frontend (30%)
- ? Diseño responsive
- ? Navegación intuitiva
- ? Interfaz moderna

#### Backend (40%)
- ? Estructura MVC
- ? Controladores implementados
- ? Manejo de datos

#### Base de Datos (30%)
- ? Diseño de esquema
- ? Relaciones correctas
- ? Migraciones funcionando

### 11. Contacto
- **Estudiante**: [NOMBRE_DEL_ESTUDIANTE]
- **Email**: [EMAIL_DEL_ESTUDIANTE]
- **Curso**: [NOMBRE_DEL_CURSO]
- **Fecha**: [FECHA_DE_ENTREGA]

---

**¡Gracias por revisar el proyecto! ???**