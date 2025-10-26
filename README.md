# Documentación Completa de C# (.NET)

Esta documentación interactiva cubre todos los conceptos básicos de C# ejecutándose en Jupyter Notebook con .NET Interactive.

**Configuración recomendada:**
- .NET 6/7/8 SDK
- .NET Interactive Jupyter Kernel
- Visual Studio Code con extensión C#

---

## 1. Información del Sistema .NET

Comencemos verificando nuestra instalación de .NET y sus características:


```C#
using System;
using System.Runtime.InteropServices;

Console.WriteLine("=== INFORMACIÓN DEL SISTEMA .NET ===");
Console.WriteLine($"Versión de .NET: {Environment.Version}");
Console.WriteLine($"Sistema Operativo: {RuntimeInformation.OSDescription}");
Console.WriteLine($"Arquitectura: {RuntimeInformation.OSArchitecture}");
Console.WriteLine($"Framework: {RuntimeInformation.FrameworkDescription}");
Console.WriteLine($"Directorio actual: {Environment.CurrentDirectory}");
Console.WriteLine($"Nombre de la máquina: {Environment.MachineName}");
Console.WriteLine($"Usuario actual: {Environment.UserName}");
Console.WriteLine($"Fecha y hora actual: {DateTime.Now:yyyy-MM-dd HH:mm:ss}");
```



<div>
    <div id='dotnet-interactive-this-cell-5284.Microsoft.DotNet.Interactive.Http.HttpPort' style='display: none'>
        The below script needs to be able to find the current output cell; this is an easy method to get it.
    </div>
    <script type='text/javascript'>
async function probeAddresses(probingAddresses) {
    function timeout(ms, promise) {
        return new Promise(function (resolve, reject) {
            setTimeout(function () {
                reject(new Error('timeout'))
            }, ms)
            promise.then(resolve, reject)
        })
    }

    if (Array.isArray(probingAddresses)) {
        for (let i = 0; i < probingAddresses.length; i++) {

            let rootUrl = probingAddresses[i];

            if (!rootUrl.endsWith('/')) {
                rootUrl = `${rootUrl}/`;
            }

            try {
                let response = await timeout(1000, fetch(`${rootUrl}discovery`, {
                    method: 'POST',
                    cache: 'no-cache',
                    mode: 'cors',
                    timeout: 1000,
                    headers: {
                        'Content-Type': 'text/plain'
                    },
                    body: probingAddresses[i]
                }));

                if (response.status == 200) {
                    return rootUrl;
                }
            }
            catch (e) { }
        }
    }
}

function loadDotnetInteractiveApi() {
    probeAddresses(["http://172.16.0.108:2048/", "http://127.0.0.1:2048/"])
        .then((root) => {
        // use probing to find host url and api resources
        // load interactive helpers and language services
        let dotnetInteractiveRequire = require.config({
        context: '5284.Microsoft.DotNet.Interactive.Http.HttpPort',
                paths:
            {
                'dotnet-interactive': `${root}resources`
                }
        }) || require;

            window.dotnetInteractiveRequire = dotnetInteractiveRequire;

            window.configureRequireFromExtension = function(extensionName, extensionCacheBuster) {
                let paths = {};
                paths[extensionName] = `${root}extensions/${extensionName}/resources/`;
                
                let internalRequire = require.config({
                    context: extensionCacheBuster,
                    paths: paths,
                    urlArgs: `cacheBuster=${extensionCacheBuster}`
                    }) || require;

                return internalRequire
            };
        
            dotnetInteractiveRequire([
                    'dotnet-interactive/dotnet-interactive'
                ],
                function (dotnet) {
                    dotnet.init(window);
                },
                function (error) {
                    console.log(error);
                }
            );
        })
        .catch(error => {console.log(error);});
    }

// ensure `require` is available globally
if ((typeof(require) !==  typeof(Function)) || (typeof(require.config) !== typeof(Function))) {
    let require_script = document.createElement('script');
    require_script.setAttribute('src', 'https://cdnjs.cloudflare.com/ajax/libs/require.js/2.3.6/require.min.js');
    require_script.setAttribute('type', 'text/javascript');
    
    
    require_script.onload = function() {
        loadDotnetInteractiveApi();
    };

    document.getElementsByTagName('head')[0].appendChild(require_script);
}
else {
    loadDotnetInteractiveApi();
}

    </script>
</div>


    === INFORMACIÓN DEL SISTEMA .NET ===
    Versión de .NET: 8.0.21
    Sistema Operativo: Microsoft Windows 10.0.26100
    Arquitectura: X64
    Framework: .NET 8.0.21
    Directorio actual: C:\Users\eduar\Documents\luenguaje\C#
    Nombre de la máquina: YHWH
    Usuario actual: eduar
    Fecha y hora actual: 2025-10-25 20:41:41
    

## 2. Variables y Tipos de Datos

C# es un lenguaje fuertemente tipado. Las variables deben declararse con un tipo específico.


```C#
using System;

Console.WriteLine("=== TIPOS DE DATOS EN C# ===");

// Tipos numéricos enteros
int edad = 25;
long poblacionMundial = 8000000000L;
short temperatura = -10;
byte porcentaje = 100;

// Tipos numéricos de punto flotante
float altura = 1.75f;
double peso = 70.5;
decimal precio = 19.99m;

// Tipos de caracteres y cadenas
char inicial = 'J';
string nombre = "Juan Pérez";

// Tipos lógicos
bool esEstudiante = true;
bool tieneDescuento = false;

// Tipos nullable
int? telefono = null;
DateTime? fechaNacimiento = new DateTime(1995, 6, 15);

// Tipo var (inferencia de tipo)
var ciudad = "Madrid"; // El compilador infiere que es string
var año = 2024; // El compilador infiere que es int

// Mostrar información de tipos
Console.WriteLine($"Edad: {edad} (Tipo: {edad.GetType().Name})");
Console.WriteLine($"Altura: {altura} (Tipo: {altura.GetType().Name})");
Console.WriteLine($"Precio: {precio} (Tipo: {precio.GetType().Name})");
Console.WriteLine($"Nombre: {nombre} (Tipo: {nombre.GetType().Name})");
Console.WriteLine($"Es estudiante: {esEstudiante} (Tipo: {esEstudiante.GetType().Name})");
Console.WriteLine($"Teléfono: {telefono?.ToString() ?? "null"} (Tipo: {telefono?.GetType().Name ?? "int?"})");
Console.WriteLine($"Ciudad: {ciudad} (Tipo inferido: {ciudad.GetType().Name})");

// Conversiones de tipo
string edadTexto = edad.ToString();
int edadConvertida = Convert.ToInt32(edadTexto);
Console.WriteLine($"\nConversión: {edadTexto} → {edadConvertida}");
```

    === TIPOS DE DATOS EN C# ===
    Edad: 25 (Tipo: Int32)
    Altura: 1.75 (Tipo: Single)
    Precio: 19.99 (Tipo: Decimal)
    Nombre: Juan Pérez (Tipo: String)
    Es estudiante: True (Tipo: Boolean)
    Teléfono: null (Tipo: int?)
    Ciudad: Madrid (Tipo inferido: String)
    
    Conversión: 25 → 25
    

## 3. Constantes y Variables Readonly

C# tiene constantes en tiempo de compilación y variables readonly.


```C#
using System;

Console.WriteLine("=== CONSTANTES Y READONLY ===");

// Constantes en tiempo de compilación
const string NOMBRE_APLICACION = "Mi Aplicación C#";
const string VERSION = "1.0.0";
const double PI = 3.14159265359;
const int DIAS_SEMANA = 7;

// Variables readonly (se asignan en tiempo de ejecución)
readonly DateTime fechaInicio = DateTime.Now;
readonly string mensajeBienvenida = $"Bienvenido a {NOMBRE_APLICACION}";

Console.WriteLine($"Aplicación: {NOMBRE_APLICACION}");
Console.WriteLine($"Versión: {VERSION}");
Console.WriteLine($"Pi: {PI}");
Console.WriteLine($"Días de la semana: {DIAS_SEMANA}");
Console.WriteLine($"Fecha de inicio: {fechaInicio:yyyy-MM-dd HH:mm:ss}");
Console.WriteLine($"Mensaje: {mensajeBienvenida}");

// Enumeraciones
enum DiaSemana
{
    Lunes = 1,
    Martes,
    Miercoles,
    Jueves,
    Viernes,
    Sabado,
    Domingo
}

DiaSemana hoy = DiaSemana.Viernes;
Console.WriteLine($"\nHoy es: {hoy} (Valor: {(int)hoy})");
Console.WriteLine($"Todos los días: {string.Join(", ", Enum.GetNames<DiaSemana>())}");
```

    === CONSTANTES Y READONLY ===
    Aplicación: Mi Aplicación C#
    Versión: 1.0.0
    Pi: 3.14159265359
    Días de la semana: 7
    Fecha de inicio: 2025-10-25 20:41:42
    Mensaje: Bienvenido a Mi Aplicación C#
    
    Hoy es: Viernes (Valor: 5)
    Todos los días: Lunes, Martes, Miercoles, Jueves, Viernes, Sabado, Domingo
    

## 4. Operadores

C# soporta diversos tipos de operadores para realizar operaciones.


