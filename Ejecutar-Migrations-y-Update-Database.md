1. Desde la consola, ingrese a la carpeta _SoundBeats.Infrastructure_

    ```console
    cd src\SoundBeats.Infrastructure
    ````

1. Cuando deba actualizar su modelo de Entidades, ejecute migrations cambiándole el nombre de la migración; en el siguiente comando se ejecuta para una migración que se llamará "InitialModel", reemplace por el nuevo nombre y que indique algún cambio relevante a través del nombre[^1]:

    ```console
    dotnet ef migrations add InitialModel --context SoundBeatsDbContext --project ../SoundBeats.Infrastructure.Persistence/SoundBeats.Infrastructure.Persistence.csproj --startup-project ../SoundBeats.Api/SoundBeats.Api.csproj --output-dir Data/Migrations --verbose

    ```  
1. Ejecute la actualización de base de datos con el comando _database update_.
    ```console
    dotnet ef database update --context SoundBeatsDbContext --project ../SoundBeats.Infrastructure.Persistence/SoundBeats.Infrastructure.Persistence.csproj --startup-project ../SoundBeats.Api/SoundBeats.Api.csproj --verbose
    ```

1. Confirme en su gestor de base de datos la correcta creación de las tablas a partir de las entidades del proyecto SoundBeats.Core.Entities.


[^1] Las opciones de Entity Framework vía CLI se pueden consultar en: https://learn.microsoft.com/en-us/ef/core/cli/dotnet#common-options