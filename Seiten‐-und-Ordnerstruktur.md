## Seitenstruktur

Die meisten Funktionen wurden mit Hilfe von [Modalen](https://getbootstrap.com/docs/4.0/components/modal/) in der Webseite implementiert. Das bedeutet, dass keine neuen URLs benötigt werden um auf eine neue Website zu verweisen. Dies ist z.B. beim Importieren und Exportieren eines Tools gemacht worden.

Ansonsten sind folgende URL's vorhanden:

```mermaid
%%{
  init: {
    "theme": "neutral",
    "fontFamily": "monospace",
    "flowchart": {
      "htmlLabels": true,
      "curve": "linear"
    }
  }
}%%
flowchart LR
  /["Startseite\n<i>/</i>"]
  /2["Startseite\n<i>/</i>"]

 subgraph auth ["Authentifiziert"]
  direction LR
  settings["Einstellungen\n<i>/settings</i>"]
  logout["Abmelden\n<i>/logout</i>"]
  profil["Mein Profil\n<i>/my-profile</i>"]

  subgraph tools ["Analysen (Tools)"]
   thome["ToolHome\n<i>/&lt;toollink&gt;</i>"]
   anew["Neue Analyse\n<i>/&lt;toollink&gt;/new</i>"]
   save["Speicherstand\n<i>/&lt;toollink&gt;/&lt;ID&gt;</i>"]

   thome-->anew
   anew-->save
   thome-->save
  end

  email2[["Email"]]

  subgraph invites ["Einladungen zum Speicherstand annehmen"]
   invID["Einladung mit ID\n<i>/invite/&lt;sharedSaveID&gt;</i>"]
   invToken["Einladung mit Token\n<i>/invite/&lt;token&gt;</i>"]
  end

  email2-->|Einladungslink|invID & invToken
 end

 subgraph pages ["Statische Seiten"]
   direction LR
   about["Über uns\n<i>/about-us</i>"]
   impressum["Impressum\n<i>/legal-notice</i>"]
   data["Datenschutz\n<i>/data-privacy</i>"]
  end

 subgraph noAuth ["Nicht Authentifiziert"]
  register["Registrieren\n<i>/register</i>"]
  login["Anmelden\n<i>/about-us</i>"]
    
  email[["Email"]]
  emailV["E-Mail verifizieren\n<i>/verify-email/&lt;token&gt;</i>"]

  subgraph password ["Passwort zurücksetzen"]
   resetPW["Passwort zurücksetzen\n<i>/reset-password</i>"]
   resetPWToken["Passwort zurücksetzen\nbestätigen\n<i>/reset-password</i>"]
  end


  email-->|Link|resetPWToken
  email-->|Link|emailV
  login-->resetPW
 end
 
 subgraph errors ["Errorpages"]
  ex[[Exception]]
  error["Errorpage\n<i>/error/&lt;code&gt;</i>"]  
  ex-->|catch|error  
 end


  /-->register
  /-->login
  /~~~email
  /-->about
  /-->impressum
  /-->data

  /2-->logout
  /2-->profil
  /2-->settings
  /2-->thome
  /2~~~email2
  /2~~~ex
```

## Ordnerstruktur
Im Strategienavigator wurde eine ordentliche und sinnvolle Ordnerstruktur implementiert. So lassen sich CSS-Dateien, JSX-Dateien und Dateien, welche sich logisch abgrenzen, leicht wiederfinden.

Grob betrachtet ist folgende Ordnerstruktur vorhanden:

```shell
.../strategienavigator-frontend/
├───cypress                           <-- Hier werden die Cypress-Tests abgelegt
├───docs                              <-- TypeDoc-Dokumentation
├───node_modules                      <-- NPM-Packages
├───public                            <-- index.html und favicons
├───screenshots                       <-- Sämtliche Screenshots für Doku usw.
└───src                               <-- Sämtlicher Sourcecode
    ├───components                       <-- Enthält sämtliche Seitenfunktionalität
    │   ├───platform                     <-- Hier werden alle Statischen Seiten und HTML-Bausteine abgelegt
    │   └───tools                        <-- Hier werden alle Tools abgelegt
    │       ├───template-analysis           <-- Analyse als Vorlage (Kann kopiert werden)
    │       └───test-analysis               <-- Beispielanalyse
    │           ├───export                     <-- Enthält die Export-Funktionen für das Tool
    │           ├───extraWindow                <-- Enthält die Funktionen für das ExtraWindow
    │           ├───import                     <-- Enthält die Import-Funktionen für das Tool
    │           └───steps                      <-- Hier werden alle Toolschritte abgelegt
    ├───general-components               <-- Enthält sämtliche API Funktionalität, welche für die gesamte Seite genutzt werden
    │   ├───API                             <-- Alle API-Calls fürs Backend
    │   └───Tool                            <-- Sämtliche Toolfunktionalität
    |   Datastructures.tsx               <-- Sämtliche Datenstrukturen die für die Backend-Calls benutzt werden
    |   Permissions.ts                   <-- Berechtigungen für die Kollaborationsfunktionalität
    └───scss                             <-- Alle SCSS-Dateien fürs Styling
    index.tsx                            <-- Startpunkt des Skriptes (Routing)
    themes.scss                          <-- SCSS-Themes (Darkmode & Lightmode)
.env                                  <-- Environment-Variablen
cypress.config.ts                     <-- Cypress-Konfiguration
package.json                          <-- NPM-Packages Konfiguration
tsconfig.json                         <-- Typescript Konfiguration
typedoc.json                          <-- TypeDoc Konfiguration
```

