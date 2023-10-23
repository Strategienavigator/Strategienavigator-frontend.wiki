## Wie sieht ein Tool aus?
Ein Tool repräsentiert ein Strategiewerkzeug welches sich im Strategienavigator befindet. Dies kann zum Beispiel eine Nutzwertanalyse, aber auch ein Persona sein. Analysen können folgendermaßen aussehen:

| Nutzwertanalyse | Persona |
| ------------- | ------------- |
|<img alt="Nutzwertanalyse.png" src="https://github.com/ricom/toolbox-frontend/assets/43421445/0db8a08d-9ffb-45b9-b377-1fc7f141d017" width="auto" height="230px">|<img alt="Persona.png" src="https://github.com/ricom/toolbox-frontend/assets/43421445/6f77c535-5430-413f-978e-a37cb73fcd91" width="auto" height="230px">|

Dabei besitzt ein Tool immer ein bestimmtes Layout. Beim `StepableTool`, sprich dem Tool wo es Schritte gibt, sind rechts die Schritte zu sehen. Dort können die nächsten Schritte freigeschaltet werden in dem man den aktuellen Schritt vervollständigt. Die meisten Funktionen, Darstellungen und Code-Schnipsel, die man zum Erstellen eines Tools benötigt, wurden bereits vorprogrammiert und stehen als API zur Verfügung. Die API ermöglicht es ebenso ein Tool zu erstellen, welches unabhängig von Schritten funktioniert.

### Unterschritte
Die einzelnen Schritte eines Tools können auch Unterschritte besitzen. Dies wird beispielsweise in der SWOT-Analyse gemacht um die Handlungsalternativen zu ermitteln. 

Für mehr Informationen [hier klicken :link:](./Tool:-Wie-erstelle-ich-Unterschritte).

### Das ExtraWindow
Das Extrafenster (ExtraWindow) wird unterhalt der Schritte rechts platziert. Dies ist nützlich um den aktuellen Stand auf einen Blick oder den Fortschritt bei Vervollständigung der Unterschritte darzustellen.

| SWOT-Analyse ExtraWindow| Persona ExtraWindow |
| ------------- | ------------- |
|<img alt="swot-extra-window.png" src="https://github.com/ricom/toolbox-frontend/assets/43421445/11702201-b884-4729-9850-fe90f150c8a5" width="auto" height="210px">|<img alt="Persona.png" src="https://github.com/ricom/toolbox-frontend/assets/43421445/ce2758b4-27c2-4214-830c-f3bf9c4fe6bd" width="auto" height="210px">|

Für mehr Informationen [hier klicken :link:](./Tool:-Wie-erstelle-ich-ein-ExtraWindow).