```C#
using System;

Console.WriteLine("=== OPERADORES ARITMÉTICOS ===");
int a = 10;
int b = 3;

Console.WriteLine($"a = {a}, b = {b}");
Console.WriteLine($"Suma: {a} + {b} = {a + b}");
Console.WriteLine($"Resta: {a} - {b} = {a - b}");
Console.WriteLine($"Multiplicación: {a} * {b} = {a * b}");
Console.WriteLine($"División: {a} / {b} = {a / b}");
Console.WriteLine($"División (double): {a} / {b} = {(double)a / b:F2}");
Console.WriteLine($"Módulo: {a} % {b} = {a % b}");

// Operadores de incremento y decremento
int x = 5;
Console.WriteLine($"\nIncremento/Decremento:");
Console.WriteLine($"x = {x}");
Console.WriteLine($"x++ = {x++} (después x = {x})");
Console.WriteLine($"++x = {++x}");
Console.WriteLine($"x-- = {x--} (después x = {x})");

Console.WriteLine("\n=== OPERADORES DE COMPARACIÓN ===");
Console.WriteLine($"{a} == {b}: {a == b}");
Console.WriteLine($"{a} != {b}: {a != b}");
Console.WriteLine($"{a} > {b}: {a > b}");
Console.WriteLine($"{a} < {b}: {a < b}");
Console.WriteLine($"{a} >= {b}: {a >= b}");
Console.WriteLine($"{a} <= {b}: {a <= b}");

Console.WriteLine("\n=== OPERADORES LÓGICOS ===");
bool p = true;
bool q = false;

Console.WriteLine($"p = {p}, q = {q}");
Console.WriteLine($"p && q: {p && q}");
Console.WriteLine($"p || q: {p || q}");
Console.WriteLine($"!p: {!p}");

Console.WriteLine("\n=== OPERADORES DE ASIGNACIÓN ===");
int valor = 10;
Console.WriteLine($"valor = {valor}");
valor += 5;
Console.WriteLine($"valor += 5: {valor}");
valor -= 3;
Console.WriteLine($"valor -= 3: {valor}");
valor *= 2;
Console.WriteLine($"valor *= 2: {valor}");
valor /= 4;
Console.WriteLine($"valor /= 4: {valor}");
```

    === OPERADORES ARITMÉTICOS ===
    a = 10, b = 3
    Suma: 10 + 3 = 13
    Resta: 10 - 3 = 7
    Multiplicación: 10 * 3 = 30
    División: 10 / 3 = 3
    División (double): 10 / 3 = 3.33
    Módulo: 10 % 3 = 1
    
    Incremento/Decremento:
    x = 5
    x++ = 5 (después x = 6)
    ++x = 7
    x-- = 7 (después x = 6)
    
    === OPERADORES DE COMPARACIÓN ===
    10 == 3: False
    10 != 3: True
    10 > 3: True
    10 < 3: False
    10 >= 3: True
    10 <= 3: False
    
    === OPERADORES LÓGICOS ===
    p = True, q = False
    p && q: False
    p || q: True
    !p: False
    
    === OPERADORES DE ASIGNACIÓN ===
    valor = 10
    valor += 5: 15
    valor -= 3: 12
    valor *= 2: 24
    valor /= 4: 6
    

## 5. Estructuras de Control

### If/Else/Else If


```C#
using System;

Console.WriteLine("=== ESTRUCTURAS IF/ELSE ===");

int nota = 85;
string calificacion;

if (nota >= 90)
{
    calificacion = "Excelente";
}
else if (nota >= 80)
{
    calificacion = "Muy Bueno";
}
else if (nota >= 70)
{
    calificacion = "Bueno";
}
else if (nota >= 60)
{
    calificacion = "Regular";
}
else
{
    calificacion = "Insuficiente";
}

Console.WriteLine($"Nota: {nota} - Calificación: {calificacion}");

// Operador ternario
int edad = 20;
string status = (edad >= 18) ? "Adulto" : "Menor de edad";
Console.WriteLine($"Edad: {edad} - Status: {status}");

// Operador null coalescing
string usuario = null;
string nombreUsuario = usuario ?? "Invitado";
Console.WriteLine($"Usuario: {nombreUsuario}");

// Pattern matching (C# 7.0+)
object valor = "Hola mundo";
if (valor is string texto)
{
    Console.WriteLine($"Es un string con longitud: {texto.Length}");
}

// Switch expression (C# 8.0+)
string obtenerCalificacion(int puntos) => puntos switch
{
    >= 90 => "Excelente",
    >= 80 => "Muy Bueno", 
    >= 70 => "Bueno",
    >= 60 => "Regular",
    _ => "Insuficiente"
};

Console.WriteLine($"Calificación con switch expression: {obtenerCalificacion(75)}");
```

    === ESTRUCTURAS IF/ELSE ===
    Nota: 85 - Calificación: Muy Bueno
    Edad: 20 - Status: Adulto
    Usuario: Invitado
    Es un string con longitud: 10
    Calificación con switch expression: Bueno
    

## 6. Métodos (Funciones)

Los métodos en C# permiten modularizar y reutilizar código.


```C#
using System;

Console.WriteLine("=== MÉTODOS BÁSICOS ===");

// Método simple
string Saludar(string nombre)
{
    return $"Hola, {nombre}!";
}

// Método con parámetros opcionales
string Presentar(string nombre, string apellido = "", int edad = 0)
{
    var resultado = $"Mi nombre es {nombre}";
    if (!string.IsNullOrEmpty(apellido))
        resultado += $" {apellido}";
    if (edad > 0)
        resultado += $" y tengo {edad} años";
    return resultado;
}

// Método con tipos explícitos
double CalcularArea(double largo, double ancho)
{
    return largo * ancho;
}

// Método con params (parámetros variables)
int Sumar(params int[] numeros)
{
    return numeros.Sum();
}

// Método con expresión lambda
Func<int, int, int> Multiplicar = (a, b) => a * b;

// Probar los métodos
Console.WriteLine(Saludar("María"));
Console.WriteLine(Presentar("Juan"));
Console.WriteLine(Presentar("Ana", "García"));
Console.WriteLine(Presentar("Luis", "Martín", 25));
Console.WriteLine($"Área: {CalcularArea(5.5, 3.2)} m²");
Console.WriteLine($"Suma: {Sumar(1, 2, 3, 4, 5)}");
Console.WriteLine($"Multiplicación: {Multiplicar(6, 7)}");

// Método local (dentro de otro método)
void EjemploMetodoLocal()
{
    int Cuadrado(int x) => x * x;
    Console.WriteLine($"\nCuadrado de 8: {Cuadrado(8)}");
}

EjemploMetodoLocal();
```

    === MÉTODOS BÁSICOS ===
    Hola, María!
    Mi nombre es Juan
    Mi nombre es Ana García
    Mi nombre es Luis Martín y tengo 25 años
    Área: 17.6 m²
    Suma: 15
    Multiplicación: 42
    
    Cuadrado de 8: 64
    

## 7. Arrays y Colecciones

C# ofrece arrays tradicionales y colecciones genéricas modernas.


```C#
using System;
using System.Collections.Generic;
using System.Linq;

Console.WriteLine("=== ARRAYS ===");

// Diferentes formas de crear arrays
string[] frutas = { "manzana", "banana", "naranja" };
int[] numeros = new int[] { 1, 2, 3, 4, 5 };
var mixto = new object[] { "texto", 42, true, 3.14 };

Console.WriteLine($"Frutas: {string.Join(", ", frutas)}");
Console.WriteLine($"Números: {string.Join(", ", numeros)}");
Console.WriteLine($"Primer número: {numeros[0]}");
Console.WriteLine($"Último número: {numeros[^1]}"); // Índice desde el final (C# 8.0+)
Console.WriteLine($"Longitud del array: {numeros.Length}");

Console.WriteLine("\n=== LISTAS (List<T>) ===");
var listaFrutas = new List<string> { "manzana", "banana", "naranja" };

// Agregar elementos
listaFrutas.Add("uva");
listaFrutas.AddRange(new[] { "mango", "piña" });
Console.WriteLine($"Lista después de agregar: {string.Join(", ", listaFrutas)}");

// Operaciones de lista
Console.WriteLine($"Contiene 'banana': {listaFrutas.Contains("banana")}");
Console.WriteLine($"Índice de 'naranja': {listaFrutas.IndexOf("naranja")}");
Console.WriteLine($"Número de elementos: {listaFrutas.Count}");

// Remover elementos
listaFrutas.Remove("banana");
Console.WriteLine($"Después de remover 'banana': {string.Join(", ", listaFrutas)}");

Console.WriteLine("\n=== DICCIONARIOS (Dictionary<K,V>) ===");
var estudiante = new Dictionary<string, object>
{
    ["id"] = 1001,
    ["nombre"] = "Carlos Rodriguez",
    ["edad"] = 22,
    ["carrera"] = "Ingeniería en Sistemas",
    ["promedio"] = 8.5
};

Console.WriteLine($"ID: {estudiante["id"]}");
Console.WriteLine($"Nombre: {estudiante["nombre"]}");
Console.WriteLine($"Edad: {estudiante["edad"]} años");

// Agregar nuevos campos
estudiante["email"] = "carlos@example.com";
estudiante["telefono"] = "123-456-7890";

Console.WriteLine("\nDatos actualizados:");
foreach (var (clave, valor) in estudiante)
{
    Console.WriteLine($"{char.ToUpper(clave[0])}{clave.Substring(1)}: {valor}");
}
```

    === ARRAYS ===
    Frutas: manzana, banana, naranja
    Números: 1, 2, 3, 4, 5
    Primer número: 1
    Último número: 5
    Longitud del array: 5
    
    === LISTAS (List<T>) ===
    Lista después de agregar: manzana, banana, naranja, uva, mango, piña
    Contiene 'banana': True
    Índice de 'naranja': 2
    Número de elementos: 6
    Después de remover 'banana': manzana, naranja, uva, mango, piña
    
    === DICCIONARIOS (Dictionary<K,V>) ===
    ID: 1001
    Nombre: Carlos Rodriguez
    Edad: 22 años
    
    Datos actualizados:
    Id: 1001
    Nombre: Carlos Rodriguez
    Edad: 22
    Carrera: Ingeniería en Sistemas
    Promedio: 8.5
    Email: carlos@example.com
    Telefono: 123-456-7890
    

