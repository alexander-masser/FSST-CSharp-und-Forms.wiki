# C# - Grundlagen
## Was ist C#?
C# ist eine von Microsoft entwickelte, Objekt-Orientierte Programmiersprache welche Microsofts Antwort auf Oracle's Java sein sollte. C#'s Dateiformate sind `.cs` Dateien.

## Coding in C#
Beim Coden in C# ist es wichtig zu bedenken, dass die meisten Sachen Klassenorientiert sind.

### Einstiegspunkt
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

### Datentypen
```cs
int num1 = 13;
double num2 = 3.1415;
char character = 'a';
bool state = false;
string text = "Servus";
```

- `int`: Ganze Zahlen
- `double`: Zahlen mit Nachkommastellen
- `char`: Einzelne Charaktere
- `bool`: Eine Binäre Variable. Kann entweder den Wert `true` (Wahr) oder `false` (falsch) annehmen.
- `string`: Eine Folge von Charakteren. Ersetzt die C-Style Strings (z.B.: `char text[10];`)

#### Arrays
Arrays in C# können auf folgende Arten deklariert werden:
```cs
int[] meinArray = new int[10];  // Array mit einer maximalen Größe von 10
int[] meinArray2 = {1, 2, 3, 4, 5}; // Vorinitialisertes Array
```

In C# kann man auch verschiedene Eigenschaften des Arrays mit den `.` Operator abrufen, wie z.B. die Länge:

```cs
Console.WriteLine("Länge des Arrays: " + meinArray.length);
```

#### Syntax
```cs
datentyp variablen_name = variablen_wert;
```

### Ein- und Ausgabe

In C# gibt man einen Text über die Klasse `Console` aus.
```cs
Console.WriteLine("Hello World!");
```
Möchte man einen Text nicht in eine neue Zeile schreiben, so verwendet man die `Write()` Methode.

```cs
Console.Write("Hello ");
Console.WriteLine("World!");

// Output: Hello World!
```

Um Texte einzulesen, wird die `ReadLine()` Methode verwendet:

```cs
string text;
text = Console.ReadLine(); // Text nimmt jeglichen Text an
                           // der in die Konsole geschrieben wird
```

Falls man eine Zahl einlesen will, muss man die zuerst mit der `Convert` Klasse konvertieren.

```cs
// int zahl;
// zahl = Console.ReadLine() // Würde einen Fehler ausgeben

// Deswegen:
int zahl;
zahl = Convert.ToInt32(Console.ReadLine());
```

Siehe [Convert](#convert)

Man kann auch einzelne Charaktere abfragen mit der `ReadKey()` Methode:

```cs
char c = Console.ReadKey().KeyChar();
```


### Schleifen / Abfragen

#### `if`
`if` Abfragen sind in C# gleich wie in C/C++ aufgebaut. 
```cs
if (condition == true)
{
    // <...>
}
else // Optional
{
    // <...>
}
```

#### `for`

`for` Schleifen sind in C# gleich wie in C/C++ aufgebaut.

```cs
for (int i = 0; i < 10; i++)
{
    // <...>
}
```

#### `foreach`
Eine ``foreach``-Schleife ist eine spezielle Schleife, die durch alle Elemente einer Sammlung (z. B. eines Arrays oder einer Liste) iteriert, ohne dass ein Index benötigt wird.  
```cs
foreach (datentyp_des_arrays name in array_name)    // Pseudocode
```

```cs
string[] personen = { "Stefan", "Alem", "Emil" };

foreach (string name in personen)   // Die Variable string name representiert die Werte im Array
{
    Console.WriteLine(name);
}
```

Output:

```bash
Stefan
Alem
Emil
```

### Klassen (OOP)
In C# erstellt man Objekte einer Klasse mit folgender Syntax:

```cs
Klasse meineKlasse = new Klasse();  // In die Klammern kommen Parameter für den Konstruktor
```

Daraufhin kann man Methoden (Funktionen) dieser Klasse mit den `.` Operator aufrufen. Man muss kein Objekt einer Klasse erstellen falls sie das `static` Schlüsselwort besitzt.

```cs
meineKlasse.meineMethode();
```

### Zufallszahlen
Zufallszahlen in C# werden über die `Random` Klasse generiert. Dafür müssen wir sie zuerst instanzieren (Ein Objekt erstellen).

```cs
Random random = new random();
```

Die Zufallszahl kriegen wir aus der Methode `Next()`. Sie nimmt zwei Parameter:
- `lowerbound`: Der untere Grenzwert für die Zufallszahl, **Inklusiv**
- `upperbound`: Der obere Grenzwert für die Zufallszahl, **Exklusiv**
- Diese Methode gibt eine `int` Zahl zurück

```cs
random.Next(1,7); // Output: Zufällige Zahl von 1 bis 6
```
### Convert

In C# verwendet man die `Convert` Klasse um Datentyp in andere Datentypen umzuwandeln.

```cs
int zahl = 3;
string text = Convert.ToString(zahl); // Gibt einen String mit dem Inhalt "3" zurück
```

Häufige Umwandlungen:
- `Convert.ToInt32(var)`: Gibt einen 32 Bit Integer Wert zurück
- `Convert.toDouble(var)`: Gibt eine double zurück
- `Convert.ToString(var)`: Gibt einen String zurück

### Math

Die `Math` Klasse wird für Mathematische Operationen verwendet.

Beispiele:

#### `Math.Round()`
Rundet eine Zahl auf eine gegebene Anzahl von Nachkommastellen auf.
```cs
double num = 3.2483;
Console.WriteLineMath.Round(num, 2);

// Output: 3.25
```

#### `Math.Log()`
Berechnet den Logaritmus mit einer gegebenen Basis. (Alternativ kann man `Math.Log10()` verwenden)

#### `Math.PI`
Variable mit dem Wert von PI.

