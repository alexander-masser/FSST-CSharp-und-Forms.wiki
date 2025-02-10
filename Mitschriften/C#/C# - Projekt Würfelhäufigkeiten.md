# Projekt Würfelhäufigkeiten

`27.01.2025 - 03.02.2025`

In dieser Einheit wurde ein Programm mit folgenden Vorraussetzungen programmiert:
- Anzahl der Würfe einlesen und speichern
- Anzahl der Häufigkeiten der einzelnen Zahlen ausgeben

## Program.cs
```cs
using System;

namespace Projekt_Würfelhäufigkeiten
{
    internal class Program
    {
        static void Main(string[] args)
        {
            Random random = new Random();

            Console.Write("Anzahl der Wuerfe eingeben: ");
            int amount = Convert.ToInt32(Console.ReadLine());

            int[] numbers = new int[amount];
            int[] occurrences = new int[6];

            for (int i = 0; i < numbers.Length; i++)
            {
                numbers[i] = random.Next(1, 7);
                Console.WriteLine("Number " + i + ": " + numbers[i]);

                occurrences[numbers[i] - 1]++;
            }

            Console.WriteLine();
            for (int i = 0; i < occurrences.Length; i++)
            {
                Console.WriteLine("Nummer " + (i + 1) + " ist " + occurrences[i] + " mal vorgekommen.");
            }
        }
    }
}


```

## Erklärung

Zuerst instanzieren wir ein Objekt der Klasse Random damit wir Zufallszahlen genieren können.

```cs
Random random = new Random();
```

Daraufhin fordern wir den Nutzer auf, die gewünschte Wurfanzahl einzugeben.

```cs
Console.Write("Anzahl der Wuerfe eingeben: ");
int amount = Convert.ToInt32(Console.ReadLine());
```

Wir erstellen nun zwei Arrays; 
- `int[] numbers` speichert die gewürfelten Werte. Die Anzahl der möglichen Werte hängt von der `amount` Variable ab.
- `int[] occurences` speichert wie oft ein gewisser Wert vorkommt. Dieses Array kann 6 verschiedene Zahlen speichern.

```cs
int[] numbers = new int[amount];
int[] occurrences = new int[6];
```

Nun werden wir durch jede Stelle im `numbers` Array durchgehen und eine zufällige Zahl zuweisen. Im `occurences` Array wird dann die Zahl die an dieser Stelle im Array `numbers[i]` als Index verwendet. An dieser Stelle wird die Zahl inkrementiert, um einen Counter zu simulieren.

```cs
for (int i = 0; i < numbers.Length; i++)
{
    numbers[i] = random.Next(1, 7);
    Console.WriteLine("Number " + i + ": " + numbers[i]);

    occurrences[numbers[i] - 1]++;
}
```

Am Ende wird durch das ``occurences`` Array durch iteriert und die Werte ausgegeben.

```cs
Console.WriteLine();
for (int i = 0; i < occurrences.Length; i++)
{
    Console.WriteLine("Nummer " + (i + 1) + " ist " + occurrences[i] + " mal vorgekommen.");
}
```