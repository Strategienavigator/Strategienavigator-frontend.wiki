## Wie sieht ein CardComponent aus und was nützt es mir?

Im großen und ganzen ermöglicht es das CardComponent eine Liste aus verschiedenen Items zu erstellen. Dabei besitzt es verschiedene Steuermöglichkeiten (Props), die es ermöglichen es nach Wunsch anzupassen ([siehe Props](#steuermöglichkeiten-props)). Bei jedem Item im CardComponent ist standardmäßig ein Name (input text) und eine Beschreibung (textfield) anzugeben. Möchte man noch ein Feld, oder eine Eingabe unterhalb eines Items hinzufügen, kann auf das Prop "customDescription" zurückgegriffen werden ([Siehe weiter unten](#customdescription)). Der Standardzustand des CardComponents fällt je nach Angabe des Props "min" anders aus. Ist der Min-Wert auf beispielsweise Zwei gestellt, dann werden Zwei Items bereits hinzugefügt und man kann auch nur über oder gleich Zwei Items haben. Ein Klick auf den unteren Knopf "+" ermöglicht es, ein weiteres Item hinzuzufügen. Dies geht allerdings nur, bis die Anzahl der Items den Max-Wert aus den Props erreicht hat. Ein Standardmäßiges CardComponent sähe wie folgt aus:

<img src="https://github.com/ricom/toolbox-frontend/assets/43421445/f7808b71-1ed5-4924-98cb-57ae88cf08de" alt="Animation" width="auto" height="350" />

Das CardComponent ermöglicht es einem einfach Begrifflichkeiten zu sammeln und zu verwalten. Dabei kann es sich unteranderem um Untersuchungsobjekte, Bewertugnskriterien, etc. handeln.

## Steuermöglichkeiten (Props)
![grafik](https://github.com/ricom/toolbox-frontend/assets/43421445/69c18046-8572-4823-8cb8-d920d5e33ab8)

**Hinweis:** Alle props mit einem ? hinter deren key sind optional.

**`name`**<br />
Der name des CardComponents. Bestimmt unter anderem den Wert im HTML-Attribut name und wird auch zum Steuern der React-keys verwendet.

**`values`**<br />
Die Werte des CardComponents. Da die Werte des CardComponent von außen gesteuert werden sollen, müssen die Werte übergeben werden. Wenn eine Änderung erfolgt wird onChange gefeuert. Im Umkehrschluss sollten sich dann wieder das "values"-feld ändern, sodass die Änderungen dargestellt werden. Dies kann man in einem Toolschritt mit dem SaveController erreichen.<br />
Müssen vom Typ _`CardComponentFields`_ sein. Dies ist ein Array aus dem Interface _`CardComponentField`_ welches die Werte angibt. 

**`disabled`**<br />
Ist das CardComponent bearbeitbar oder nicht?

**`min`**<br />
Die minimale Anzahl an Items im CardComponent. Wird als Standardzustand gerendet, sprich die Min-Anzahl ist immer gegeben.

**`max`**<br />
Die maximale Anzahl an Items im CardComponent. Man kann nicht mehr Items hinzufügen als die Maximalanzahl erlaubt.

**`onChanged`**<br />
Eine Funktion, welche aufgerufen wird, wenn sich ein Wert in den Eingabefeldern verändert. Ermöglicht somit die Externe Steuerung.

**`hide`**<br />
Gibt an, ob das CardComponent versteckt werden soll.

**`hideDesc`**<br />
Gibt an, ob die Beschreibung ausgeblendet wird, somit ist nur das Feld "name" und die "CustomDescription" präsent.

**`required`**<br />
Gibt an, ob die Werte angegeben werden müssen.

**`counter`**<br />
Objekt vom Typ _`CounterInterface`_. Hier können verschiedene Klassen instanziert werden. Der Counter wird als Ausgabe links von der Namenseingabe des CardComponents angezeigt. Es sind folgende Counter möglich:

<table>
<tr>
<th>Nummern (Arabisch)</th>
<th>Nummern (Römisch)</th>
<th>ABC (Kleinschrift)</th>
<th>ABC (Großschrift)</th>
<th>Statischer Text oder Nummer</th>
</tr>
<tr>
<td>
  <img src="https://github.com/ricom/toolbox-frontend/assets/43421445/ea0eb26b-038c-46a7-8984-313e847f659f" height="150" />
</td>
<td>
  <img src="https://github.com/ricom/toolbox-frontend/assets/43421445/a21fef5b-dc5b-43f8-9329-1c66a3c06067" height="170" />
</td>
<td>
  <img src="https://github.com/ricom/toolbox-frontend/assets/43421445/80d27ba5-3bee-4ec4-a8ea-9eb48384565d" height="170" />
</td>
<td>
  <img src="https://github.com/ricom/toolbox-frontend/assets/43421445/f030e8ea-c249-403a-b510-a655ef3918ba" height="170" />
</td>
<td>
  <img src="https://github.com/ricom/toolbox-frontend/assets/43421445/05da6f38-53ca-4204-beed-f0b543580e78" height="170" />
</td>
</tr>
</table>

**`placeholder`**<br />
Gibt an, welche Werte als HTML Platzhalter im Feld "name" und "beschreibung" angezeigt werden soll. Angabe ist hier als Objekt mit den Einträgen "name" und "description". (Siehe folgendes Bild)

<img src="https://github.com/ricom/toolbox-frontend/assets/43421445/06992b30-b202-4da5-82d6-611c7917149e" alt="placeholder" width="auto" height="100" />

**`customDescriptions`**<br />
Angabe ist hier entweder ein Funktionales React-Component oder ein Klassenbasiertes React-Component. Dieses Component soll dann das Feld rendern, was unter dem Beschreibungsfeld angezeigt wird. (Siehe folgendes Beispiel)

<img src="https://github.com/ricom/toolbox-frontend/assets/43421445/60d1630f-c71d-4999-b1d0-3fe3ffb035df" alt="customDescription" width="auto" height="200" />

**`customDescValuesFactory`**<br />
Gibt den Standardwert einer CustomDescription zurück. Die Werte einer CustomDescription werden im CardComponentField-Objekt unter dem key "extra" platziert. Diese Factory soll den Initialzustand der CustomDescription erstellen.

## Wie binde Ich ein CardComponent im Tool ein?
Ein CardComponent kann ganz normal wie jedes andere React-Component im JSX eingebunden werden. Ein guter Platz hierfür wäre die build-Methode innerhalb eines Toolschrittes. Das CardComponent besitzt props, welche obligatorisch sind. Letzendlich sollte also mindestends folgendes CardComponent entstehen:

```javascript
<CardComponent 
    name={"Name"} 
    values={[]}
    disabled={this.props.disabled} 
    min={0} 
    max={100} 
    onChanged={() => {
        
    }}
/>
```

### Werte in der Datenstruktur darstellen
Die Werte des CardComponents werden in der Datenstruktur des Toolschrittes eingebunden und verwaltet. Dazu muss in den StepValues ein Eintrag mit dem Interface `CardComponentFields` eingebunden werden. Wie in folgendem Beispiel:

```javascript
export interface TestCardcomponentValues {
    cards: CardComponentFields
}
```

Danach muss dem CardComponent noch die Values als props übergeben werden:

```javascript
...
values={cards}
...
```

Ebenso muss in der Schritthauptklasse unter der Methode `fillFromPreviousValues(...)` das CardComponent hinzugefügt werden. Dies kann als leeres Array geschehen, oder auch mit bereits ausgefüllten Werten.

```javascript
fillFromPreviousValues(data: Draft<TestAnalysisValues>): void {
    data["test-cardcomponent"] = {
        cards: []
    };
}
```

### Änderungen erfassen

Um die Änderungen in der Eingabemaske auch live darstellen zu können, wird die OnChange-Methode benutzt. Hier kann auf dem SaveController zurückgegriffen werden. So kann man den Speicherstand und das CardComponent synchronisieren. Dies kann, je nach eigener Datenstruktur, folgendermaßen aussehen:

```javascript
onChanged={(cards) => {
    this.props.saveController.onChanged(save => {
        if (save.data["test-cardcomponent"]) {
            save.data["test-cardcomponent"].cards = cards;
        }
    });
}}
```

### Validierung
Die Validierung muss in der Hauptklasse eines Toolschrittes erfolgen (Nicht die ...Component.tsx Datei). Dort kann die Validierung in der Methode `validateData(...)` platziert und auf Zwei Funktionen zurückgegriffen werden. Die beiden Funktionen heißen `isCardComponentFilled(...)` und `isCardComponentTooLong(...)`.


<table>
<tr>
<th><code>isCardComponentFilled(data)</code></th>
<th><code>isCardComponentTooLong(data)</code></th>
</tr>
<tr>
<td>
Prüft ob das CardComponent ausgefüllt wurde und kann<br/>folgendermaßen eingebunden werden:
</td>
<td>
Gibt an, ob die Werte angegeben werden müssen. Kann folgendermaßen<br/>eingebunden werden:
</td>
</tr>
<tr>
<td>
<pre lang="javascript">
if (!isCardComponentFilled(cards)) {
    errors.push({
        id: "empty",
        message: "Bitte füllen Sie alle Felder aus!",
        level: "error"
    });
}
</pre>
</td>
<td>

<pre lang="javascript">
if (isCardComponentTooLong(cards)) {
    errors.push({
        id: "toolong",
        message: "Einige Felder sind zu Lang!",
        level: "error"
    });
}
</pre>
</td>
</tr>
</table>

### CustomDescription
Um eine CustomDescription hinzuzufügen sollte erst einmal ein Interface geschrieben werden, welches die Werte der CustomDescription repräsentiert. Wir gehen hier mal ein Beispiel durch, um dies zu veranschaulichen. In diesem Beispiel gehen wir davon aus wir möchten unter unserem Item eine Bewertungsskala haben. Dies soll von einem HTML input field mit dem Typ "range" repräsentiert werden.

Beginnen tut man nun indem man erst einmal eine neue Klasse schreibt. Bei dieser würde es sich anbieten, diese in einer angepassten Ordnerstruktur zu platzieren. Wir erstellen also die Klasse mit dem Namen `MyCustomDescription` und ein Interface `MyCustomDescriptionValues`.

In dem Interface wird die Bewertung als Integer repräsentiert.

```javascript
export interface MyCustomDescriptionValues {
    rating: number
}
``` 

Und wir erstellen die Klasse MyCustomDescription. Diese Klasse erbt aus `CustomDescriptionComponent` und kriegt als Typparameter die MyCustomDescriptionValues übergeben.

```javascript
export class MyCustomDescription extends CustomDescriptionComponent<MyCustomDescriptionValues, any> {
    render() {
        return <></>;
    }
}
``` 

Nun bauen wir noch das HTML in der render-Methode welches ausgegeben werden soll. Man siehe hier das OnChanged und values, welches hier mit den Props kommuniziert.

```javascript
<div className={"my-custom-description"}>
    <FormGroup>
        <Form.Label>
            Bewertung ({this.props.value.rating})
        </Form.Label>
        <Form.Range
            min={0}
            max={5}
            disabled={this.props.disabled}
            value={this.props.value.rating}
            onChange={(e) => {
                this.props.onChanged({
                    rating: parseInt(e.target.value)
                });
            }}
        />
    </FormGroup>
</div>
``` 

Nun haben wir die CustomDescription erfolgreich geschrieben. Sie muss nun nur noch eingebunden werden. Dazu muss zunächst dem CardComponent als Typparameter das Interface der CustomDescriptionValues übergeben werden. Dies erfolgt wie folgt:

```javascript
<CardComponent<MyCustomDescriptionValues> 
  ... 
/>
``` 

Außerdem müssen die Props `customDescriptions` und `customDescValueFactory` wie folgt angegeben werden.

```javascript
...
customDescriptions={[MyCustomDescription]}
customDescValuesFactory={() => {
    return {
        rating: 0
    };
}}
...
```

Ist dies nun alles implementiert worden, dann sollte ein weiteres Fenster unter dem Item erscheinen.
 
<img src="https://github.com/ricom/toolbox-frontend/assets/43421445/759168c6-c4a0-47a2-b98c-955a6b3570c8" alt="Animation" width="auto" height="300" />

Die Validierung einer CustomDescription kann ganz wie üblich in der validateData-Methode durchgeführt werden. Zugriff auf die Daten sind dann abgelegt im CardComponent unter dem Eintrag `extra`.

### Excel-Export
Das CardComponent kann auch in Excel exportiert werden. Dazu wurde bereits die Klasse `CardComponentExcelWorkSheet` angefertigt. Diese Klasse hilft dabei das Excel-Worksheet zu erstellen. Im Bezug zum oben genannten Beispiel, kann folgender Code im ExcelExporter gebaut werden:

```javascript
new CardComponentExcelWorkSheet<MyCustomDescriptionValues>(
    values.cards,
    "Eintrag",
    (extras) => {
        return [
            {
                object: {
                    v: extras.rating, t: "n"
                },
                header: "Bewertung"
            }
        ];
    }
).getExcelSheet();
```
So entsteht, nach Angabe von Vier zufälligen Einträgen im CardComponent, folgende Ausgabe:

<table>
<tr>
<td>
<img src="https://github.com/ricom/toolbox-frontend/assets/43421445/34d1ab7b-37ac-4498-8890-8ffcd6f6be64" height="250" width="auto" />
</td>
<td>
<a href="https://github.com/ricom/toolbox-frontend/files/13037302/Testanalyse.xlsx">
<img src="https://github.com/ricom/toolbox-frontend/assets/43421445/cdc5878d-d98d-49ad-9760-3d464ade435a" width="auto" height="65" /><br/>
Testanalyse.xlsx
</a>
</td>
<tr/>
</table>

***

**_Sämtlicher Beispielcode kann im Ordner [`.../src/components/tools/test-analysis`](../tree/0ede82c91fed515517d1ad0593ed7c2d81dcd03e/src/components/tools/test-analysis) gefunden werden!!!_**



