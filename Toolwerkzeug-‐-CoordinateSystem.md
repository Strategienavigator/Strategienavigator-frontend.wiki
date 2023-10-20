## CoordinateSystem - Überblick
Mit hilfe der Klasse CoordinateSystem kann man Punkte auf einem Koordinatensystem darstellen. Dieses Component ist durch sämtliche Steuermöglichkeiten (Props) beliebig anpassbar. Es lässt sich so mit Leichtigkeit eine BCG-Matrix erstellen oder man kann so Untersuchungsobjekte anhand von Schlüsselwerten auf einen Blick vergleichen und bewerten. Ein typisches CoordinateSystem könnte wie folgt aussehen:

<img src="https://github.com/ricom/toolbox-frontend/assets/43421445/30650483-01fe-45da-aba3-21a607eb522f" height="550" width="auto" />

## Steuerungsmöglichkeiten (Props)
<img src="https://github.com/ricom/toolbox-frontend/assets/43421445/1fdfbbf9-d0e0-4524-aa77-cc238bcb241f" height="350" width="auto" />

**`maxWidth`**:<br />
Bestimmt die maximale Breite des Koordinatensystems auf dem Bildschirm. Das Koordinatensystem ist immer Quadratisch, sprich diese Angabe wird mit der Höhe gleichgesetzt.

**`axisThickness`**:<br />
Gibt die Dicke der Achsenstriche an.

**`gridDisplay`**:<br />
Gibt an wie das Gitter im Hintergrund des Koordinatensystems gerendert werden soll. Standardmäßig ist dies ein ganz normales Gitter welches sich an den einzelnen Koordinatenpunkten orientiert.

Folgende Angaben erzeugen folgende Resultate:

<table>
<tr>
<th><code>Objekt vom Typ CoordinateSystemGrid</code></th>
<th><code>true</code></th>
<th><code>false</code></th>
</tr>
<tr>
<td>Ermöglicht Customization:<br/>
Beispielangaben:<br/>
<pre lang="javascript">
{
    thickness: 2,
    color: "darkblue",
    style: "groove"
}
</pre></td>
<td>Standardgitter wird angezeigt.<br/>Orientiert sich an den Achsenpunkten.</td>
<td>Kein Gitter wird angezeigt.</td>
</tr>
<tr>
<td>
<img src="https://github.com/ricom/toolbox-frontend/assets/43421445/b75b5174-0f85-4b4d-986c-285d9efc8960" height="300" width="300" />
</td>
<td>
<img src="https://github.com/ricom/toolbox-frontend/assets/43421445/df61c5a5-87a8-4200-b678-0859f9b52fbf" height="300" width="300" />
</td>
<td>
<img src="https://github.com/ricom/toolbox-frontend/assets/43421445/ecae3167-3025-4a13-a38f-1ae83b462589" height="300" width="300" />
</td>
</tr>
</table>

Es kann aber auch eine Instanz von `CustomGrid` übergeben werden. Diese kann auch selber geschrieben werden.<br/>
Als vorgaben gibt es folgende Klassen:
 
<table>
<tr>
<th><code>BCGCustomGrid</code></th>
<th><code>QuadrantGrid</code></th>
</tr>
<tr>
<td>Erstellt eine BCG-Matrix<br/>
Hat die Angaben Stars, Cash Cows, Poor Dogs<br />
und Question Marks</td>
<td>Eigene Quadranten benennen.<br />Sind immer Vier Angaben.<br/><br />
Beispiel:<br />
Mager, Klasse, Schlecht, Mager</td>
</tr>
<tr>
<td>
<img src="https://github.com/ricom/toolbox-frontend/assets/43421445/95602d51-f8ea-48a4-9df7-2e9f582800fa" height="300" width="300" />
</td>
<td>
<img src="https://github.com/ricom/toolbox-frontend/assets/43421445/04db632d-ab07-418f-aac3-09d98146862d" height="300" width="300" />
</td>
</tr>
</table>