## 8. LINQ y Métodos de Extensión

LINQ (Language Integrated Query) es una característica poderosa de C#.


```C#
using System;
using System.Collections.Generic;
using System.Linq;

Console.WriteLine("=== LINQ Y MÉTODOS DE EXTENSIÓN ===");

var numeros = new List<int> { 5, 2, 8, 1, 9, 3, 7, 4, 6 };
Console.WriteLine($"Lista original: {string.Join(", ", numeros)}");

// Información básica
Console.WriteLine($"Cantidad de elementos: {numeros.Count}");
Console.WriteLine($"Suma total: {numeros.Sum()}");
Console.WriteLine($"Promedio: {numeros.Average():F2}");
Console.WriteLine($"Valor máximo: {numeros.Max()}");
Console.WriteLine($"Valor mínimo: {numeros.Min()}");

// Ordenamiento
var numerosAsc = numeros.OrderBy(n => n).ToList();
var numerosDesc = numeros.OrderByDescending(n => n).ToList();
Console.WriteLine($"Ordenado ascendente: {string.Join(", ", numerosAsc)}");
Console.WriteLine($"Ordenado descendente: {string.Join(", ", numerosDesc)}");

// Filtrar elementos
var pares = numeros.Where(n => n % 2 == 0).ToList();
var mayoresQueCinco = numeros.Where(n => n > 5).ToList();
Console.WriteLine($"Números pares: {string.Join(", ", pares)}");
Console.WriteLine($"Mayores que 5: {string.Join(", ", mayoresQueCinco)}");

// Transformar elementos
var cuadrados = numeros.Select(n => n * n).ToList();
var cadenas = numeros.Select(n => $"Número: {n}").ToList();
Console.WriteLine($"Cuadrados: {string.Join(", ", cuadrados)}");
Console.WriteLine($"Como cadenas: {string.Join(" | ", cadenas.Take(3))}");

// Operaciones avanzadas
var primerPar = numeros.FirstOrDefault(n => n % 2 == 0);
var ultimoImpar = numeros.LastOrDefault(n => n % 2 == 1);
var tieneNumeroGrande = numeros.Any(n => n > 8);
var todosMenoresQueDiez = numeros.All(n => n < 10);

Console.WriteLine($"Primer número par: {primerPar}");
Console.WriteLine($"Último número impar: {ultimoImpar}");
Console.WriteLine($"¿Hay algún número > 8?: {tieneNumeroGrande}");
Console.WriteLine($"¿Todos son < 10?: {todosMenoresQueDiez}");

// Query syntax (sintaxis de consulta)
var consultaLinq = from n in numeros
                   where n > 4
                   orderby n descending
                   select n * 2;

Console.WriteLine($"Consulta LINQ: {string.Join(", ", consultaLinq)}");
```

    === LINQ Y MÉTODOS DE EXTENSIÓN ===
    Lista original: 5, 2, 8, 1, 9, 3, 7, 4, 6
    Cantidad de elementos: 9
    Suma total: 45
    Promedio: 5.00
    Valor máximo: 9
    Valor mínimo: 1
    Ordenado ascendente: 1, 2, 3, 4, 5, 6, 7, 8, 9
    Ordenado descendente: 9, 8, 7, 6, 5, 4, 3, 2, 1
    Números pares: 2, 8, 4, 6
    Mayores que 5: 8, 9, 7, 6
    Cuadrados: 25, 4, 64, 1, 81, 9, 49, 16, 36
    Como cadenas: Número: 5 | Número: 2 | Número: 8
    Primer número par: 2
    Último número impar: 7
    ¿Hay algún número > 8?: True
    ¿Todos son < 10?: True
    Consulta LINQ: 18, 16, 14, 12, 10
    

## 9. Bucles (Loops)

Los bucles permiten repetir código múltiples veces de manera eficiente.


```C#
using System;
using System.Collections.Generic;

Console.WriteLine("=== BUCLE FOR ===");

// Bucle for básico
for (int i = 1; i <= 5; i++)
{
    Console.WriteLine($"Iteración {i}");
}

// For con múltiples variables
Console.WriteLine("\nTabla de multiplicar del 3:");
for (int i = 1, resultado = 0; i <= 10; i++, resultado = 3 * i)
{
    Console.WriteLine($"3 x {i} = {resultado}");
}

Console.WriteLine("\n=== BUCLE WHILE ===");

int contador = 1;
while (contador <= 3)
{
    Console.WriteLine($"While - Contador: {contador}");
    contador++;
}

Console.WriteLine("\n=== BUCLE DO-WHILE ===");

int numero = 0;
do
{
    Console.WriteLine($"Do-While - Número: {numero}");
    numero++;
} while (numero < 3);

Console.WriteLine("\n=== FOREACH ===");

var colores = new[] { "Rojo", "Verde", "Azul", "Amarillo" };
foreach (string color in colores)
{
    Console.WriteLine($"Color: {color}");
}

// Foreach con índice usando LINQ
Console.WriteLine("\nCon índices:");
foreach (var (color, indice) in colores.Select((c, i) => (c, i)))
{
    Console.WriteLine($"Índice {indice}: {color}");
}

Console.WriteLine("\n=== CONTROL DE FLUJO ===");

// Break y Continue
Console.WriteLine("Números del 1 al 10, saltando el 5:");
for (int i = 1; i <= 10; i++)
{
    if (i == 5)
        continue; // Saltar esta iteración
    
    if (i == 8)
        break; // Salir del bucle
    
    Console.WriteLine($"Número: {i}");
}
```

    === BUCLE FOR ===
    Iteración 1
    Iteración 2
    Iteración 3
    Iteración 4
    Iteración 5
    
    Tabla de multiplicar del 3:
    3 x 1 = 0
    3 x 2 = 6
    3 x 3 = 9
    3 x 4 = 12
    3 x 5 = 15
    3 x 6 = 18
    3 x 7 = 21
    3 x 8 = 24
    3 x 9 = 27
    3 x 10 = 30
    
    === BUCLE WHILE ===
    While - Contador: 1
    While - Contador: 2
    While - Contador: 3
    
    === BUCLE DO-WHILE ===
    Do-While - Número: 0
    Do-While - Número: 1
    Do-While - Número: 2
    
    === FOREACH ===
    Color: Rojo
    Color: Verde
    Color: Azul
    Color: Amarillo
    
    Con índices:
    Índice 0: Rojo
    Índice 1: Verde
    Índice 2: Azul
    Índice 3: Amarillo
    
    === CONTROL DE FLUJO ===
    Números del 1 al 10, saltando el 5:
    Número: 1
    Número: 2
    Número: 3
    Número: 4
    Número: 6
    Número: 7
    

## 10. Clases y Objetos

C# es un lenguaje orientado a objetos. Las clases son plantillas para crear objetos.


