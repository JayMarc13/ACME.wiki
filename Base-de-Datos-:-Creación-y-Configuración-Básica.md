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
Si ya has creado los modelos de tu proyecto y has instalado Entity Framework Core, para utilizar la cadena de conexión y establecer la conexión con la base de datos debes configurar el archivo "appsettings.json" y alli configurar la ruta de la base de Datos en tu equipo 
{

  "ConnectionStrings": {

    "DefaultConnection": "Data Source=(LocalDB)\\MSSQLLocalDB;AttachDbFilename=C:\\Users\\jay.paragas.ext\\Documents\\Proyectos\\ProyectoACME\\ACME-Backend\\ACME\\db\\acmeDataBase.mdf;Integrated Security=True"

  },

Esta es la ruta de la base de datos en la cual nos conectaremos con la base de datos, si se mueven los archivos de la base de datos hay que cambiar la ruta

"Logging": {

    "LogLevel": {

      "Default": "Information",

      "Microsoft.AspNetCore": "Warning"

    }
Esta sección define la configuración de registro de la aplicación. Establece el nivel de registro predeterminado como "Information" y el nivel de registro para los componentes de Microsoft.AspNetCore como "Warning". Esto afecta la cantidad de información que se registra durante la ejecución de la aplicación

  "Jwt": {

    "Key": "25E9768D-2D5D-4DAD-B338-8F497EDE5AF7",

    "Issuer": "https://localhost:7152",

    "Audience": "https://localhost:7152"

  },

Esta sección contiene la configuración relacionada con JSON Web Tokens (JWT), que se utiliza para la autenticación y autorización en la aplicación. Define la clave secreta ("Key") utilizada para firmar y verificar los tokens, así como el emisor ("Issuer") y la audiencia ("Audience") del token.

  "AllowedHosts": "*"

}

Esta sección define los hosts permitidos para la aplicación. En este caso, el valor "*" indica que se permiten todos los hosts.

## Conectar con Angular (Enviorment)
En Angular, puedes utilizar la configuración del entorno utilizando la funcionalidad de environment. Aquí te explico cómo puedes establecer una conexión en una aplicación de Angular utilizando environment.


En la carpeta src/environments, encontrarás los archivos de configuración para diferentes entornos, como environment.ts y environment.prod.ts. El archivo environment.ts se utiliza para el entorno de desarrollo local y environment.prod.ts se utiliza para el entorno de producción. Puedes agregar más archivos de entorno según tus necesidades.


Abre el archivo environment.ts y define una variable para la URL de la API o el backend que deseas utilizar. Por ejemplo:


export const environment = {

  production: false,

  apiBaseUrl: 'http://localhost:3000' // Reemplaza con la URL de tu API

};

En tu servicio de Angular que necesita establecer la conexión, importa el environment y utiliza la propiedad apiBaseUrl. Por ejemplo:

import { environment } from '../../environments/environment';

import { HttpClient } from '@angular/common/http';


@Injectable({

  providedIn: 'root'

})

export class BlogService {

  private baseUrl = environment.apiBaseUrl;


  constructor(private http: HttpClient) { }


  // Resto de métodos del servicio

}

Ahora puedes utilizar this.baseUrl en tu servicio para construir las URL de la API y realizar las llamadas HTTP a tu backend. Por ejemplo:

getBlogs() {

  return this.http.get(`${this.baseUrl}/blogs`);

}

De esta manera, utilizando la configuración de environment, puedes establecer la URL de conexión en función del entorno en el que se esté ejecutando la aplicación. Esto te permite cambiar fácilmente la URL de la API según el entorno de desarrollo o producción sin modificar el código de tu servicio.


Recuerda actualizar la URL en cada archivo de configuración de entorno según corresponda.


Espero que esta explicación te ayude a establecer una conexión en tu aplicación de Angular utilizando environment.