**`tooltipContentRenderer`**:<br />
Wird ein TooltipRenderer angegeben, dann wird ein kleines Fenster über einem Koordinatenpunkt gerendert, sollte man über diesen mit der Maus drüber fahren. Wird keiner angegeben, dann wird ein Standardrenderer benutzt. Dieser gibt einfach den Namen des Punktes aus. Somit sind folgende Angaben möglich:

<table>
<tr>
<th><code>undefined</code></th>
<th><code>(point: Point) => ReactElement</code></th>
</tr>
<tr>
<td>
Standardmäßig werden nur die<br/>
Namen der Punkte gerendert.<br/>
Dazu wird die Funktion<br/>
<code>DefaultCoordinateTooltipRenderer</code><br/>
benutzt.
</td>
<td>
Eine eigene Funktion kann angegeben werden.<br/>
Diese rendert dann den Tooltip.<br/>
Beispiel:
<pre lang="javascript">
(point) => {
    return (
      <>
          {point.header} <br />
          Hallo Welt!
      </>
    );
}
</pre>
</td>
</tr>
<tr>
<td>
<img src="https://github.com/ricom/toolbox-frontend/assets/43421445/6d7ba45f-1faf-4c87-a364-c0b5ff2b5fad" height="200" width="200" />
</td>
<td>
<img src="https://github.com/ricom/toolbox-frontend/assets/43421445/73e671ae-d8ec-4990-bdf1-df80dfb2c901" height="200" width="200" />
</td>
</tr>
</table>

**`legend`**:<br />
Rendert eine Legende welche die Punktenamen anzeigt. Wird unterhalb der X-Achse platziert.