## Tool anfertigen
Tools werden in den Ordner `...\strategienavigator-frontend\src\components\tools` gelegt. Um nun ein Tool anzulegen kann das Node-Package [stratnavi-create-tool](https://github.com/nic-schi/stratnavi-create-tool) genutzt werden. Alternativ kann aber auch das Tool `template-analysis` kopiert und genutzt werden.

### Erstellen mithilfe von [stratnavi-create-tool](https://github.com/nic-schi/stratnavi-create-tool)
Zum erstellen eines Tools mit [stratnavi-create-tool](https://github.com/nic-schi/stratnavi-create-tool) müssen Sie zuerst die Kommandozeile öffnen und in sich in das Verzeichnis `...\strategienavigator-frontend\src\components\tools` manövrieren. Dort angekommen sollten Sie nun folgendes sehen:

<img src="https://github.com/ricom/toolbox-frontend/assets/43421445/e8071e9a-f6e2-4734-96fc-9adc91790205" alt="terminal.png" width="auto" height="150px" /> 

Geben Sie dort nun folgenden Befehl ein:
```shell
npm run create-tool <system-name> <anzeigename>
```

Beispiel:
```shell
npm run create-tool test-analysis Test-Analyse
```

Haben Sie den Befehl nun ausgeführt, folgen Sie bitte den genannten Anweisungen. Am Ende sollte ein Ordner mit dem angegebenen Systemnamen erstellt worden sein.

| Typischer Erstellverlauf | Ordnerstruktur |
| ------------- | ------------- |
|<img alt="Erstellverlauf.png" src="https://github.com/ricom/toolbox-frontend/assets/43421445/a2d355b9-dec6-4e7b-8482-50ae4e751e10" width="100%" height="300px">|<img alt="Ordnerstruktur .png" src="https://github.com/ricom/toolbox-frontend/assets/43421445/085c97d8-2074-4aa4-92b7-9495d6fdf921" width="100%" height="300px">|

### Route hinzufügen
Nachdem die Tooldateien erstellt worden sind, muss noch das Routing hinzugefügt werden. Wird dies nicht gemacht, ist es nicht möglich per URL auf das neue Tool zu kommen.

Dazu muss im `src`-Ordner die Datei `index.tsx` geöffnet werden. Ab Zeile 74 (Stand 10.2023) werden die Toolrouten aufgelistet. Dort muss dann folgende Route hinzugefügt werden:
```typescript jsx
<Route loginAnonymous={false} loggedIn={true} path={"<url-pfad mit Slash>"} component={<Klassenname des Tools>}/>
```

Beispiel:
```typescript jsx
<Route loginAnonymous={false} loggedIn={true} path={"/test-analysis"} component={TestAnalysis}/>
```

### Eintrag auf der Startseite
Damit ein Link auf das Tool generiert wird und ein Eintrag auf der Startseite erscheint, muss der Code dazu noch geschrieben werden.

Öffnen Sie dazu folgende Datei: `.../strategienavigator-frontend/src/components/platform/home/Home.tsx` und fügen Sie dort im Array auf Zeile 28 (Stand 10.2023) einen neuen Eintrag hinzu.

<table>
  <tr>
     <th>Vorgabe</th>
     <th>Beispiel </th>
  </tr>
  <tr>
     <td>
        <pre lang="typescript">
{
  id: &lt;ID aus dem Backend&gt;,
  name: "&lt;Anzeigename&gt;",
  icon: &lt;font awesome icons&gt;,
  link: "&lt;url pfad mit Slash&gt;",
  maintenance: &lt;boolean: Wartungsmodus?&gt;
}
         </pre>
     </td>
     <td>
        <pre lang="typescript">
{
    id: 7,
    name: "Test-Analyse",
    icon: faCube,
    link: "/test-analysis",
    maintenance: false
}
    </pre>
      </td>
  </tr>
</table>

Auf der Startseite erscheint dann folgender Block:<br/>

<img alt="home-block.png" src="https://github.com/ricom/toolbox-frontend/assets/43421445/a8948394-8b2c-40a1-a62b-03f2814b58c4" width="auto" height="250px">

### Eintrag in der Datenbank hinzufügen
Um einen Eintrag in der Datenbank hinzuzufügen muss das Workspace auf das [Strategienavigator-Backend](https://github.com/ricom/strategienavigator-backend) gewechselt werden.

Öffnen Sie dann die Datei `.../strategienavigator-backend/database/seeders/ToolSeeder.php` und fügen Sie im Array auf Zeile 19 (Stand 10.2023) einen neuen Eintrag hinzu.

<table>
  <tr>
     <th>Vorgabe</th>
     <th>Beispiel </th>
  </tr>
  <tr>
     <td>
        <pre lang="php">
[
  "id" => &lt;Neue ID&gt;,
  "name" => "&lt;Anzeigename&gt;",
  "created_at" => $now,
  "updated_at" => $now
],
         </pre>
     </td>
     <td>
        <pre lang="php">
[
  "id" => 9,
  "name" => "Test-Analyse",
  "created_at" => $now,
  "updated_at" => $now
],
    </pre>
      </td>
  </tr>
</table>

Der Seeder muss nun noch ausgeführt werden. Manövrieren Sie dazu mit der Kommandozeile in den Ordner `.../strategienavigator-backend` und führen Sie folgenden Befehl aus:

```shell
php artisan migrate:persistClients
```

Nun haben Sie erfolgreich ein neues Tool erstellt.

***

**_Sämtlicher Beispielcode kann im Ordner [`.../src/components/tools/test-analysis`](../tree/dev/src/components/tools/test-analysis) gefunden werden!!!_**
