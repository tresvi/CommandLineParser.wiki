# Ejemplo básico
En el siguiente ejemplo se muestra el manejo de 3 parámetros de entrada de CLI, de un hipotético programa de consola que crea un archivo:
* **archivo-entrada**  Que representa el path de un archivo de entrada. Tipo **Option **Obligatorio
* **tamano** Que representa el tamaño del archivo a crear. Tipo **Option **Obligatorio
* **notificar** Que representa un **Flag **que indica si se debe notificar cuando el archivo se crea. Al ser un **Flag **es opcional por naturaleza, ya que si se incluye en la línea de parámetro su property relacionada (siempre boolean) se colocará en valor true.


```csharp
using CommandParser;
using CommandParser.Attributtes.Keywords;
using CommandParser.Exceptions;
using System;

namespace Ejemplo_1
{
    internal class Program
    {
        static void Main(string[] args)
        {
            try
            {
                Parameters parametros = CommandLine.Parse<Parameters>(args);
                Console.WriteLine($"Archivo de Entrada: {parametros.ArchivoEntrada}");
                Console.WriteLine($"Tamano: {parametros.Tamano}");
                Console.WriteLine($"Notificar: {parametros.NotificarPorMail}");
                Console.WriteLine("Fin OK!!");
            }
            catch (CommandParserException ex)
            {
                Console.WriteLine($"ERROR: {ex.Message}");
            }
            Console.ReadKey();
        }


        //Clase que Modela los parametros esperados
        public class Parameters
        {
            [Option("archivo-entrada", 'a', true, HelpText = "Nombre del archivo a crear.")]
            public string ArchivoEntrada { get; set; }


            [Option("tamano", 't', true, HelpText = "Tamaño del archivo en bytes.")]
            public int Tamano { get; set; }


            [Flag("notificar", 'n', HelpText = "Indica si se debe notificar por mail el resultado del proceso.")]
            public bool NotificarPorMail { get; set; }
        }
    }
}

