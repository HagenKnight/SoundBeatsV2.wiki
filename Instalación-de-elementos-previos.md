## .NETCore SDK

Ud debe tener instalado **.NETCore** en su máquina, ya sea de sistema operativo Windows, Linux o MacOs. Si no lo ha instalado, visite la siguiente página y siga las instrucciones que allí le señalan:<br>
https://dotnet.microsoft.com/download

Verifique si está instalado en su sistema con los siguientes comandos:

```console 
dotnet --list-sdks
```

```console
dotnet --list-runtimes
```

***

## Entity Framework Core

### Instalación de las herramientas

Abra una ventana de consola y ejecute el comando:

```console
dotnet tool install --global dotnet-ef
```

Si requiere actualizar la herramienta, ejecute: 

```console 
dotnet tool update --global dotnet-ef
```


### Comprobación de instalación de EF

```console
dotnet ef
```

Si requiere más información, consulte [Dotnet CLI](https://docs.microsoft.com/es-es/ef/core/cli/dotnet).

***

## Instalación de Git

Según su sistema operativo que tenga, seleccione el enlace correspondiente.

### Windows
https://git-scm.com/download/win

### Mac
https://git-scm.com/download/mac

### Linux
https://git-scm.com/download/linux