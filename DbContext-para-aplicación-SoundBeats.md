## Adición en Proyecto SoundBeats.Api

1. Abra el archivo appsettings.json del proyecto _**SoundBeats.Api**_ y agregue el siguiente código en la línea 2

* Para MS SqlServer

```javascript
  "ConnectionStrings": {
    "SoundBeatsConnection": "Data Source=yourLocalServerPath;Initial Catalog=SoundBeats;Persist Security Info=True;User ID=yourUser;Password=yourPassword;Connection Timeout=3;Encrypt=False"
  },
```

* Para MySql

```javascript
  "ConnectionStrings": {
    "SoundBeatsConnection": "Server=localhost;Port=3306;Database=soundbeats;Uid=root;Pwd=mysqlserver;"
  },
```

***


## Adición en Proyecto SoundBeats.Infrastructure

1. Cree una carpeta llamada "Data" dentro del proyecto _**SoundBeats.Infrastructure**_.

2. En la carpeta Data, cree una clase que llamará **SoundBeatsDbContext**.

3. Reemplace el contenido de la clase con el siguiente código:

```cs
using Microsoft.EntityFrameworkCore;
using SoundBeats.Core.Entities;

namespace SoundBeats.Infrastructure.Data
{
    public class SoundBeatsDbContext : DbContext
    {
        public SoundBeatsDbContext(DbContextOptions<SoundBeatsDbContext> options) : base(options)
        {

        }

        /* Inserte aquí todas las referencias a las entidades localizadas en el Namespace SoundBeats.Core.Entities*/
        public DbSet<Country> Countries { get; set; }
        public DbSet<Artist> Artists { get; set; }
        public DbSet<Musician> Musicians { get; set; }
        public DbSet<GroupMember> GroupMembers { get; set; }
        public DbSet<Album> Albums{ get; set; }
        public DbSet<Genre> Genres { get; set; }
        public DbSet<Song> Songs { get; set; }
        public DbSet<SongReview> SongReviews { get; set; }

        protected override void OnModelCreating(ModelBuilder modelBuilder)
        {
            // Singularize table name
            foreach (IMutableEntityType entity in modelBuilder.Model.GetEntityTypes())
            {
                if (entity.BaseType == null)
                {
                    entity.SetTableName(entity.DisplayName());
                }
            }
        }
    }
}
```

***

## Agregar Startup.cs

El proyecto WebApi generado no contiene la clase Startup, todo está registrado en la clase Program.cs, la cual luce así:

```cs
var builder = WebApplication.CreateBuilder(args);

// Add services to the container.

builder.Services.AddControllers();
// Learn more about configuring Swagger/OpenAPI at https://aka.ms/aspnetcore/swashbuckle
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

// Configure the HTTP request pipeline.
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseHttpsRedirection();
app.UseAuthorization();
app.MapControllers();
app.Run();
```
Como puede ver en el código anterior, el middleware y los servicios se registran en la clase Program.cs. Agregaremos entonces una nueva clase llamada "Startup.cs" en el projecto "SoundBeats.Api". Agregue el siguiente código:

```cs
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;

using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.HttpsPolicy;
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;

using SoundBeats.Core.Interfaces;
using SoundBeats.Infrastructure.Data;
using SoundBeats.Infrastructure.Repositories;

namespace SoundBeats.Api
{
    public class Startup
    {
        public IConfiguration Configuration { get; }
        public Startup(IConfiguration configuration)
        {
            Configuration = configuration;
        }

        // This method gets called by the runtime. Use this method to add services to the container.
        public void ConfigureServices(IServiceCollection services)
        {

        }

        // This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
        public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
        {

        }

    }
}
```

Se tiene dos métdodos, ConfigureServices() y Configure(), los cuales se usarán para registrar los servicios en el contenedor de IoC y las peticiones tipo HTTP respectivamente. 

Modifique el archivo Program.cs de la siguiente forma:

```cs 
using Microsoft.Identity.Client;
using SoundBeats.Api;

namespace SoundBeats.Api
{
    public class Program
    {
        public static void Main(string[] args)
        {
            CreateHostBuilder(args).Build().Run();
        }

        public static IHostBuilder CreateHostBuilder(string[] args) =>
            Host.CreateDefaultBuilder(args)
                .ConfigureWebHostDefaults(webBuilder =>
                {
                    webBuilder.UseStartup<Startup>();
                });
    }
}
```

Y agregue los siguientes elementos a los métodos dentro de Startup.cs

```cs
// This method gets called by the runtime. Use this method to add services to the container.
public void ConfigureServices(IServiceCollection services)
{
    services.AddControllers();
    // Learn more about configuring Swagger/OpenAPI at https://aka.ms/aspnetcore/swashbuckle
    services.AddEndpointsApiExplorer();
    services.AddSwaggerGen();

    /* connection string to DBContext */
    services.AddDbContext<SoundBeatsDbContext>(options => {
        // Add the DbConnector for your project
        options.UseSqlServer(Configuration.GetConnectionString("SoundBeatsConnection"));
    });

    /* Inversion of Control container*/
    services.AddTransient<IGenreRepository, GenreRepository>();
}

// This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
{
    // Configure the HTTP request pipeline.
    if (env.IsDevelopment())
    {
        app.UseSwagger();
        app.UseSwaggerUI();
    }

    app.UseHttpsRedirection();
    app.UseRouting();
    app.UseAuthorization();
    app.UseEndpoints(endpoints =>
    {
        endpoints.MapControllers();
    });
}

```


## Adición en Proyecto SoundBeats.Api

4. Abra el archivo **Startup.cs** del proyecto _**SoundBeats.Web**_ y en el método **ConfigureServices**, agregue la sigiuente línea:

```cs
services.AddDbContext<SoundBeatsDbContext>(options =>
                options.UseMySQL(Configuration.GetConnectionString("SoundBeatsConnection")));
```
y agregue la siguiente línea al final de la sección de usings:

```cs 
using SoundBeats.Infrastructure.Data;
using Microsoft.EntityFrameworkCore;
``` 

