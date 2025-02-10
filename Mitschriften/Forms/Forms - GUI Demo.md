# Forms - GUI Demo
![Ein Screenshot von dem programmierten Programmes](https://github.com/alexander-masser/FSST-CSharp-und-Forms/blob/main/docs/images/GUI%20Demo.png)

## Form1.cs
```cs
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace GUI_Demo
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
            ergebnis.Text = "";
        }

        private void button1_Click(object sender, EventArgs e)
        {
            // Dollar -> Euro

            try
            {
                ergebnis.Text = betrag.Text + " Dollar sind " + (Convert.ToDouble(betrag.Text) * 1.03) + " Euro.";

            } catch (Exception ex)
            {
                ergebnis.Text = ex.Message;
            }
        }

        private void button2_Click(object sender, EventArgs e)
        {
            try
            {
                ergebnis.Text = betrag.Text + " Euro sind " + (Convert.ToDouble(betrag.Text) * 0.97) + " Dollar.";

            }
            catch (Exception ex)
            {
                ergebnis.Text = ex.Message;
            }
        }
    }
}
```

## Erklärung

Dies ist die Hauptfunktion der Forms App. Sie wird gleich am Anfang aufgerufen. Mit `ergebnis.Text = ""` setzen wir den Label mit dem Namen "ergebnis" auf einen leeren Wert. 

```cs
public Form1()
{
    InitializeComponent();
    ergebnis.Text = "";
}
```

Dies ist eine Funktion des Button 1, und sie wird aufgerufen sobald dieser Button geclickt wird. In der Funktion wird der Text des Labels `betrag` ausgelesen und konvertiert in Euro.

```cs
private void button1_Click(object sender, EventArgs e)
{
// Dollar -> Euro
    try
    {
        ergebnis.Text = betrag.Text + " Dollar sind " + (Convert.ToDouble(betrag.Text) * 1.03) + " Euro.";
    } 
    catch (Exception ex)
    {
        ergebnis.Text = ex.Message;
    }
}
```

In der Funktion des zweiten Buttons passiert ähnliches wie in der Funktion `button1_Click(<...>)`, nur dass die Konvertierung von Euro auf Dollar stattfindet.

```cs
private void button2_Click(object sender, EventArgs e)
{
    try
    {
        ergebnis.Text = betrag.Text + " Euro sind " + (Convert.ToDouble(betrag.Text) * 0.97) + " Dollar.";
    }
    catch (Exception ex)
    {
        ergebnis.Text = ex.Message;
    }
}
```