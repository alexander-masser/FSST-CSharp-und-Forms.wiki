# Projekt Grad
`27.01.2024`

In dieser Einheit musste ein Programm mit folgenden Vorraussetzungen programmiert werden:
- Eine ganze Zahl soll von der Kommandozeile eingelesen werden
- Die Zahl soll in Fahrenheit konvertiert und ausgegeben werden

## Program.cs
```cs
namespace Projekt_Grad
{
    internal class Program
    {
        static void Main(string[] args)
        {
            uint celsius;
            double fahrenheit;

            Console.Write("Celsius eingeben: ");
            try
            {
                celsius = Convert.ToUInt32(Console.ReadLine());
                fahrenheit = celsius * 9.0 / 5 + 32;
                Console.WriteLine(fahrenheit + "°F");
            }
            catch (Exception ex)
            {
                Console.WriteLine(ex.Message);
                return;
            }

        }
    }
}
```

## Erklärung
Zuerst deklarieren wir die benötigten Datentypen.
```cs
uint celsius;
double fahrenheit;
```

Daraufhin versuchen wir (`try`) den Input von Nutzer in einen Int32 Datentypen zu convertieren. Wenn dies gelingt, werden die celsius umkonvertiert und in die Variable `fahrenheit` gespeichert. Daraufhin wird sie ausgegeben.

```cs
try
{
    celsius = Convert.ToUInt32(Console.ReadLine());
    fahrenheit = celsius * 9.0 / 5 + 32;
    Console.WriteLine(fahrenheit + "°F");
}
```

Falls ein Fehler auftreten sollte, wie z.B. Eingabe eines Textes anstatt einer Zahl, wird der `catch` Block aufgerufen und das Programm wird beendet.

```cs
catch (Exception ex)
{
    Console.WriteLine(ex.Message);
    return;
}
```

