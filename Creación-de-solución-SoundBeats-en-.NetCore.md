<p align="center">
<img src="https://utech.academy/wp-content/uploads/2019/03/NET_core.png" width="100" height="100" />
</p>

A través de los siguientes pasos ud podrá crear una solución .NETCore diseñada para cumplir con la arquitectura de software llamada "[Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)"y que contempla aspectos en diseño fundamentales para crear un aplicación de fácil mantenimiento y testeo.

Se creará una solución de Visual Studio llamada "**SoundBeats**" y todos los proyectos relacionados a dicha solución, tendrán como prefijo "SoundBeats", p.ej, "SoundBeats.Api", "SoundBeats.Core", etc.


## Creación de la solución desde CLI (Command Line Interface)

Los siguientes pasos los debe ejecutar desde consola de Windows o bash de Linux/OS.

1. Destine una carpeta de su sistema para la creación del proyecto. 

1. Cree la carpeta con el nombre que llevara su solución de Visual Studio 2022 / VS Code

    ```console
    mkdir SoundBeats
    ``` 
1. Ingrese a la carpeta recién creada.

    ```console
    cd SoundBeats
    ```

1. Cree la solución de Visual Studio; al ejecutar el siguiente comando, _dotnet_ tomará como nombre de la solución el nombre de la carpeta contenedora.

    ```console
    dotnet new sln
    ```

    ```console
    dotnet new globaljson
    ``` 

1. Cree los proyectos de biblioteca de clase ajustados a Clean Architecture. Está pensado para utilizar versión .Net 7.0

* Para la Reglas de Negocio (Entities Layer o Core)

    ```console
    dotnet new classlib -o src\SoundBeats.Core -f "net7.0"
    ```

    ```console
    dotnet sln add src\SoundBeats.Core\SoundBeats.Core.csproj
    ```

* Para acceso a datos (Infrastructure)

    ```console
    dotnet new classlib -o src\SoundBeats.Infrastructure -f "net7.0"
    ```

    ```console 
    dotnet sln add src\SoundBeats.Infrastructure\SoundBeats.Infrastructure.csproj
    ```
* Proyecto Web Api
    ```console
    dotnet new webapi -o src\SoundBeats.Api -f "net7.0" 
    ```
    ```console
    dotnet sln add src\SoundBeats.Api\SoundBeats.Api.csproj
    ```

## Referencias entre proyectos


1. Establezca la referencia para el proyecto _**SoundBeats.Infrastructure**_ hacia el proyecto Core:

    ```console
    dotnet add src\SoundBeats.Infrastructure\SoundBeats.Infrastructure.csproj reference src\SoundBeats.Core\SoundBeats.Core.csproj
    ```

1. Establezca las referencias para el proyecto _**SoundBeats.Api**_ hacia los proyectos Infrastructure y Core:

    ```console
    dotnet add src\SoundBeats.Api\SoundBeats.Api.csproj reference src\SoundBeats.Core\SoundBeats.Core.csproj
    
    dotnet add src\SoundBeats.Api\SoundBeats.Api.csproj reference src\SoundBeats.Infrastructure\SoundBeats.Infrastructure.csproj
    ```

## Instalación de paquetes para cada proyecto

### Paquetes para proyecto Infrastructure

* Paquetes de EntityFramework 

    ```console
    dotnet add src\SoundBeats.Infrastructure\SoundBeats.Infrastructure.csproj package Microsoft.EntityFrameworkCore.Tools --version 7.0.1
    dotnet add src\SoundBeats.Infrastructure\SoundBeats.Infrastructure.csproj package Microsoft.EntityFrameworkCore.Design --version 7.0.1
    ```

* Paquetes para conector SqlServer

    ```console
    dotnet add src\SoundBeats.Infrastructure\SoundBeats.Infrastructure.csproj package Microsoft.EntityFrameworkCore.SqlServer --version 7.0.1
    ```
* Paquetes para conector MySQL

    ```console
    dotnet add src\SoundBeats.Infrastructure\SoundBeats.Infrastructure.csproj package Pomelo.EntityFrameworkCore.MySql --version 7.0.0-silver.1
    ```

* Paquetes para SQLite
    ```console
    dotnet add src\SoundBeats.Infrastructure\SoundBeats.Infrastructure.csproj package Microsoft.EntityFrameworkCore.Sqlite --version 7.0.1
    ```

* Paquetes de ASP Identity

    ```console
    dotnet add src\SoundBeats.Infrastructure\SoundBeats.Infrastructure.csproj package Microsoft.AspNetCore.Identity --version 2.2.0
    dotnet add src\SoundBeats.Infrastructure\SoundBeats.Infrastructure.csproj package Microsoft.AspNetCore.Identity.EntityFrameworkCore --version 7.0.1
    ```


### Paquetes para proyecto Api

* Paquetes de EntityFramework y conectores de BD

    ```console
    dotnet add src\SoundBeats.Api\SoundBeats.Api.csproj package Microsoft.EntityFrameworkCore
    dotnet add src\SoundBeats.Api\SoundBeats.Api.csproj package Microsoft.EntityFrameworkCore.Tools
    dotnet add src\SoundBeats.Api\SoundBeats.Api.csproj package Microsoft.EntityFrameworkCore.Design

    dotnet add src\SoundBeats.Api\SoundBeats.Api.csproj package Microsoft.EntityFrameworkCore.SqlServer --version 7.0.1
    dotnet add src\SoundBeats.Api\SoundBeats.Api.csproj package Pomelo.EntityFrameworkCore.MySql --version 7.0.0-silver.1
    dotnet add src\SoundBeats.Api\SoundBeats.Api.csproj package Microsoft.EntityFrameworkCore.Sqlite --version 7.0.1

    ```
