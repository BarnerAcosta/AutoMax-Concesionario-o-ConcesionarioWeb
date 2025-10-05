# ?? AutoMax - Sistema de Concesionario Web

Sistema web para gestión de concesionario de vehículos desarrollado en ASP.NET Core 8 con Entity Framework Core y SQL Server.

## ?? Características Principales

- **Gestión de Vehículos**: CRUD completo para vehículos con información detallada
- **Tipos de Vehículos**: Categorización (Sedán, SUV, Deportivo, etc.)
- **Gestión de Conductores**: Registro y administración de conductores
- **Tipos de Licencias**: Gestión de diferentes tipos de licencias de conducir
- **Interfaz Moderna**: Diseño responsivo con Bootstrap 5
- **Base de Datos**: SQL Server con Entity Framework Core

## ??? Tecnologías Utilizadas

- **Backend**: ASP.NET Core 8.0 (MVC)
- **Base de Datos**: SQL Server Express
- **ORM**: Entity Framework Core 8.0
- **Frontend**: Bootstrap 5, Font Awesome, Google Fonts
- **IDE**: Visual Studio 2022

## ?? Paquetes NuGet

```xml
<PackageReference Include="Microsoft.EntityFrameworkCore.SqlServer" Version="8.0.7" />
<PackageReference Include="Microsoft.EntityFrameworkCore.Tools" Version="8.0.7" />
```

## ?? Instalación y Configuración

### Prerrequisitos

- .NET 8 SDK
- SQL Server Express o SQL Server
- Visual Studio 2022 (recomendado) o VS Code

### Pasos de Instalación

1. **Clonar el repositorio**
   ```bash
   git clone https://github.com/TU_USUARIO/ConcesionarioWeb.git
   cd ConcesionarioWeb
   ```

2. **Configurar la cadena de conexión**
   
   Editar `appsettings.json` y actualizar la cadena de conexión:
   ```json
   {
     "ConnectionStrings": {
       "Concesionario": "Server=(localdb)\\mssqllocaldb;Database=concesionario;Trusted_Connection=true;MultipleActiveResultSets=true"
     }
   }
   ```

3. **Restaurar paquetes NuGet**
   ```bash
   dotnet restore
   ```

4. **Ejecutar migraciones**
   ```bash
   dotnet ef database update
   ```

5. **Ejecutar la aplicación**
   ```bash
   dotnet run
   ```

6. **Abrir en el navegador**
   ```
   https://localhost:5001
   ```

## ??? Estructura de Base de Datos

### Tablas Principales

- **`tipo_vehiculo`**: Tipos de vehículos (Sedán, SUV, etc.)
- **`vehiculo`**: Información de vehículos (marca, modelo, año, etc.)
- **`tipo_conductor`**: Tipos de licencias de conducir
- **`conductor`**: Información de conductores

### Diagrama de Relaciones

```
tipo_vehiculo (1) ??? (N) vehiculo
tipo_conductor (1) ??? (N) conductor
```

## ?? Scripts de Base de Datos

Para facilitar la configuración, puedes ejecutar estos scripts SQL:

### Datos de Prueba - Tipos de Vehículos
```sql
INSERT INTO tipo_vehiculo (nombre) VALUES 
('Sedán'),
('SUV'),
('Deportivo'),
('Camioneta'),
('Hatchback');
```

### Datos de Prueba - Tipos de Conductores
```sql
INSERT INTO tipo_conductor (nombre) VALUES 
('Particular'),
('Comercial'),
('Profesional'),
('Servicio Público'),
('Motocicleta');
```

### Datos de Prueba - Vehículos
```sql
INSERT INTO vehiculo (marca, modelo, matricula, año, id_tipo_vehiculo) VALUES 
('Toyota', 'Corolla', 'ABC-123', 2022, 1),
('Honda', 'CR-V', 'XYZ-789', 2023, 2),
('Nissan', 'Sentra', 'DEF-456', 2021, 1);
```

## ?? Características de la Interfaz

- **Diseño Responsivo**: Compatible con dispositivos móviles y desktop
- **Navbar Fijo**: Navegación siempre visible
- **Hero Section**: Página de inicio atractiva
- **Cards Modernas**: Organización visual de servicios
- **Colores Corporativos**: Esquema azul profesional
- **Iconos**: Font Awesome para mejor UX

## ?? Funcionalidades

### Gestión de Vehículos
- ? Crear nuevo vehículo
- ? Listar todos los vehículos
- ? Ver detalles de vehículo
- ? Editar información
- ? Eliminar vehículo
- ? Búsqueda y filtros

### Gestión de Conductores
- ? Registrar conductor
- ? Listar conductores
- ? Ver perfil completo
- ? Actualizar información
- ? Gestión de licencias

## ?? Configuración Avanzada

### Para Desarrollo Local
1. Usar SQL Server Express LocalDB
2. Configurar cadena de conexión en `appsettings.Development.json`

### Para Producción
1. Configurar SQL Server completo
2. Actualizar cadena de conexión en `appsettings.json`
3. Configurar variables de entorno para seguridad

## ?? Solución de Problemas

### Error de Conexión a Base de Datos
- Verificar que SQL Server esté ejecutándose
- Comprobar la cadena de conexión
- Ejecutar `dotnet ef database update`

### Error de Migraciones
```bash
dotnet ef migrations add InitialCreate
dotnet ef database update
```

### Puerto en Uso
- Cambiar puerto en `launchSettings.json`
- O usar `dotnet run --urls https://localhost:PUERTO`

## ?? Contribución

1. Fork el proyecto
2. Crear rama para feature (`git checkout -b feature/nueva-funcionalidad`)
3. Commit cambios (`git commit -am 'Agregar nueva funcionalidad'`)
4. Push a la rama (`git push origin feature/nueva-funcionalidad`)
5. Crear Pull Request

## ?? Soporte

Para soporte o preguntas:
- Crear un issue en GitHub
- Revisar la documentación
- Verificar la configuración de base de datos

## ?? Licencia

Este proyecto está bajo la Licencia MIT. Ver `LICENSE` para más detalles.

---

**Desarrollado con ?? para AutoMax Concesionario**

?? **Demo**: [URL del proyecto desplegado]
?? **Contacto**: [tu-email@ejemplo.com]