```C#
using System;
using System.Collections.Generic;

Console.WriteLine("=== CLASES Y OBJETOS ===");

// Definición de una clase
public class Persona
{
    // Campos privados
    private string nombre;
    private int edad;
    
    // Propiedades públicas
    public string Nombre 
    { 
        get { return nombre; } 
        set { nombre = value ?? throw new ArgumentNullException(nameof(value)); }
    }
    
    public int Edad 
    { 
        get { return edad; } 
        set { edad = value >= 0 ? value : throw new ArgumentOutOfRangeException(nameof(value)); }
    }
    
    // Propiedad automática
    public string Email { get; set; }
    
    // Constructor por defecto
    public Persona()
    {
        nombre = "Sin nombre";
        edad = 0;
        Email = "";
    }
    
    // Constructor con parámetros
    public Persona(string nombre, int edad, string email = "")
    {
        Nombre = nombre;
        Edad = edad;
        Email = email;
    }
    
    // Métodos públicos
    public void Saludar()
    {
        Console.WriteLine($"Hola, soy {Nombre} y tengo {Edad} años.");
    }
    
    public bool EsMayorDeEdad()
    {
        return Edad >= 18;
    }
    
    // Método estático
    public static string ObtenerEspecie()
    {
        return "Homo sapiens";
    }
    
    // Override del método ToString
    public override string ToString()
    {
        return $"Persona: {Nombre}, {Edad} años, Email: {Email}";
    }
}

// Crear objetos y usar la clase
var persona1 = new Persona();
persona1.Nombre = "Ana";
persona1.Edad = 25;
persona1.Email = "ana@email.com";

var persona2 = new Persona("Carlos", 30, "carlos@email.com");

Console.WriteLine("=== INFORMACIÓN DE PERSONAS ===");
Console.WriteLine(persona1.ToString());
Console.WriteLine(persona2.ToString());

persona1.Saludar();
persona2.Saludar();

Console.WriteLine($"{persona1.Nombre} es mayor de edad: {persona1.EsMayorDeEdad()}");
Console.WriteLine($"Especie: {Persona.ObtenerEspecie()}");

// Lista de personas
var personas = new List<Persona>
{
    new Persona("María", 22, "maria@email.com"),
    new Persona("Eduardo", 17, "eduardo@email.com"),
    new Persona("Laura", 35, "laura@email.com")
};

Console.WriteLine("\n=== LISTA DE PERSONAS ===");
foreach (var persona in personas)
{
    Console.WriteLine($"{persona.Nombre}: {(persona.EsMayorDeEdad() ? "Adulto" : "Menor")}");
}
```

    === CLASES Y OBJETOS ===
    === INFORMACIÓN DE PERSONAS ===
    Persona: Ana, 25 años, Email: ana@email.com
    Persona: Carlos, 30 años, Email: carlos@email.com
    Hola, soy Ana y tengo 25 años.
    Hola, soy Carlos y tengo 30 años.
    Ana es mayor de edad: True
    Especie: Homo sapiens
    
    === LISTA DE PERSONAS ===
    María: Adulto
    Eduardo: Menor
    Laura: Adulto
    

## 11. Herencia y Polimorfismo

La herencia permite crear nuevas clases basadas en clases existentes.


```C#
using System;

Console.WriteLine("=== HERENCIA Y POLIMORFISMO ===");

// Clase base
public abstract class Animal
{
    public string Nombre { get; set; }
    public int Edad { get; set; }
    
    public Animal(string nombre, int edad)
    {
        Nombre = nombre;
        Edad = edad;
    }
    
    // Método virtual que puede ser sobrescrito
    public virtual void Dormir()
    {
        Console.WriteLine($"{Nombre} está durmiendo...");
    }
    
    // Método abstracto que debe ser implementado por las clases derivadas
    public abstract void HacerSonido();
    
    public virtual void MostrarInformacion()
    {
        Console.WriteLine($"Animal: {Nombre}, Edad: {Edad} años");
    }
}

// Clase derivada: Perro
public class Perro : Animal
{
    public string Raza { get; set; }
    
    public Perro(string nombre, int edad, string raza) : base(nombre, edad)
    {
        Raza = raza;
    }
    
    public override void HacerSonido()
    {
        Console.WriteLine($"{Nombre} dice: ¡Guau guau!");
    }
    
    public override void MostrarInformacion()
    {
        base.MostrarInformacion(); // Llamar al método de la clase base
        Console.WriteLine($"Raza: {Raza}");
    }
    
    // Método específico de Perro
    public void Perseguir()
    {
        Console.WriteLine($"{Nombre} está persiguiendo algo!");
    }
}

// Clase derivada: Gato
public class Gato : Animal
{
    public bool EsDomestico { get; set; }
    
    public Gato(string nombre, int edad, bool esDomestico = true) : base(nombre, edad)
    {
        EsDomestico = esDomestico;
    }
    
    public override void HacerSonido()
    {
        Console.WriteLine($"{Nombre} dice: ¡Miau!");
    }
    
    public override void Dormir()
    {
        Console.WriteLine($"{Nombre} está durmiendo muy cómodamente en su cama favorita...");
    }
    
    public override void MostrarInformacion()
    {
        base.MostrarInformacion();
        Console.WriteLine($"Doméstico: {(EsDomestico ? "Sí" : "No")}");
    }
    
    public void Ronronear()
    {
        Console.WriteLine($"{Nombre} está ronroneando de felicidad.");
    }
}

// Crear objetos y demostrar herencia
var perro = new Perro("Buddy", 3, "Golden Retriever");
var gato = new Gato("Whiskers", 2);

Console.WriteLine("=== INFORMACIÓN DE MASCOTAS ===");
perro.MostrarInformacion();
Console.WriteLine();
gato.MostrarInformacion();

Console.WriteLine("\n=== COMPORTAMIENTOS ===");
perro.HacerSonido();
gato.HacerSonido();

perro.Dormir();
gato.Dormir();

perro.Perseguir();
gato.Ronronear();

Console.WriteLine("\n=== POLIMORFISMO ===");
// Usando polimorfismo - referencia de la clase base
Animal[] animales = { perro, gato };

foreach (Animal animal in animales)
{
    Console.WriteLine($"--- {animal.Nombre} ---");
    animal.HacerSonido(); // Llama al método sobrescrito en cada clase derivada
    animal.Dormir();
    
    // Verificar tipo específico
    if (animal is Perro perroEspecifico)
    {
        perroEspecifico.Perseguir();
    }
    else if (animal is Gato gatoEspecifico)
    {
        gatoEspecifico.Ronronear();
    }
    Console.WriteLine();
}
```

    === HERENCIA Y POLIMORFISMO ===
    === INFORMACIÓN DE MASCOTAS ===
    Animal: Buddy, Edad: 3 años
    Raza: Golden Retriever
    
    Animal: Whiskers, Edad: 2 años
    Doméstico: Sí
    
    === COMPORTAMIENTOS ===
    Buddy dice: ¡Guau guau!
    Whiskers dice: ¡Miau!
    Buddy está durmiendo...
    Whiskers está durmiendo muy cómodamente en su cama favorita...
    Buddy está persiguiendo algo!
    Whiskers está ronroneando de felicidad.
    
    === POLIMORFISMO ===
    --- Buddy ---
    Buddy dice: ¡Guau guau!
    Buddy está durmiendo...
    Buddy está persiguiendo algo!
    
    --- Whiskers ---
    Whiskers dice: ¡Miau!
    Whiskers está durmiendo muy cómodamente en su cama favorita...
    Whiskers está ronroneando de felicidad.
    
    

## 12. Interfaces

Las interfaces definen contratos que las clases deben cumplir.


```C#
using System;
using System.Collections.Generic;

Console.WriteLine("=== INTERFACES ===");

// Interface básica
public interface IVehiculo
{
    string Marca { get; set; }
    string Modelo { get; set; }
    int Año { get; set; }
    
    void Arrancar();
    void Detener();
    string ObtenerInformacion();
}

// Interface para comportamiento específico
public interface IElectrico
{
    double NivelBateria { get; set; }
    void Cargar();
    double ObtenerAutonomia();
}

// Clase que implementa IVehiculo
public class Automovil : IVehiculo
{
    public string Marca { get; set; }
    public string Modelo { get; set; }
    public int Año { get; set; }
    public double Combustible { get; set; }
    
    public Automovil(string marca, string modelo, int año)
    {
        Marca = marca;
        Modelo = modelo;
        Año = año;
        Combustible = 100; // Tanque lleno
    }
    
    public virtual void Arrancar()
    {
        Console.WriteLine($"El {Marca} {Modelo} ha arrancado con motor de combustión.");
    }
    
    public virtual void Detener()
    {
        Console.WriteLine($"El {Marca} {Modelo} se ha detenido.");
    }
    
    public virtual string ObtenerInformacion()
    {
        return $"{Marca} {Modelo} ({Año}) - Combustible: {Combustible:F1}%";
    }
}

// Clase que implementa múltiples interfaces
public class AutomovilElectrico : Automovil, IElectrico
{
    public double NivelBateria { get; set; }
    
    public AutomovilElectrico(string marca, string modelo, int año) : base(marca, modelo, año)
    {
        NivelBateria = 100; // Batería completa
        Combustible = 0; // No usa combustible
    }
    
    public override void Arrancar()
    {
        Console.WriteLine($"El {Marca} {Modelo} eléctrico ha arrancado silenciosamente.");
    }
    
    public void Cargar()
    {
        Console.WriteLine($"Cargando el {Marca} {Modelo}...");
        NivelBateria = 100;
        Console.WriteLine("Batería cargada al 100%");
    }
    
    public double ObtenerAutonomia()
    {
        return NivelBateria * 4; // 4 km por cada 1% de batería
    }
    
    public override string ObtenerInformacion()
    {
        return $"{Marca} {Modelo} ({Año}) - Batería: {NivelBateria:F1}% - Autonomía: {ObtenerAutonomia():F0} km";
    }
}

// Usar las interfaces
var vehiculos = new List<IVehiculo>
{
    new Automovil("Toyota", "Corolla", 2022),
    new AutomovilElectrico("Tesla", "Model 3", 2023),
    new AutomovilElectrico("Nissan", "Leaf", 2021)
};

Console.WriteLine("=== INFORMACIÓN DE VEHÍCULOS ===");
foreach (var vehiculo in vehiculos)
{
    Console.WriteLine(vehiculo.ObtenerInformacion());
    vehiculo.Arrancar();
    
    // Verificar si implementa IElectrico
    if (vehiculo is IElectrico electrico)
    {
        Console.WriteLine($"Autonomía actual: {electrico.ObtenerAutonomia():F0} km");
        
        if (electrico.NivelBateria < 50)
        {
            electrico.Cargar();
        }
    }
    
    vehiculo.Detener();
    Console.WriteLine();
}

Console.WriteLine("=== TRABAJANDO SOLO CON VEHÍCULOS ELÉCTRICOS ===");
var vehiculosElectricos = vehiculos.OfType<IElectrico>().ToList();

foreach (var electrico in vehiculosElectricos)
{
    Console.WriteLine($"Vehículo eléctrico con {electrico.NivelBateria}% de batería");
    Console.WriteLine($"Autonomía: {electrico.ObtenerAutonomia():F0} km");
}
```

    === INTERFACES ===
    === INFORMACIÓN DE VEHÍCULOS ===
    Toyota Corolla (2022) - Combustible: 100.0%
    El Toyota Corolla ha arrancado con motor de combustión.
    El Toyota Corolla se ha detenido.
    
    Tesla Model 3 (2023) - Batería: 100.0% - Autonomía: 400 km
    El Tesla Model 3 eléctrico ha arrancado silenciosamente.
    Autonomía actual: 400 km
    El Tesla Model 3 se ha detenido.
    
    Nissan Leaf (2021) - Batería: 100.0% - Autonomía: 400 km
    El Nissan Leaf eléctrico ha arrancado silenciosamente.
    Autonomía actual: 400 km
    El Nissan Leaf se ha detenido.
    
    === TRABAJANDO SOLO CON VEHÍCULOS ELÉCTRICOS ===
    Vehículo eléctrico con 100% de batería
    Autonomía: 400 km
    Vehículo eléctrico con 100% de batería
    Autonomía: 400 km
    

