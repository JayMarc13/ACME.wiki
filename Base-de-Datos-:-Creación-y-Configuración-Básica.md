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

## 2.1 Guardar cambios en los Modelos
Cuando realizas cambios en el modelo de datos, como agregar una nueva tabla o modificar una columna existente, necesitas reflejar esos cambios en la base de datos. Las migraciones te permiten generar scripts o ejecutar comandos para aplicar estos cambios en la base de datos sin perder los datos existentes.

Las **migraciones** se crean utilizando el **Entity Framework Core** y pueden generar automáticamente los scripts SQL necesarios para aplicar los cambios en la base de datos. Estos cambios se almacenan en archivos de migración que contienen instrucciones para actualizar o revertir la estructura de la base de datos. 

Aquí hay algunos comandos de consola comunes que puedes ejecutar en la terminal o símbolo del sistema:

Para agregar migraciones:
> dotnet ef migrations add <NombreMigracion>

Este comando generará una nueva migración en tu proyecto, que contiene los cambios en la estructura de la base de datos.

Para aplicar migraciones:
> dotnet ef database update

Este comando aplicará las migraciones pendientes en la base de datos, actualizando su estructura para que coincida con los cambios definidos en las migraciones. 

## 3.Creando la Conexión
Si ya has creado los modelos de tu proyecto y has instalado Entity Framework Core, puedes seguir los siguientes pasos para utilizar la cadena de conexión y establecer la conexión con la base de datos:
1.
##Conectar con Angular (Enviorment)