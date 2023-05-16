En el siguiente ejemplo se muestra el manejo de 3 parámetros de entrada de CLI, de un hipotético programa de consola que crea un archivo:
* **archivo-salida**  Que representa el path de un archivo de salida a crear. Tipo **Option** Obligatorio
* **tamano** Que representa el tamaño del archivo a crear. Tipo **Option** Obligatorio
* **notificar** Que representa un **Flag** que indica si se debe notificar cuando el archivo se crea. Al ser un **Flag** es opcional por naturaleza, ya que si se incluye en la línea de parámetro su property relacionada (siempre boolean) se colocará en valor true.


```csharp
using CommandParser;
using CommandParser.Attributtes.Keywords;
using CommandParser.Exceptions;
using System;

namespace Ejemplo_1
{

    //Clase que Modela los parametros esperados
    public class Parameters
    {
        [Option("archivo-salida", 'a', true, HelpText = "Nombre del archivo a crear.")]
        public string ArchivoSalida { get; set; }

        [Option("tamano", 't', true, HelpText = "Tamaño del archivo en bytes.")]
        public int Tamano { get; set; }

        [Flag("notificar", 'n', HelpText = "Indica si se debe notificar por mail el resultado del proceso.")]
        public bool NotificarPorMail { get; set; }
    }


    internal class Program
    {
        //Se puede invocar como:
        //  \>Ejemplo_1.exe --archivo-salida "C:\Temp\archivo1.txt" --tamano 120 --notificar
        // o bien reemplazar el nombre largo de los parametros por los cortos
        //  \>Ejemplo_1.exe -a "C:\Temp\archivo1.txt" -t 120 --notificar
        static void Main(string[] args)
        {
            try
            {
                Parameters parametros = CommandLine.Parse<Parameters>(args);
                Console.WriteLine($"Archivo de Salida: {parametros.ArchivoSalida}");
                Console.WriteLine($"Tamano: {parametros.Tamano}");
                Console.WriteLine($"Notificar: {parametros.NotificarPorMail}");
                Console.WriteLine("Fin OK!!");
            }
            catch (CommandParserBaseException ex)
            {
                Console.WriteLine($"ERROR: {ex.Message}");
            }
            Console.ReadKey();
        }
    }
}
```
Cualquiera de las siguientes invocaciones es válida para invocar al programa por línea de comando:
```
\>Ejemplo_1.exe --archivo-salida "C:\Temp\archivo1.txt" --tamano 120 --notificar
\>Ejemplo_1.exe -a "C:\Temp\archivo1.txt" -t 120 --notificar
\>Ejemplo_1.exe -n  --tamano 120 -a "C:\Temp\archivo1.txt"
etc...
```
En la primera forma, se mencionan los parámetros por su nombre largo. En la segunda se utiliza el nombre corto en las options. En la tercera, se altera también el orden del llamado. Como se observa, la invocación se puede hacer de muchas maneras, siempre y cuando se respete el tipos de las properties asociados a los parámetros, su obligatoriedad y el nombre asginado (el corto o el largo) en la clase Parameters.
En todos estos caso, el resultado del programa será:
```
Archivo de Salida: C:\Temp\archivo1.txt
Tamano: 120
Notificar: True
Fin OK!!
```

## Ejemplo de invocaciones erróneas

Si por el contrario, la invocación es incorrecta, el programa mostrará una descripción del problema encontrado, por ejemplo:
```
\>-n  -tamano 120 -a "C:\Temp\archivo1.txt"
```
En donde se utilizó el nombre largo del parámetro "tamano" pero solo se le incluyó guion simple adelante (los nombres largos son antecedidos por doble guión). En este caso, el programa devolverá:
```
ERROR: Parámetro desconocido: "-tamano"
```

Si en cambio no se respeta el tipo de dato declarado en la property correspondiente de una option:
```
\>-n  --tamano hola -a "C:\Temp\archivo1.txt"
```
Se obtendrá la siguiente salida de error:
```
ERROR: El parametro "--tamano" no acepta el valor "hola" como valor entero válido. Verifique que el valor sea numérico y esté dentro del rango correspondiente
```

Otro error común es olvidar un parámetro obligatorio, en este caso podría ser:
```
\>-n  --tamano 120 
```
La salida de error será:
```
ERROR: No se encontró definición para el parámetro requerido: "--archivo-salida / -a"
```
