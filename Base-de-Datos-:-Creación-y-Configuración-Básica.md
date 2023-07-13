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