## 13. Manejo de Excepciones

El manejo de excepciones permite controlar errores de manera elegante.


```C#
using System;
using System.IO;
using System.Collections.Generic;

Console.WriteLine("=== MANEJO DE EXCEPCIONES ===");

// Ejemplo básico de try-catch
Console.WriteLine("1. División por cero:");
try
{
    int numerador = 10;
    int denominador = 0;
    int resultado = numerador / denominador;
    Console.WriteLine($"Resultado: {resultado}");
}
catch (DivideByZeroException ex)
{
    Console.WriteLine($"Error: No se puede dividir por cero. {ex.Message}");
}

// Múltiples catches
Console.WriteLine("\n2. Conversión de string a número:");
string[] valores = { "123", "abc", "45.67", null };

foreach (string valor in valores)
{
    try
    {
        int numero = Convert.ToInt32(valor);
        Console.WriteLine($"'{valor}' convertido a: {numero}");
    }
    catch (ArgumentNullException ex)
    {
        Console.WriteLine($"Error: El valor es null. {ex.Message}");
    }
    catch (FormatException ex)
    {
        Console.WriteLine($"Error: '{valor}' no tiene un formato válido. {ex.Message}");
    }
    catch (OverflowException ex)
    {
        Console.WriteLine($"Error: '{valor}' está fuera del rango. {ex.Message}");
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Error inesperado con '{valor}': {ex.Message}");
    }
}

// Try-catch-finally
Console.WriteLine("\n3. Acceso a array con finally:");
int[] numeros = { 1, 2, 3, 4, 5 };

try
{
    Console.WriteLine($"Accediendo al índice 2: {numeros[2]}");
    Console.WriteLine($"Accediendo al índice 10: {numeros[10]}"); // Esto causará error
}
catch (IndexOutOfRangeException ex)
{
    Console.WriteLine($"Error: Índice fuera de rango. {ex.Message}");
}
finally
{
    Console.WriteLine("Bloque finally: Esto siempre se ejecuta");
}

// Crear y lanzar excepciones personalizadas
Console.WriteLine("\n4. Excepciones personalizadas:");

public class EdadInvalidaException : Exception
{
    public EdadInvalidaException(string mensaje) : base(mensaje) { }
    
    public EdadInvalidaException(string mensaje, Exception innerException) 
        : base(mensaje, innerException) { }
}

void ValidarEdad(int edad)
{
    if (edad < 0)
        throw new EdadInvalidaException("La edad no puede ser negativa");
    
    if (edad > 150)
        throw new EdadInvalidaException("La edad no puede ser mayor a 150 años");
    
    Console.WriteLine($"Edad válida: {edad} años");
}

int[] edades = { 25, -5, 200, 45 };

foreach (int edad in edades)
{
    try
    {
        ValidarEdad(edad);
    }
    catch (EdadInvalidaException ex)
    {
        Console.WriteLine($"Error con edad {edad}: {ex.Message}");
    }
}

// Using statement (manejo automático de recursos)
Console.WriteLine("\n5. Manejo de recursos con using:");

try
{
    // Simulamos crear un archivo temporal
    using (var writer = new StringWriter())
    {
        writer.WriteLine("Línea 1");
        writer.WriteLine("Línea 2");
        writer.WriteLine("Línea 3");
        
        Console.WriteLine($"Contenido del archivo:\n{writer.ToString()}");
        
        // writer.Dispose() se llama automáticamente al salir del bloque using
    }
    Console.WriteLine("Archivo procesado correctamente");
}
catch (Exception ex)
{
    Console.WriteLine($"Error al trabajar con el archivo: {ex.Message}");
}

Console.WriteLine("\n=== CONSEJOS PARA MANEJO DE EXCEPCIONES ===");
Console.WriteLine("1. Siempre captura excepciones específicas antes que las generales");
Console.WriteLine("2. Usa 'using' para recursos que implementan IDisposable");
Console.WriteLine("3. No captures excepciones que no puedes manejar adecuadamente");
Console.WriteLine("4. Proporciona mensajes de error útiles para el usuario");
```

    === MANEJO DE EXCEPCIONES ===
    1. División por cero:
    Error: No se puede dividir por cero. Attempted to divide by zero.
    
    2. Conversión de string a número:
    '123' convertido a: 123
    Error: 'abc' no tiene un formato válido. The input string 'abc' was not in a correct format.
    Error: '45.67' no tiene un formato válido. The input string '45.67' was not in a correct format.
    '' convertido a: 0
    
    3. Acceso a array con finally:
    Accediendo al índice 2: 3
    Error: Índice fuera de rango. Index was outside the bounds of the array.
    Bloque finally: Esto siempre se ejecuta
    
    4. Excepciones personalizadas:
    Edad válida: 25 años
    Error con edad -5: La edad no puede ser negativa
    Error con edad 200: La edad no puede ser mayor a 150 años
    Edad válida: 45 años
    
    5. Manejo de recursos con using:
    Contenido del archivo:
    Línea 1
    Línea 2
    Línea 3
    
    Archivo procesado correctamente
    
    === CONSEJOS PARA MANEJO DE EXCEPCIONES ===
    1. Siempre captura excepciones específicas antes que las generales
    2. Usa 'using' para recursos que implementan IDisposable
    3. No captures excepciones que no puedes manejar adecuadamente
    4. Proporciona mensajes de error útiles para el usuario
    

## 14. Programación Asíncrona (async/await)

La programación asíncrona permite ejecutar operaciones largas sin bloquear el hilo principal.