![grafik](https://github.com/ricom/toolbox-frontend/assets/43421445/f0645b04-8d82-4dee-9756-a1fc610f308f)

**`axis`**:<br />
Gibt die Achsen an. Hier kann für jeweils die X- und Y-Achse ein Objekt angegeben werden. In diesen Objekt sind alle Angaben freiwillig.
<br />
Im Objekt kann folgendes Angegeben werden:

<table>
<tr>
<th><code>valueRenderer</code></th>
<th><code>name</code></th>
<th><code>maxValue</code></th>
<th><code>valueAccuracy</code></th>
</tr>
<tr>
<td>
Bestimmt wie die Koordinatenwerte auf der Achse gerendert werden.
Instanz von <code>ValueRenderer</code>.
Wird nichts angegeben dann werden Ganzzahlen gerendert.<br/>
Nummern: <code>NumberValueRenderer(<decimalpoints>)</code><br/>
Prozent: <code>PercentValueRenderer(<decimalpoints>)</code><br/>
</td>
<td>
Der Name der Achse.
Wird auf der jeweiligen Achse platziert.
</td>
<td>
Gibt die Maximalwerte der Koordinaten an, welche auf der jeweiligen Achse erreicht werden können.
Wird "auto" angegeben, dann wird das Maximum anhand der vorhandenen Punkte berechnet.
</td>
<td>
Gibt an wie viele Achsenpunkte es geben soll. Je mehr, desto feiner ist die Darstellung der Werteachsen.
Wird "auto" angegeben wird das Maximum in 5 Achsenpunkte geteilt.
</td>
</tr>
</table>

**`points`**:<br />
Array aus Instanzen der Klasse `Point`. Ein Point-Objekt kann mit folgenden Parametern erstellt werden.

<table>
<tr>
<th><code>color</code></th>
<th><code>sizeMultiplier</code></th>
<th><code>header</code></th>
<th><code>x</code></th>
<th><code>y</code></th>
</tr>
<tr>
<td>
Die Farbe des Punktes. 
Muss als Zeichenkette angegeben werden. 
Wird als RGB-Wert repräsentiert.
Wird sie nicht angegeben, wird die Farbe zufällig gewählt.
Beispiele:<br/>
<code>rgb(0, 255, 0)</code><br/>
<code>rgb(125, 125, 0)</code>
</td>
<td>
Gibt die Größe des Punktes auf dem Koordinatensystem an.
Wird als Float angegeben. Standardwert ist 1.
</td>
<td>
Der Name des Punktes. Wird standardmäßig im Tooltip und in der Legende angezeigt.
Kann z.B. ein Objekt repräsentieren.
</td>
<td>
Der X-Wert des Punktes auf dem Koordinatensystem.
</td>
<td>
Der Y-Wert des Punktes auf dem Koordinatensystem.
</td>
</tr>
</table>

Beispiel:

```javascript
new Point(5, 10, "Testpunkt", 1, "rgb(0, 255, 0)");
```

**`widthRange`**:<br />
Angabe erfolgt mit für die X-Achse mit Start und End-Werten. Kann als Verhältnis gesehen werden.
So sorgt die Angabe `Start -10` und `End 10` dafür, dass die Y-Achse in der Mitte ist.

**`heightRange`**:<br />
Die gleiche Angabe wie bei widthRange nur für die Y-Achse.
Die Angabe `Start -10` und `End 10` sorgt hier dafür, dass die X-Achse in der Mitte ist.

## Wie erstelle Ich ein Koordinatensystem?
Das Component CoordinateSystem kann wie die anderen Toolwerkzeuge auch, ganz normal wie jedes andere React-Component im JSX-Code eingebunden werden. Ein Beispiel Koordinatensystem kann im [TestTool](../tree/dev/src/components/tools/test-analysis) gefunden werden.
<br/><br/>
Das minimalistischte KoordinatenSystem würde folgend aussehen:

```javascript
<CoordinateSystem
    axis={{
        y: {
            name: "Y-Achse",
            maxValue: "auto",
            valueAccuracy: "auto"
        },
        x: {
            name: "X-Achse",
            maxValue: "auto",
            valueAccuracy: "auto"
        }
    }}
    points={[]}
    heightRange={{
        start: 0,
        end: 10
    }}
    widthRange={{
        start: 0,
        end: 10
    }}
/>
```

## Extracomponent: PointComponent
Möchte man die Punkte noch in einer Koordinatentabelle darstellen, dann kann das Component `PointComponent` genutzt werden.

### Steuermöglichkeiten (Props)
![grafik](https://github.com/ricom/toolbox-frontend/assets/43421445/287b5745-f669-4d70-b83d-b02a82ce0928)

**`points`**:<br />
Die Punkte welche in der Tabelle angezeigt werden sollen.

**`customHeader`**:<br />
Gibt den Titel der Tabelle an. Wird oben Links in der Tabelle platziert.

**`axisHeader`**:<br />
Gibt die Tabellenheader der X- und Y-Werte an.

**`displayColor`**:<br />
Wird hier `true` angegeben, dann werden die Farben der Punkte benutzt, ansonsten bleibt die Farbe Schwarz.

### Beispiel
```javascript
<PointComponent
    points={points}
    customHeader={"CustomHeader"}
    axisHeader={{
        y: "Epsilon",
        x: "Ex"
    }}
    displayColor={true}
/>
```

<img src="https://github.com/ricom/toolbox-frontend/assets/43421445/2fa93368-1b8d-46e2-a2a9-d34143ba7eda" height="600" width="auto" />


## Excel-Export
Die Punkte können auch in einer ExcelSheet verpackt werden. Dazu kann die Klasse `PointExcelSheet` benutzt werden.
Dies kann beispielsweise so geschehen:

```javascript
new PointExcelSheet(points, "Punkte").getExcelSheet();
```

So entsteht, nach Angabe von Vier zufälligen Punkten folgende Ausgabe:

<table>
<tr>
<td>
<img src="https://github.com/ricom/toolbox-frontend/assets/43421445/ecb0fdf4-bf8e-432d-9c97-8016d86e1419" height="250" width="auto" />
</td>
<td>
<a href="https://github.com/ricom/toolbox-frontend/files/13049963/Testanalyse.xlsx">
<img src="https://github.com/ricom/toolbox-frontend/assets/43421445/cdc5878d-d98d-49ad-9760-3d464ade435a" width="auto" height="65" /><br/>
Testanalyse.xlsx
</a>
</td>
<tr/>
</table>

***

**_Sämtlicher Beispielcode kann im Ordner [`.../src/components/tools/test-analysis`](../tree/dev/src/components/tools/test-analysis) gefunden werden!!!_**