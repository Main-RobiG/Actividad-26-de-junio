# Integracion_Datos.md

# Actividad de Laboratorio
## Sesión 20 - Integración de Datos, APIs y Carga Masiva

Nombre: Sergio Roberto Gudiel Sian

Carné: 201404365

Fecha: 26/06/2026

---

# Parte 1: Evaluación Conceptual y Buenas Prácticas

## Tabla comparativa

| Formato |                 Ventajas                 |                     Desventajas                     |
|---------|------------------------------------------|-----------------------------------------------------|
| CSV     |           Ligereza y velocidad           |          sin jerarquia ni datos complejos           |
| XML     | Flexibilidad, datos complejos y jerarquia|es mas robusto por eso consume mas memoria y espacio |


## 1. Diferencia entre Serialización y Deserialización

La serialización es el proceso de convertir un objeto en un formato interactivo, para ser almacenado o poderse enviar mediante una API.

La deserialización es el proceso contrario: es el proceso de decodifica el formato de una API a un formato reconocible para el objeto en cuestion usando las librerias del leuje utilizado.

---

## 2. Antipatrón N+1 y Batching

El problema N+1 ocurre cuando ocurre una carga de datos masivos, pues cada procedimiento tiene que hacerse invidualmente haciendo esto un proceso lento y cada vez mas complejo.

La solución consiste en almacenar temporalmente los registros en una colección y posteriormente insertarlos todos, disminuyendo el número de operaciones contra la base de datos.

---

# Parte 2: Implementación Práctica

## Desafío 1
### Consumo de Endpoint y Deserialización

```csharp
using System;
using System.Net.Http;
using System.Text.Json;
using System.Threading.Tasks;

public class Alumno
{
    public int Id { get; set; }
    public string Nombre { get; set; }
    public string Carrera { get; set; }
}

public class ApiService
{
    private readonly HttpClient httpClient = new HttpClient();

    public async Task<Alumno> ObtenerAlumnoAsync()
    {
        try
        {
            HttpResponseMessage response =
                await httpClient.GetAsync("https://api.usac.edu/v1/alumnos");

            response.EnsureSuccessStatusCode();

            string json = await response.Content.ReadAsStringAsync();

            var opciones = new JsonSerializerOptions
            {
                PropertyNameCaseInsensitive = true
            };

            Alumno alumno =
                JsonSerializer.Deserialize<Alumno>(json, opciones);

            return alumno;
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Error: {ex.Message}");
            return null;
        }
    }
}
```

---

## Desafío 2
### Endpoint para carga masiva CSV

```csharp
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using System.Collections.Generic;
using System.IO;
using System.Threading.Tasks;

[ApiController]
[Route("api/[controller]")]
public class AlumnosController : ControllerBase
{
    private readonly AppDbContext _context;

    public AlumnosController(AppDbContext context)
    {
        _context = context;
    }

    [HttpPost]
    [Route("CargaMasiva")]
    public async Task<IActionResult> CargarArchivo(IFormFile archivo)
    {
        if (archivo == null || archivo.Length == 0)
            return BadRequest("Archivo inválido.");

        var alumnos = new List<Alumno>();

        using (var reader = new StreamReader(archivo.OpenReadStream()))
        {
            string linea;

            while ((linea = await reader.ReadLineAsync()) != null)
            {
                var datos = linea.Split(',');

                alumnos.Add(new Alumno
                {
                    Nombre = datos[0],
                    Carrera = datos[1]
                });
            }
        }

        await _context.Alumnos.AddRangeAsync(alumnos);
        await _context.SaveChangesAsync();

        return Ok("Carga realizada sin clavos");
    }
}
```

---

# Parte 3: Referencias Bibliográficas

Facultad de Ingeniería, USAC. (2026). *Sesión 20: Integración de Datos. Consumo de APIs Externas y Carga Masiva (CSV/XML).* Laboratorio del curso Introducción a la Programación y Computación 2. Guatemala.

Microsoft. (2026). *System.Text.Json Namespace*. https://learn.microsoft.com/dotnet/api/system.text.json

Microsoft. (2026). *HttpClient Class*. https://learn.microsoft.com/dotnet/api/system.net.http.httpclient

Microsoft. (2026). *ASP.NET Core Web API*. https://learn.microsoft.com/aspnet/core/web-api