```C#
using System;
using System.Threading.Tasks;
using System.Threading;
using System.Collections.Generic;
using System.Linq;

Console.WriteLine("=== PROGRAMACIÓN ASÍNCRONA ===");

// Método asíncrono básico
async Task<string> ObtenerDatosAsync(string fuente, int delay)
{
    Console.WriteLine($"Iniciando carga de {fuente}...");
    
    // Simular una operación asíncrona (como una llamada HTTP)
    await Task.Delay(delay);
    
    Console.WriteLine($"Datos de {fuente} cargados");
    return $"Datos desde {fuente}";
}

// Método que no retorna valor
async Task ProcesarDatosAsync(string datos)
{
    Console.WriteLine($"Procesando: {datos}");
    await Task.Delay(500);
    Console.WriteLine($"Procesamiento completado para: {datos}");
}

Console.WriteLine("1. Operación asíncrona básica:");
var datos = await ObtenerDatosAsync("Servidor A", 1000);
Console.WriteLine($"Recibido: {datos}\n");

Console.WriteLine("2. Múltiples operaciones asíncronas en paralelo:");
var tarea1 = ObtenerDatosAsync("Servidor B", 800);
var tarea2 = ObtenerDatosAsync("Servidor C", 1200);
var tarea3 = ObtenerDatosAsync("Servidor D", 600);

// Esperar a que todas las tareas terminen
var resultados = await Task.WhenAll(tarea1, tarea2, tarea3);

Console.WriteLine("Todos los datos recibidos:");
foreach (var resultado in resultados)
{
    Console.WriteLine($"- {resultado}");
}

Console.WriteLine("\n3. Procesar datos de manera asíncrona:");
var tareasProcesamiento = resultados.Select(resultado => ProcesarDatosAsync(resultado));
await Task.WhenAll(tareasProcesamiento);

Console.WriteLine("\n4. Usar Task.WhenAny (primera tarea en completarse):");
var tareaRapida1 = ObtenerDatosAsync("Servidor Rápido 1", 300);
var tareaRapida2 = ObtenerDatosAsync("Servidor Rápido 2", 500);
var tareaRapida3 = ObtenerDatosAsync("Servidor Rápido 3", 200);

var tareaCompletada = await Task.WhenAny(tareaRapida1, tareaRapida2, tareaRapida3);
var resultadoRapido = await tareaCompletada;
Console.WriteLine($"Primera respuesta: {resultadoRapido}");

Console.WriteLine("\n5. Manejo de excepciones en código asíncrono:");

async Task<string> OperacionConErrorAsync()
{
    await Task.Delay(500);
    throw new InvalidOperationException("Algo salió mal en la operación asíncrona");
}

try
{
    await OperacionConErrorAsync();
}
catch (InvalidOperationException ex)
{
    Console.WriteLine($"Error capturado: {ex.Message}");
}

Console.WriteLine("\n6. CancellationToken (cancelación de operaciones):");

async Task<string> OperacionCancelableAsync(CancellationToken cancellationToken)
{
    for (int i = 1; i <= 10; i++)
    {
        // Verificar si se solicitó cancelación
        cancellationToken.ThrowIfCancellationRequested();
        
        Console.WriteLine($"Paso {i} de 10");
        await Task.Delay(200, cancellationToken);
    }
    return "Operación completada";
}

using var cts = new CancellationTokenSource();

// Cancelar después de 1 segundo
cts.CancelAfter(1000);

try
{
    var resultado = await OperacionCancelableAsync(cts.Token);
    Console.WriteLine(resultado);
}
catch (OperationCanceledException)
{
    Console.WriteLine("Operación cancelada por el usuario");
}

Console.WriteLine("\n=== CONSEJOS PARA PROGRAMACIÓN ASÍNCRONA ===");
Console.WriteLine("1. Usa 'async/await' en lugar de .Result o .Wait()");
Console.WriteLine("2. No uses 'async void' excepto para event handlers");
Console.WriteLine("3. Usa 'ConfigureAwait(false)' en librerías");
Console.WriteLine("4. Siempre maneja excepciones en métodos async");
Console.WriteLine("5. Considera usar CancellationToken para operaciones largas");
```

    
    (92,11): error CS1002: Se esperaba ;
    
    



## 15. Generics (Genéricos)

Los genéricos permiten crear código reutilizable que funciona con diferentes tipos.


```C#
using System;
using System.Collections.Generic;
using System.Linq;

Console.WriteLine("=== GENÉRICOS (GENERICS) ===");

// Clase genérica básica
public class Caja<T>
{
    private T contenido;
    
    public void Guardar(T item)
    {
        contenido = item;
        Console.WriteLine($"Guardado: {item} (Tipo: {typeof(T).Name})");
    }
    
    public T Obtener()
    {
        return contenido;
    }
    
    public bool EstaVacia()
    {
        return contenido == null || contenido.Equals(default(T));
    }
    
    public override string ToString()
    {
        return $"Caja<{typeof(T).Name}>: {contenido}";
    }
}

Console.WriteLine("1. Usando clases genéricas:");
var cajaTexto = new Caja<string>();
cajaTexto.Guardar("Hola Mundo");
Console.WriteLine($"Contenido: {cajaTexto.Obtener()}");
Console.WriteLine($"Está vacía: {cajaTexto.EstaVacia()}");

var cajaNumero = new Caja<int>();
cajaNumero.Guardar(42);
Console.WriteLine($"Contenido: {cajaNumero.Obtener()}");
Console.WriteLine($"Está vacía: {cajaNumero.EstaVacia()}");

Console.WriteLine("\n2. Métodos genéricos:");

// Método genérico
T Intercambiar<T>(ref T a, ref T b)
{
    T temp = a;
    a = b;
    b = temp;
    return temp;
}

string x = "Primero";
string y = "Segundo";
Console.WriteLine($"Antes: x={x}, y={y}");
Intercambiar(ref x, ref y);
Console.WriteLine($"Después: x={x}, y={y}");

Console.WriteLine("\n3. Restricciones genéricas (Generic constraints):");

// Restricción: T debe implementar IComparable
T EncontrarMayor<T>(T a, T b) where T : IComparable<T>
{
    return a.CompareTo(b) > 0 ? a : b;
}

Console.WriteLine($"Mayor entre 10 y 5: {EncontrarMayor(10, 5)}");
Console.WriteLine($"Mayor entre 'Z' y 'A': {EncontrarMayor('Z', 'A')}");
Console.WriteLine($"Mayor entre \"xyz\" y \"abc\": {EncontrarMayor("xyz", "abc")}");

// Clase con múltiples restricciones
public class Repositorio<T> where T : class, new()
{
    private List<T> items = new List<T>();
    
    public void Agregar(T item)
    {
        items.Add(item);
    }
    
    public T CrearNuevo()
    {
        return new T(); // Solo posible por la restricción 'new()'
    }
    
    public int Cantidad => items.Count;
    
    public IEnumerable<T> ObtenerTodos()
    {
        return items;
    }
}

public class Producto
{
    public string Nombre { get; set; } = "Producto por defecto";
    public decimal Precio { get; set; } = 0m;
    
    public override string ToString()
    {
        return $"{Nombre}: ${Precio}";
    }
}

Console.WriteLine("\n4. Repositorio genérico con restricciones:");
var repositorioProductos = new Repositorio<Producto>();

repositorioProductos.Agregar(new Producto { Nombre = "Laptop", Precio = 999.99m });
repositorioProductos.Agregar(new Producto { Nombre = "Mouse", Precio = 25.50m });

var nuevoProducto = repositorioProductos.CrearNuevo();
Console.WriteLine($"Producto creado automáticamente: {nuevoProducto}");

Console.WriteLine($"Productos en repositorio ({repositorioProductos.Cantidad}):");
foreach (var producto in repositorioProductos.ObtenerTodos())
{
    Console.WriteLine($"- {producto}");
}

Console.WriteLine("\n5. Covarianza y Contravarianza:");

// Covarianza (out) - permite usar un tipo más derivado
IEnumerable<string> textos = new List<string> { "uno", "dos", "tres" };
IEnumerable<object> objetos = textos; // Covarianza

Console.WriteLine("Covarianza - IEnumerable<string> asignado a IEnumerable<object>:");
foreach (var obj in objetos)
{
    Console.WriteLine($"- {obj}");
}

// Ejemplo de método genérico con múltiples tipos
TResult Procesar<TInput, TResult>(TInput input, Func<TInput, TResult> procesador)
{
    Console.WriteLine($"Procesando {input} (tipo: {typeof(TInput).Name})");
    return procesador(input);
}

Console.WriteLine("\n6. Método genérico con múltiples tipos:");
var resultado1 = Procesar("123", int.Parse);
Console.WriteLine($"Resultado: {resultado1} (tipo: {resultado1.GetType().Name})");

var resultado2 = Procesar(42, x => x.ToString());
Console.WriteLine($"Resultado: {resultado2} (tipo: {resultado2.GetType().Name})");

Console.WriteLine("\n=== BENEFICIOS DE LOS GENÉRICOS ===");
Console.WriteLine("1. Reutilización de código");
Console.WriteLine("2. Seguridad de tipos en tiempo de compilación");
Console.WriteLine("3. Mejor rendimiento (sin boxing/unboxing)");
Console.WriteLine("4. Claridad en el código");
```

    === GENÉRICOS (GENERICS) ===
    1. Usando clases genéricas:
    Guardado: Hola Mundo (Tipo: String)
    Contenido: Hola Mundo
    Está vacía: False
    Guardado: 42 (Tipo: Int32)
    Contenido: 42
    Está vacía: False
    
    2. Métodos genéricos:
    Antes: x=Primero, y=Segundo
    Después: x=Segundo, y=Primero
    
    3. Restricciones genéricas (Generic constraints):
    Mayor entre 10 y 5: 10
    Mayor entre 'Z' y 'A': Z
    Mayor entre "xyz" y "abc": xyz
    
    4. Repositorio genérico con restricciones:
    Producto creado automáticamente: Producto por defecto: $0
    Productos en repositorio (2):
    - Laptop: $999.99
    - Mouse: $25.50
    
    5. Covarianza y Contravarianza:
    Covarianza - IEnumerable<string> asignado a IEnumerable<object>:
    - uno
    - dos
    - tres
    
    6. Método genérico con múltiples tipos:
    Procesando 123 (tipo: String)
    Resultado: 123 (tipo: Int32)
    Procesando 42 (tipo: Int32)
    Resultado: 42 (tipo: String)
    
    === BENEFICIOS DE LOS GENÉRICOS ===
    1. Reutilización de código
    2. Seguridad de tipos en tiempo de compilación
    3. Mejor rendimiento (sin boxing/unboxing)
    4. Claridad en el código
    

## 16. Delegates y Events

Los delegates son punteros a métodos, y los events permiten notificaciones basadas en eventos.


