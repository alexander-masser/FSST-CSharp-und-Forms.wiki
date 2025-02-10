# Was ist Forms?

Forms ist eine von Microsoft, auf C# bzw. .NET basierendes GUI Framework. Anders ausgedrückt hilft es, in C# Desktop und GUI (**G**raphical **U**ser **I**nterface) Applikationen zu programmieren.

# Einrichten Ihrer Forms-Umgebung

1. Öffne Visual Studio 2019/2022
2. Erstelle ein neues Projekt
3. Unter den Projekt Vorlagen, wähle die Forms App basierend auf den .NET Framework.

<img src="https://raw.githubusercontent.com/alexander-masser/FSST-CSharp-und-Forms/refs/heads/main/docs/images/Forms%20Intro/project_selection_screen.png">

4. Das Projekt benennen und gewünschten Speicherpfad angeben.

Nun sollte man einen Screen sehen der diesem Screenshot ähnelt:
<img src="https://raw.githubusercontent.com/alexander-masser/FSST-CSharp-und-Forms/refs/heads/main/docs/images/Forms%20Intro/env.png" alt="Description">

5. Unter dem Tab `View` sollte man für vereinfachtes Arbeiten unteranterem folgende Fenster hervorrufen:
- ``Solution Explorer``: Ein Dateiexplorer für die Projektdateien
- `Toolbox`: Hier findet man GUI Elemente, wie Texte, Buttons, und weiteres. Diese kann man über Drag n' Drop in das Vorschaufenster ziehen.
- `Properties Window`: Hier kann man Eigenschaften des momentan ausgewählten GUI Elements einsehen.

<img src="https://raw.githubusercontent.com/alexander-masser/FSST-CSharp-und-Forms/refs/heads/main/docs/images/Forms%20Intro/view.png" alt="Description" height="500px">

# Arbeiten mit Forms
## Elemente Hinzufügen
Elemente können über die **Toolbox** mit Drag 'n Drop ins Vorschaufenster hinzugefügt werden.

![Elemente in das Preview Fenster ziehen GIF](https://raw.githubusercontent.com/alexander-masser/FSST-CSharp-und-Forms/refs/heads/main/docs/images/Forms%20Intro/Elements_drag_n_drop.gif)

## Elemente bearbeiten
Elemente können bearbeitet werden, indem man es auswählt und im `Properties` Fenster ihre Eigenschaften ändert.

![Elemente im Properties Tab bearbeiten](https://raw.githubusercontent.com/alexander-masser/FSST-CSharp-und-Forms/refs/heads/main/docs/images/Forms%20Intro/Element_properties.gif)

## Events
Bei gewissen Ereignissen auf einem Element (Click, Doppelclick, Hover) kann eine Funktion ausgeführt werden. Hier kann beim `Events` Tab im Properties Tab ganz einfach Funktionen dafür generieren.

![Elemente im Properties Tab bearbeiten](https://raw.githubusercontent.com/alexander-masser/FSST-CSharp-und-Forms/refs/heads/main/docs/images/Forms%20Intro/Element_events.gif)