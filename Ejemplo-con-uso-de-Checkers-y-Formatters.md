```csharp
using CommandParser;
using CommandParser.Exceptions;
using System;
using System.Reflection;
using System.Text;

namespace Ejemplo_NF_4_8
{
    internal class Program
    {
        static void Main(string[] args)
        {
            try
            {
                Parameters parameters = CommandLine.Parse<Parameters>(args);
                Console.WriteLine(ListProperties(parameters));
                Console.WriteLine("Fin OK!!");
            }
            catch (RequiredParameterNotFoundException ex)
            {
                Console.WriteLine($"ERROR: {ex.Message}");
            }
            catch (CommandParserException ex)
            {
                Console.WriteLine($"ERROR al interpretar la linea de comando: {ex.Message}");
            }
            catch (Exception ex)
            {
                Console.WriteLine($"ERROR: {ex.Message}");
            }

            Console.ReadKey();
        }


        public static string ListProperties(object instancia)
        {
            StringBuilder sb = new StringBuilder();

            foreach (PropertyInfo property in instancia.GetType().GetProperties())
            {
                sb.AppendLine($"{property.Name} : {property.GetValue(instancia)}");
            }
            return sb.ToString();
        }
    }
}
```


```csharp
using CommandParser.Attributes.Formatter;
using CommandParser.Attributes.Validation;
using CommandParser.Attributtes.Keywords;
using System;

namespace Ejemplo_NF_4_8
{
    public class Parameters
    {
        [FileExists]
        [Option("inputfile", 'i', true, HelpText = "Archivo de entrada a ser procesado.")]
        public string InputFile { get; set; }


        [DirectoryExists]
        [Option("outputfile", 'o', true, HelpText = "Archivo de salida resultante del procesamiento.")]
        public string OutputFile { get; set; }


        [DateTimeFormatter("yyyyMMdd")]
        [Option("fechaproceso", 'f', true, HelpText = "Fecha en la cual se realiza el procesamiento.")]
        public DateTime FechaProceso { get; set; }

        [Flag("notificarpormail", 'n', HelpText = "Indica si se debe notificar por mail el resultado del proceso.")]
        public bool NotificarPorMail { get; set; }

        [Option("reintentos", 'r', true, HelpText = "Fecha en la cual se realiza el procesamiento.")]
        public int Reintentos { get; set; }

    }
}
```