```C#
using System;

Console.WriteLine("=== DELEGATES Y EVENTS ===");

// Definir un delegate
public delegate void MiDelegate(string mensaje);
public delegate int OperacionMatematica(int a, int b);

// Métodos que coinciden con la firma del delegate
void MostrarMensaje(string mensaje)
{
    Console.WriteLine($"Mensaje: {mensaje}");
}

void MostrarMensajeEnMayuscula(string mensaje)
{
    Console.WriteLine($"MENSAJE: {mensaje.ToUpper()}");
}

int Sumar(int a, int b) => a + b;
int Multiplicar(int a, int b) => a * b;
int Restar(int a, int b) => a - b;

Console.WriteLine("1. Delegates básicos:");

// Asignar métodos a delegates
MiDelegate delegateMensaje = MostrarMensaje;
delegateMensaje("Hola desde delegate");

// Cambiar el método asignado
delegateMensaje = MostrarMensajeEnMayuscula;
delegateMensaje("Hola desde delegate");

Console.WriteLine("\n2. Multicast delegates (múltiples métodos):");

// Combinar múltiples métodos
MiDelegate multicast = MostrarMensaje;
multicast += MostrarMensajeEnMayuscula;

Console.WriteLine("Ejecutando multicast delegate:");
multicast("Mensaje multicast");

Console.WriteLine("\n3. Delegates con valores de retorno:");

OperacionMatematica operacion = Sumar;
Console.WriteLine($"5 + 3 = {operacion(5, 3)}");

operacion = Multiplicar;
Console.WriteLine($"5 * 3 = {operacion(5, 3)}");

// Delegate con múltiples métodos (solo retorna el último resultado)
OperacionMatematica operacionMultiple = Sumar;
operacionMultiple += Restar;
operacionMultiple += Multiplicar;

Console.WriteLine($"Multicast con retorno (solo último resultado): {operacionMultiple(10, 2)}");

Console.WriteLine("\n4. Delegates incorporados (Func, Action, Predicate):");

// Action - delegate sin valor de retorno
Action<string> accion = mensaje => Console.WriteLine($"Action: {mensaje}");
accion("Usando Action");

// Func - delegate con valor de retorno
Func<int, int, int> funcionSuma = (a, b) => a + b;
Console.WriteLine($"Func result: {funcionSuma(7, 3)}");

// Predicate - delegate que retorna bool
Predicate<int> esPar = numero => numero % 2 == 0;
Console.WriteLine($"¿8 es par?: {esPar(8)}");
Console.WriteLine($"¿7 es par?: {esPar(7)}");

Console.WriteLine("\n5. Events (Eventos):");

// Clase que publica eventos
public class Contador
{
    private int valor = 0;
    
    // Definir el evento
    public event Action<int> CambioValor;
    public event Action LimiteAlcanzado;
    
    public int Valor 
    { 
        get => valor;
        set
        {
            valor = value;
            CambioValor?.Invoke(valor); // Disparar evento
            
            if (valor >= 10)
                LimiteAlcanzado?.Invoke();
        }
    }
    
    public void Incrementar()
    {
        Valor++;
    }
}

var contador = new Contador();

// Suscribirse a eventos
contador.CambioValor += valor => Console.WriteLine($"Contador cambió a: {valor}");
contador.LimiteAlcanzado += () => Console.WriteLine("¡LÍMITE ALCANZADO!");

// Suscriptor adicional
contador.CambioValor += valor => {
    if (valor % 5 == 0 && valor > 0)
        Console.WriteLine($"  → Múltiplo de 5 detectado: {valor}");
};

Console.WriteLine("Incrementando contador:");
for (int i = 1; i <= 12; i++)
{
    contador.Incrementar();
}

Console.WriteLine("\n6. Event con EventArgs personalizado:");

public class TemperaturaEventArgs : EventArgs
{
    public double Temperatura { get; }
    public string Unidad { get; }
    
    public TemperaturaEventArgs(double temperatura, string unidad = "°C")
    {
        Temperatura = temperatura;
        Unidad = unidad;
    }
}

public class Termometro
{
    public event EventHandler<TemperaturaEventArgs> CambioTemperatura;
    
    private double temperatura;
    
    public double Temperatura
    {
        get => temperatura;
        set
        {
            temperatura = value;
            OnCambioTemperatura(new TemperaturaEventArgs(value));
        }
    }
    
    protected virtual void OnCambioTemperatura(TemperaturaEventArgs e)
    {
        CambioTemperatura?.Invoke(this, e);
    }
}

var termometro = new Termometro();

termometro.CambioTemperatura += (sender, e) => 
{
    Console.WriteLine($"Temperatura: {e.Temperatura}{e.Unidad}");
    
    if (e.Temperatura > 30)
        Console.WriteLine("  ¡Hace calor!");
    else if (e.Temperatura < 10)
        Console.WriteLine("  ¡Hace frío!");
};

Console.WriteLine("Midiendo temperatura:");
termometro.Temperatura = 25;
termometro.Temperatura = 35;
termometro.Temperatura = 5;

Console.WriteLine("\n=== DIFERENCIAS CLAVE ===");
Console.WriteLine("• Delegate: Puntero a método(s), puede ser invocado directamente");
Console.WriteLine("• Event: Encapsula delegate, solo la clase que lo declara puede dispararlo");
Console.WriteLine("• Action: Delegate sin valor de retorno");
Console.WriteLine("• Func: Delegate con valor de retorno");
Console.WriteLine("• Predicate: Delegate que retorna bool");
```

    === DELEGATES Y EVENTS ===
    1. Delegates básicos:
    Mensaje: Hola desde delegate
    MENSAJE: HOLA DESDE DELEGATE
    
    2. Multicast delegates (múltiples métodos):
    Ejecutando multicast delegate:
    Mensaje: Mensaje multicast
    MENSAJE: MENSAJE MULTICAST
    
    3. Delegates con valores de retorno:
    5 + 3 = 8
    5 * 3 = 15
    Multicast con retorno (solo último resultado): 20
    
    4. Delegates incorporados (Func, Action, Predicate):
    Action: Usando Action
    Func result: 10
    ¿8 es par?: True
    ¿7 es par?: False
    
    5. Events (Eventos):
    Incrementando contador:
    Contador cambió a: 1
    Contador cambió a: 2
    Contador cambió a: 3
    Contador cambió a: 4
    Contador cambió a: 5
      → Múltiplo de 5 detectado: 5
    Contador cambió a: 6
    Contador cambió a: 7
    Contador cambió a: 8
    Contador cambió a: 9
    Contador cambió a: 10
      → Múltiplo de 5 detectado: 10
    ¡LÍMITE ALCANZADO!
    Contador cambió a: 11
    ¡LÍMITE ALCANZADO!
    Contador cambió a: 12
    ¡LÍMITE ALCANZADO!
    
    6. Event con EventArgs personalizado:
    Midiendo temperatura:
    Temperatura: 25°C
    Temperatura: 35°C
      ¡Hace calor!
    Temperatura: 5°C
      ¡Hace frío!
    
    === DIFERENCIAS CLAVE ===
    • Delegate: Puntero a método(s), puede ser invocado directamente
    • Event: Encapsula delegate, solo la clase que lo declara puede dispararlo
    • Action: Delegate sin valor de retorno
    • Func: Delegate con valor de retorno
    • Predicate: Delegate que retorna bool
    

## 17. Extensiones y Características Modernas

Características modernas de C# que mejoran la productividad del desarrollador.


