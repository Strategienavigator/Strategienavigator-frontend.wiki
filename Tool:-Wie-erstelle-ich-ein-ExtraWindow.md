## Was ist ein ExtraWindow?
Ein ExtraWindow wird in einem `StepableTool` in einem beliebten Schritt implementiert. Es ist möglich pro Schritt maximal ein ExtraWindow hinzuzufügen. Das ExtraWindow wird rechts unter der Schrittauswahl platziert und kann dazu genutzt werden Informationen kompakt zusammenzufassen und darzustellen.

Ein ExtraWindow kann folgend aussehen:

<img alt="Persona.png" src="https://github.com/ricom/toolbox-frontend/assets/43421445/ce2758b4-27c2-4214-830c-f3bf9c4fe6bd" width="auto" height="510px">

## Wie binde ich ein ExtraWindow in einem Tool ein?
Zu erst muss ein Schritt gewählt werden wo das ExtraWindow platziert werden soll. Ist man sich dies im klaren, dann kann zu erst im Ordner `extraWindow` eine neue Datei (Klasse) angelegt werden. Diese Klasse muss aus `ExtraWindowComponent` erben. 

Geben Sie dort als Typparameter die Values und den State an:

```javascript
class ... extends ExtraWindowComponent<ValuesInterface, {}> { ...
```

Falls keine render-Methode vorhanden sein sollte, erstellen Sie diese. Dort wird der JSX-Content des ExtraWindows ausgegeben. Über die Props hat man hier Zugriff auf das Verknüpfte Tool, die aktuellen Speicherstanddaten, den Steuerungscontroller der Schrittkomponente und den [ResourcenManager](./Wie-Verwaltete-ich-Ressourcen):

<img alt="Persona.png" src="https://github.com/ricom/toolbox-frontend/assets/43421445/932ddf43-fca8-460c-8065-ebf3543ebcc3" width="auto" height="190px"><br/>

In der `StepDefinition` dieses Schrittes muss nun noch das ExtraWindow deklariert werden. Dies wird gemacht in dem als Klassenvariable die Variable `extraWindow` mit dem Typ `ExtraWindowDefinition<ValueInterface>` deklariert werden. Nun muss diese Variable noch im Konstruktor initialisiert werden. 

Dies kann zum Beispiel folgend geschehen:

```javascript
class TestSubsteps implements StepDefinition<TestAnalysisValues>, StepDataHandler<TestAnalysisValues> {
    form: FunctionComponent<StepProp<TestAnalysisValues>> | ComponentClass<StepProp<TestAnalysisValues>>;
    id: string;
    title: string;
    dataHandler: StepDataHandler<TestAnalysisValues>;
    extraWindow: ExtraWindowDefinition<TestAnalysisValues>;

    constructor() {
        this.id = "test-step";
        this.title = "1. Schritt";
        this.dataHandler = this;
        this.form = TestStepComponent;
        this.extraWindow = {
            displayName: "SubSteps",
            extraWindowComponent: TestStepExtraWindow,
        };
    }

...
```

**Fertig!** 

Dass ExtraWindow sollte nun im gewünschten Schritt angezeigt werden.

***

**_Sämtlicher Beispielcode kann im Ordner [`.../src/components/tools/test-analysis`](../tree/dev/src/components/tools/test-analysis) gefunden werden!!!_**
