# C# Einführung

`27.01.2025`

Diese Einheit lag Fokus darauf, die Grundlagen von C# zu erlernen.

## Program.cs

```cs
namespace Einfuehrung
{
    internal class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Hello, World!");

            double zahl = 3.1415;
            bool janein = true;
            string text = "Programmieren ist ";
            text += "super!";
            Console.WriteLine(text);
            Console.WriteLine("Zahl: " + zahl);

            Console.Write("Text eingeben: ");
            text = Console.ReadLine();
            Console.WriteLine("Text: " + text);
            Console.Write("Zeichen eingeben: ");
            char zeichen = Console.ReadKey().KeyChar;
            Console.WriteLine("\nZeichen: " + zeichen);
            try
            {
                Console.Write("Zahl eingeben: ");
                zahl = Convert.ToDouble(Console.ReadLine());
                Console.WriteLine("Zahl: " + zahl);
            }
            catch (Exception ex)
            {
                Console.WriteLine(ex.Message);
            }
            Console.WriteLine("Alles gut!");

            int[] feld1 = { 1, 2, 3, 4, 5 };
            for (int i = 0; i < feld1.Length; i++)
            {
                Console.Write(feld1[i] + " ");
            }
            Console.WriteLine();

            int[] feld2 = new int[10];
            for (int i = 9; i >= 0; i--)
            {
                feld2[i] = 10 - i;
            }

            foreach (int i in feld2)
                Console.Write(i + " ");
            Console.WriteLine();

            Random generator = new Random();
            Console.WriteLine("Würfelzahl: " + generator.Next(1, 7));

            int a = generator.Next(1, 10);
            int b = generator.Next(1, 10);
            Console.WriteLine("Der Pythagoras von " + a + " und " + b + " ist ");
        }
    }
}

```

## Erklärung

Gehen wir mal Schritt für Schritt den Code durch.

```cs
namespace Einfuehrung
{
    internal class Program
    {
        static void Main(string[] args)
        {
            // [...]
        }
    }
}
```

Dies ist die Grundlegende Struktur eines C# Programmes. Es wird meistens von Visual Studio automatisch generiert und ist folgendermaßen aufgebaut:

`namespace Einfuehrung`: Namespaces ähneln Ordnern, die in einem Programm Klassen, Funktionen und Variablen voneinander trennt. Bei ist besonders hilfreich bei größeren Projekten, wo es dazu kommen kann, dass Variablen oder weiteres gleiche Namen haben. Hier befinden wir uns im namespace "Einfuehrung".  
`internal class Program`: Eine `internal` Klasse ist eine Klasse, die nur innerhalb des gleichen Assemblys (d.h. innerhalb des gleichen Projekts oder der gleichen Anwendung) zugänglich ist. Dies ist jedoch nicht allzu relevant zu wissen. Wichtig ist es nur, diese Grundstruktur beizubehalten.  
`static void Main(string[] args)`: Hier sind viele Schlüsselwörter auf einmal, lass uns das in einzelne Teile zerlegen:

- `static`: Sagt aus, dass die Methode **zur Klasse gehört**, nicht zum Objekt. Das heißt die Methode kann ohne erstellen eines Objektes (`z.B.: `Klasse meineKlasse = new Klasse()`) aufgerufen werden.
- `void`: Die Methode gibt keinen Wert zurück.
- `Main`: Der Einsteigepunkt für jedes C# Programm. Dies ist ein festgelegter Name.
- `string[] args`: Wenn man ein Programm über die Kommandozeile startet, kann man dieser Methode Parameter durchgeben, z.B.: `meinProgramm.exe meinArgument`.

---

```cs
Console.WriteLine("Hello, World!");
```

**Erklärung:**

- Gibt einen definierten Text in die Console aus.
- Output: `Hello, World!`
- Möchte man keine neue Zeile schreiben, benutzt man:

```cs
Console.Write("Dieser Text ist in der selben Zeile wie davor!");
```

Es ist unteranderem auch möglich, Texte zusammenzufügen. Dies geschieht mit dem `+` Operator:

```cs
double zahl = 3.1415;
Console.WriteLine("Zahl: " + zahl);
```

---

```cs
double zahl = 3.1415;
bool janein = true;
string text = "Programmieren ist ";
text =+ "super!";
```

- `double zahl`: Eine Zahl mit Nachkommastellen.
- `bool janein`: Ein Boolische Variable. Kann entweder den Wert `true` (Wahr) oder `false` (falsch) annehmen.
- `string text`: In C# gibt es Strings, d.h. man muss nicht mehr C-Style strings verwenden (`char text[10]`).
- `text =+ "super!"`: Fügt am Ende des Textes `"Programmieren ist "` die Phrase `"super!"` hinzu. Output: `Programmieren ist super!`

---

```cs
Console.Write("Text eingeben: ");
text = Console.ReadLine();
```

- `Console.ReadLine()`: Speichert einen Text in eine Variable.

---

```cs
Console.Write("Zeichen eingeben: ");
char zeichen = Console.ReadKey().KeyChar;
Console.WriteLine("\nZeichen: " + zeichen);
```

- `Console.ReadKey().KeyChar`: Liest den nächsten, **einzelnen** Character ein der in die Konsole eingegeben wird. In diesem Codebeispiel wird der Character in eine `char` Variable gespeichert.

---

```cs
try
{
    Console.Write("Zahl eingeben: ");
    zahl = Convert.ToDouble(Console.ReadLine());
    Console.WriteLine("Zahl: " + zahl);
}
catch (Exception ex)
{
    Console.WriteLine(ex.Message); 
}

Console.WriteLine("Alles gut!");
```
`try`: Versucht eine gewisse Operation durchzuführen. In diesem Fall probieren wir mit `Convert.ToDouble(<...>)` etwas in eine Double Variable zu konvertieren.  
`catch`: Sollte dies Fehlschlagen, wird der `catch` Blcok ausgeführt. Dieser kriegt als Parameter eine `Exception ex`. Dies ist ein Objekt, und mit `ex.Message` können wir auf die Error Nachricht zugreifen.

---

```cs
foreach (int i in feld2)
    Console.Write(i + " ");
```
`foreach`: Ist eine Art `for`-Schleife, die es jedoch sehr einfach macht durch jeden Index in einem Array durchzugehen.

---

```cs
Random generator = new Random();
Console.WriteLine("Würfelzahl: " + generator.Next(1, 7));
```

`Random generator = new Random()`: Erstellt ein Objekt der Klasse `Random`. Dies tun wir, damit wir die Methoden der Klasse nutzen können.  
`generator.Next(1, 7)`: Erstellt eine zufällige Zahl. Hier ist zu beachten, dass das untere Limit **inklusiv** ist und das obere Limit **exklusiv**. Das bedeutet die möglichen Zahlen liegen zwischen 1 und 6.
