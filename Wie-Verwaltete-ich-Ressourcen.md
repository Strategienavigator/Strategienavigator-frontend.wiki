## Was ist der ResourceManager?
Der ResourceManager verwaltet alle Ressourcen in einem Spielstand. <br />
Auf den ResourceManager kann in allen Steps zugegriffen werden und er ermöglicht es dem Benutzer, Bilder, Dateien und mehr zu speichern.

![grafik](https://github.com/ricom/toolbox-frontend/assets/43421445/7ffa14db-b720-479d-ad35-d320f68019b0)

**`Ressourcen`**<br />
Eine Hashmap, bestehend aus einem `String, {file: File, url: string}`-Paar. Die Blobs werden hier abgelegt und können durch den Namen identifiziert werden.

**`onChanged`**<br />
Kann mit dem Namen und File aufgerufen werden. Die Methode wird dann den Eintrag in der Hashmap auf die angegebenen Werte setzen. Außerdem wird das URL-Objekt mit `URL.createObjectURL(...)` erstellt.

**`hasResource`**<br />
Prüft, ob der Eintrag bereits in der Ressourcen-Hashmap existiert. Äquivalent zu `Map.has(...)`

**`getData`**<br />
Gibt den Blob des Eintrags zurück.

**`getBlobURL`**<br />
Gibt die Blob-URL des Eintrags zurück, der mit `URL.createObjectURL(...)` erstellt wurde. 

## Wie kann ich auf den resourceManager zugreifen?
Sie können auf den ResourceManager über die Props zugreifen, wenn Sie sich in einem Step befinden. Zum Beispiel:<br /> 
![grafik](https://github.com/ricom/toolbox-frontend/assets/43421445/fe96d621-f808-44d8-a199-fed0918a2fb5)

Wenn Sie sich innerhalb einer StepDefinition befinden, können Sie auf die Ressourcen des ResourceManagers mit den Funktionen `deleteData(...)` und `validateData(...)` zugreifen. Siehe Bild<br />
![grafik](https://github.com/ricom/toolbox-frontend/assets/43421445/aa883bfc-e649-44d7-8047-38c1935b8f8e)

## Wie verwende ich den resourceManager?
### Eine Ressource validieren (Datei)
Eine Ressource kann mit der Methode `validateData(...)` in der StepDefinition validiert werden. Mit der Funktion `validateFile(...)` können Sie eine Datei validieren, indem Sie einen bestimmten Typ und eine bestimmte Größe angeben. Es wird auch überprüft, ob eine Datei leer ist oder nicht. Zum Beispiel:<br />
![grafik](https://github.com/ricom/toolbox-frontend/assets/43421445/f90f4e78-323d-4f79-810e-317bb80cbca6)

Es wird dann ein Objekt zurückgegeben, das die überprüften Informationen enthält.

### Hinzufügen einer Ressource (onChange)
Fügen Sie einen onChange-Listener zum File-Input innerhalb des JSX-Codes hinzu. Dann mit `this.props.resourceManager.onChanged(...)` die Informationen wie folgt übergeben:<br />
![grafik](https://github.com/ricom/toolbox-frontend/assets/43421445/746ce45f-6251-494d-a5b5-0ddb4d068cac)

### Anzeigen einer Ressource
Mit `this.props.resourceManager.getBlobURL(...)` können Sie eine bestimmte Ressource anzeigen. Der generierte String kann dann an ein Image-Tag innerhalb des HTML übergeben werden. Wenn Sie eine Bildvorschau wünschen, fügen Sie einfach ein `this.forceUpdate()` hinzu, nachdem Sie den onChange des ResourceManagers aufgerufen haben. Auf diese Weise kann eine Bildressource in Kombination mit `getBlobURL()` angezeigt werden.

### Löschen einer Ressource
Um eine Ressource zu löschen, müssen Sie einfach mit `this.props.resourceManager.resources` auf die Hashmap zugreifen und dann `...resources.delete(<Name>)` ausführen. Dieses Szenario ist typisch für einen Step Reset. Wenn die Speicherung dann gespeichert wird, wird die Ressource gelöscht.

Beispiel:<br />
![grafik](https://github.com/ricom/toolbox-frontend/assets/43421445/aaed27a9-71ae-43c6-9a2e-882d6ad1f06c)


***

**_Sämtlicher Beispielcode kann im Ordner [`.../src/components/tools/test-analysis`](../tree/dev/src/components/tools/test-analysis) gefunden werden!!!_**