```C#
using System;
using System.Collections.Generic;
using System.Linq;

Console.WriteLine("=== MÉTODOS DE EXTENSIÓN ===");

// Métodos de extensión
public static class StringExtensions
{
    public static string Repetir(this string texto, int veces)
    {
        return string.Join("", Enumerable.Repeat(texto, veces));
    }
    
    public static bool EsPalindromo(this string texto)
    {
        var limpio = texto.ToLower().Replace(" ", "");
        return limpio == new string(limpio.Reverse().ToArray());
    }
    
    public static int ContarPalabras(this string texto)
    {
        return texto.Split(' ', StringSplitOptions.RemoveEmptyEntries).Length;
    }
}

public static class NumberExtensions
{
    public static bool EsPrimo(this int numero)
    {
        if (numero < 2) return false;
        for (int i = 2; i <= Math.Sqrt(numero); i++)
        {
            if (numero % i == 0) return false;
        }
        return true;
    }
    
    public static string ToRomano(this int numero)
    {
        if (numero <= 0 || numero > 3999) return "Fuera de rango (1-3999)";
        
        var valores = new[] { 1000, 900, 500, 400, 100, 90, 50, 40, 10, 9, 5, 4, 1 };
        var simbolos = new[] { "M", "CM", "D", "CD", "C", "XC", "L", "XL", "X", "IX", "V", "IV", "I" };
        
        var resultado = "";
        for (int i = 0; i < valores.Length; i++)
        {
            while (numero >= valores[i])
            {
                resultado += simbolos[i];
                numero -= valores[i];
            }
        }
        return resultado;
    }
}

Console.WriteLine("1. Usando métodos de extensión:");
string texto = "Hola";
Console.WriteLine($"'{texto}' repetido 3 veces: {texto.Repetir(3)}");

string palindromo = "anilina";
Console.WriteLine($"'{palindromo}' es palíndromo: {palindromo.EsPalindromo()}");

string frase = "Esta es una frase de ejemplo";
Console.WriteLine($"'{frase}' tiene {frase.ContarPalabras()} palabras");

int numero = 17;
Console.WriteLine($"{numero} es primo: {numero.EsPrimo()}");
Console.WriteLine($"{numero} en romano: {numero.ToRomano()}");

Console.WriteLine("\n=== CARACTERÍSTICAS MODERNAS DE C# ===");

Console.WriteLine("\n2. Records (C# 9.0+):");

// Records - tipos inmutables con sintaxis concisa
public record PersonaRecord(string Nombre, int Edad, string Email);

// Record con propiedades adicionales
public record EstudianteRecord(string Nombre, int Edad, string Email, string Carrera)
{
    public double Promedio { get; init; } // Propiedad init-only
    
    public string GetStatus() => Promedio >= 7.0 ? "Aprobado" : "Reprobado";
}

var persona = new PersonaRecord("Juan", 25, "juan@email.com");
var estudiante = new EstudianteRecord("Ana", 22, "ana@email.com", "Ingeniería") { Promedio = 8.5 };

Console.WriteLine($"Persona: {persona}");
Console.WriteLine($"Estudiante: {estudiante}");
Console.WriteLine($"Status del estudiante: {estudiante.GetStatus()}");

// Deconstrucción de records
var (nombre, edad, email) = persona;
Console.WriteLine($"Datos desestructurados: {nombre}, {edad} años, {email}");

// With expressions para crear copias modificadas
var personaModificada = persona with { Edad = 26 };
Console.WriteLine($"Persona modificada: {personaModificada}");

Console.WriteLine("\n3. Pattern Matching avanzado:");

// Switch expressions con patterns
object EvaluarObjeto(object obj) => obj switch
{
    null => "Es null",
    int n when n > 0 => $"Entero positivo: {n}",
    int n when n < 0 => $"Entero negativo: {n}",
    int => "Entero cero",
    string s when s.Length > 10 => $"String largo: {s[..10]}...",
    string s => $"String: {s}",
    PersonaRecord p => $"Es una PersonaRecord: {p.Nombre}",
    _ => $"Tipo desconocido: {obj.GetType().Name}"
};

var objetos = new object[] { null, 42, -10, 0, "Hola", "Este es un string muy largo", persona };

foreach (var obj in objetos)
{
    Console.WriteLine(EvaluarObjeto(obj));
}

Console.WriteLine("\n4. Null-conditional operators:");

PersonaRecord? personaNula = null;
PersonaRecord? personaValida = persona;

// Null-conditional operator (?.) y null-coalescing (??)
Console.WriteLine($"Nombre de persona nula: {personaNula?.Nombre ?? "N/A"}");
Console.WriteLine($"Nombre de persona válida: {personaValida?.Nombre ?? "N/A"}");

// Null-coalescing assignment (??=) - C# 8.0+
string? mensaje = null;
mensaje ??= "Mensaje por defecto";
Console.WriteLine($"Mensaje: {mensaje}");

Console.WriteLine("\n5. Tuplas:");

// Tuplas con nombres
(string Nombre, int Edad, bool EsAdulto) CrearPersona(string nombre, int edad)
{
    return (nombre, edad, edad >= 18);
}

var datosPersona = CrearPersona("Carlos", 17);
Console.WriteLine($"Datos: {datosPersona.Nombre}, {datosPersona.Edad} años, Adulto: {datosPersona.EsAdulto}");

// Deconstrucción de tuplas
var (nombreP, edadP, esAdultoP) = CrearPersona("María", 25);
Console.WriteLine($"Desestructurado: {nombreP}, {edadP} años, Adulto: {esAdultoP}");

Console.WriteLine("\n6. Local functions:");

void EjemploFuncionesLocales()
{
    // Función local
    int CalcularFactorial(int n)
    {
        if (n <= 1) return 1;
        return n * CalcularFactorial(n - 1);
    }
    
    // Función local async
    async Task<string> ProcesarAsync(string data)
    {
        await Task.Delay(100);
        return data.ToUpper();
    }
    
    Console.WriteLine($"Factorial de 5: {CalcularFactorial(5)}");
    
    var tarea = ProcesarAsync("datos importantes");
    Console.WriteLine($"Procesado: {tarea.Result}");
}

EjemploFuncionesLocales();

Console.WriteLine("\n7. Target-typed new expressions (C# 9.0+):");

// No necesita especificar el tipo después de 'new'
List<string> lista = new() { "elemento1", "elemento2" };
Dictionary<string, int> diccionario = new()
{
    ["clave1"] = 1,
    ["clave2"] = 2
};

Console.WriteLine($"Lista: {string.Join(", ", lista)}");
Console.WriteLine($"Diccionario: {string.Join(", ", diccionario.Select(kvp => $"{kvp.Key}={kvp.Value}"))}");

Console.WriteLine("\n=== BENEFICIOS DE LAS CARACTERÍSTICAS MODERNAS ===");
Console.WriteLine("• Records: Inmutabilidad y comparación por valor automática");
Console.WriteLine("• Pattern matching: Código más expresivo y legible");
Console.WriteLine("• Null operators: Manejo seguro de valores null");
Console.WriteLine("• Tuplas: Retorno de múltiples valores sin crear tipos específicos");
Console.WriteLine("• Local functions: Encapsulación de lógica específica");
Console.WriteLine("• Target-typed new: Menos código repetitivo");
```

    
    (10,26): error CS1109: Los métodos de extensión deben definirse en una clase estática de nivel superior; StringExtensions es una clase anidada
    
    (15,24): error CS1109: Los métodos de extensión deben definirse en una clase estática de nivel superior; StringExtensions es una clase anidada
    
    (21,23): error CS1109: Los métodos de extensión deben definirse en una clase estática de nivel superior; StringExtensions es una clase anidada
    
    (29,24): error CS1109: Los métodos de extensión deben definirse en una clase estática de nivel superior; NumberExtensions es una clase anidada
    
    (39,26): error CS1109: Los métodos de extensión deben definirse en una clase estática de nivel superior; NumberExtensions es una clase anidada
    
    (61,56): error CS1061: "string" no contiene una definición para "Repetir" ni un método de extensión accesible "Repetir" que acepte un primer argumento del tipo "string" (¿falta alguna directiva using o una referencia de ensamblado?)
    
    (64,63): error CS1061: "string" no contiene una definición para "EsPalindromo" ni un método de extensión accesible "EsPalindromo" que acepte un primer argumento del tipo "string" (¿falta alguna directiva using o una referencia de ensamblado?)
    
    (67,44): error CS1061: "string" no contiene una definición para "ContarPalabras" ni un método de extensión accesible "ContarPalabras" que acepte un primer argumento del tipo "string" (¿falta alguna directiva using o una referencia de ensamblado?)
    
    (70,48): error CS1061: "int" no contiene una definición para "EsPrimo" ni un método de extensión accesible "EsPrimo" que acepte un primer argumento del tipo "int" (¿falta alguna directiva using o una referencia de ensamblado?)
    
    (71,49): error CS1061: "int" no contiene una definición para "ToRomano" ni un método de extensión accesible "ToRomano" que acepte un primer argumento del tipo "int" (¿falta alguna directiva using o una referencia de ensamblado?)
    
    



## 18. Conclusión

Esta documentación ha cubierto los aspectos fundamentales y avanzados de C#.

## Resumen de Conceptos Cubiertos

### Fundamentos
1. **Información del Sistema .NET** - Verificación del entorno
2. **Variables y Tipos de Datos** - int, string, bool, var, nullable types
3. **Constantes y Readonly** - const, readonly, enumeraciones
4. **Operadores** - Aritméticos, comparación, lógicos, asignación
5. **Estructuras de Control** - if/else, switch expressions, operadores ternarios

### Programación Estructurada
6. **Métodos** - Parámetros opcionales, params, expresiones lambda
7. **Arrays y Colecciones** - Arrays, List<T>, Dictionary<K,V>
8. **LINQ** - Consultas integradas, métodos de extensión
9. **Bucles** - for, while, do-while, foreach, control de flujo

### Programación Orientada a Objetos
10. **Clases y Objetos** - Constructores, propiedades, métodos estáticos
11. **Herencia y Polimorfismo** - Clases base, virtual, override, abstract
12. **Interfaces** - Contratos, implementación múltiple

### Características Avanzadas
13. **Manejo de Excepciones** - try-catch-finally, excepciones personalizadas
14. **Programación Asíncrona** - async/await, Task, CancellationToken
15. **Genéricos** - Tipos genéricos, restricciones, covarianza
16. **Delegates y Events** - Punteros a métodos, eventos, Action, Func
17. **Características Modernas** - Records, pattern matching, tuplas, null operators

### Próximos Pasos Recomendados

Para continuar aprendiendo C#, considera estos temas adicionales:

- **Entity Framework Core** - ORM para bases de datos
- **ASP.NET Core** - Desarrollo web y APIs
- **Blazor** - Aplicaciones web con C#
- **MAUI** - Aplicaciones multiplataforma
- **Dependency Injection** - Inyección de dependencias
- **Testing** - Unit testing, integration testing
- **Performance** - Optimización y profiling
- **Design Patterns** - Patrones de diseño en C#

### Recursos Adicionales

- [Documentación oficial de Microsoft](https://docs.microsoft.com/dotnet/csharp/)
- [.NET API Browser](https://docs.microsoft.com/dotnet/api/)
- [C# Language Specification](https://docs.microsoft.com/dotnet/csharp/language-reference/language-specification/)
- [.NET Foundation](https://dotnetfoundation.org/)

---


