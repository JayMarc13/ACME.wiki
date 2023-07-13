# [Entity.Framework.Core](https://learn.microsoft.com/es-es/ef/core/)

## ¿Que es?
Entity Framework (EF) Core es una versión ligera, extensible, [de código abierto](https://github.com/dotnet/efcore) y multiplataforma de la popular tecnología de acceso a datos Entity Framework.

## ¿Para que sirve?
 * Permite a los desarrolladores de .NET trabajar con una base de datos usando objetos .NET.
 * Permite prescindir de la mayor parte del código de acceso a datos que normalmente es necesario escribir.
## Como se usa 
Con EF Core, el acceso a datos se realiza mediante un modelo. Un modelo se compone de clases de entidad y un objeto de contexto que representa una sesión con la base de datos. Este objeto de contexto permite consultar y guardar datos.
EF admite los siguientes métodos de desarrollo de modelos:

* Generar un modelo a partir de una base de datos existente.
* Codificar un modelo manualmente para que coincida con la base de datos.
* Una vez creado un modelo, usar [Migraciones de EF](https://learn.microsoft.com/es-es/ef/core/managing-schemas/migrations/) para crear una base de datos a partir del modelo. Migraciones permite que la base de datos evolucione a medida que el modelo va cambiando.





##Instalación  
### Pre-Requisitos
* EF requiere el SDK de.NET más reciente. En tiempo de ejecución,  
* Se recomienda la versión más reciente de Visual Studio.

Use el siguiente comando de la CLI de.NET Core desde la línea de comandos del sistema operativo para instalar o actualizar el proveedor de SQL Server de EF Core: 
dotnet add package Microsoft.EntityFrameworkCore.SqlServer 

O tambien puedes ejecutar desde la consola de comandos del Visual Estudio  el siguiente comando 
> **Install-Package Microsoft.EntityFrameworkCore.SqlServer**

## Integracion con Angular 

https://www.youtube.com/watch?v=CdE6rVfPJ9I 

## Microsoft.EntityFrameworkCore.Tools
## Microsoft.EntityFrameworkCore.SQLServer
## Microsoft.Data.SqlClient

# [Identity.ASP.NET](https://learn.microsoft.com/es-es/aspnet/core/security/authentication/identity?view=aspnetcore-7.0&tabs=visual-studio) 

## Instalacion 

## Integracion con Angular

## Configuración
https://learn.microsoft.com/es-es/aspnet/core/security/authentication/identity-configuration?view=aspnetcore-7.0&source=recommendations 

# PA LUEGO 
https://www.youtube.com/results?search_query=Reigistration+app+with+angular+and+Entity+framework+core+and+identity+ 


# Base de Datos 
La base de datos de nuestro proyecto esta creada usando el Framework de Entity, que nos permite configurar Bases de Datos mediante objetos y classes, en este caso se llaman "Modelos" 
Pero vamos paso por paso, primero vamos a crear la aplicación necesaria 
## 1.Crear la Aplicación 
* Abra Visual Studio 
* Archivo-> Nuevo -> Proyecto  
* Seleccione Windows en el menú de la izquierda y Aplicación de consola
* Escriba CodeFirstNewDatabaseSample como nombre 
* Seleccione Aceptar
## 2.Creando los Modelos 
Ahora vamos a crear los modelos que nos permiten definir como serán los tipos de datos que vamos a almacenar. Es **IMPORTANTE** recordar que lo mejor es separar las clases en diferentes archivos para cada modelo individual como hemos hecho en nuestro proyecto. Para este ejemplo supongamos que queremos crear un modelo de datos que guarde los diferentes atributos de un blog, su nombre y su id para identificarlo de forma única 
La clase la definiríamos en un archivo llamado Blog.cs por ejemplo y quedaría tal que así : 

public class Blog

{

>     public int BlogId { get; set; }
>     public string Name { get; set; }

>     public virtual List<Post> Posts { get; set; }

}

Tambien crearemos un modelo para los Post que se publican dentro de los Blogs en un archivo llamado Blogs.cs

public class Post
{
>     public int PostId { get; set; }
>     public string Title { get; set; }
>     public string Content { get; set; }

>     public int BlogId { get; set; }
>     public virtual Blog Blog { get; set; }
}

Notará que estamos haciendo que las dos propiedades de navegación (Blog.Posts y Post.Blog) sean virtuales. Esto habilita la característica de **Lazy Loading** de Entity Framework. La carga diferida significa que el contenido de estas propiedades se cargará automáticamente desde la base de datos cuando intente acceder a ellas.
