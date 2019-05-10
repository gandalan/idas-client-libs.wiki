**Vorbedingung:** Gandalan.IDAS.WebAPI.Client und Gandalan.IDAS.WebAPI.Data sind eingebunden

**API-Doku:** http://bf-dev-1.gandalan.de/Help

**AppToken** für Ihre Anwendung muss vorliegen 

```csharp
public static Guid MyAppToken { get; private set; } = new Guid("{XXXX-XXXX-XXXX-XXXX-XXXX}");
```

**Intialisierung:**
```csharp
var apiSettings = new WebApiSettings() 
{
    Url = "https://<servername>",
    AppToken = AppToken,
    UserName = "<benutzername>",
    Passwort = "<passwort>"
};
```

**Verwendung**:
```csharp
var routinen = new ArtikelWebRoutinen(apiSettings);
try
{
    // Warengruppen mit Artikeln holen
    var warenGruppen = routinen.GetAll();
    // einen Artikel speichern
    var artikel = new KatalogArtikelDTO() { ... };
    routinen.SaveArtikel(artikel);
}
catch (Exception ex)
{
    // do something
}
```