# Biblioteca

Aplicación web para gestionar el catálogo de una biblioteca: libros, autores y categorías, con inicio de sesión y reportes.

Fue el proyecto del ciclo en Programación Web II (UEES) y creció por etapas. Por eso usa distintas formas de acceder a los datos:

| Módulo | Acceso a datos |
| --- | --- |
| Libros | Entity Framework Core |
| Categorías | ADO.NET con consultas parametrizadas |
| Autores | Lista en memoria, los cambios se pierden al reiniciar |

## Capturas

**Catálogo de libros**

![Catálogo de libros](docs/capturas/libros.png)

**Reportes con filtros por autor y categoría**

![Reportes con filtros por autor y categoría](docs/capturas/reportes.png)

## Qué incluye

- Alta, edición, detalle y eliminación de libros, con imagen de portada.
- Inicio de sesión con usuario o correo mediante ASP.NET Core Identity.
- Reportes de libros en PDF y Excel, con filtros por autor y categoría.
- Pruebas del modelo, el servicio y el controlador de libros.

## Permisos

| Acción | Admin | Bibliotecario | Usuario |
| --- | --- | --- | --- |
| Consultar libros y reportes | Sí | Sí | Sí |
| Agregar, editar y eliminar libros | Sí | Sí | No |
| Administrar autores y categorías | Sí | Sí | No |

## Tecnologías

- .NET 10 y ASP.NET Core MVC
- Entity Framework Core, ADO.NET y SQL Server
- QuestPDF y ClosedXML
- xUnit y Moq

## Cómo ejecutarlo

Requiere el SDK de .NET 10 y SQL Server Express.

1. Clonar el repositorio y entrar al proyecto:

   ```bash
   git clone https://github.com/EdgardoJordan27/Biblioteca_DF.git
   cd Biblioteca_DF/bibliotecaMVC
   ```

2. Configurar la conexión fuera del código:

   ```bash
   dotnet user-secrets init
   dotnet user-secrets set "ConnectionStrings:BibliotecaConnection" "Server=localhost\SQLEXPRESS;Database=BibliotecaDB;Trusted_Connection=True;TrustServerCertificate=True;"
   ```

3. Crear la base de datos:

   ```bash
   dotnet tool install --global dotnet-ef
   dotnet ef database update
   ```

4. Crear en `BibliotecaDB` la tabla de categorías, que no forma parte de las migraciones:

   ```sql
   CREATE TABLE Categorias (
       ID INT IDENTITY(1,1) PRIMARY KEY,
       Nombre NVARCHAR(100) NOT NULL,
       Descripcion NVARCHAR(250) NULL
   );
   ```

5. Iniciar la aplicación con `dotnet run` y abrir `http://localhost:5174`.

Al iniciar se crea un usuario de demostración por rol. Están definidos en `Data/RolesInitializer.cs` y son solo para uso local.

## Pruebas

Desde la carpeta raíz del repositorio:

```bash
dotnet test bibliotecaMVC.Tests
```

## Pendiente

Los módulos de Préstamos y Usuarios aparecen en el menú, pero todavía no tienen funciones.
