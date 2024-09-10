# Blazor WebAssembly Core Hosted Application Controllers

[Voir la vidéos sur les services](https://youtu.be/q3hQmQmli2Y)

Dans une application hébergée Core Blazor WebAssembly Core, les contrôleurs jouent un rôle crucial dans la gestion des demandes HTTP et la fourniture de points de terminaison `services côté client` Composants du blazor pour interagir avec le `services côté serveur`. Cette documentation vous guidera dans la création et le travail avec des contrôleurs dans votre application.

## 1. Bases du contrôleur

Les contrôleurs d'une application hébergée de base WebAssembly Blazor sont similaires aux contrôleurs de noyau ASP.NET.Ils gèrent les demandes HTTP entrantes, effectuent les opérations nécessaires et retournent les réponses.Dans cette architecture, l'application Blazor WebAssembly réside sur le côté client, tandis que le côté serveur héberge les contrôleurs API.

## 2. Création d'un contrôleur

Pour créer un contrôleur dans votre projet hébergé Blazor WebAssembly Core, suivez ces étapes:

* Dans le projet côté serveur, créez un nouveau dossier (contrôleurs) pour organiser vos contrôleurs.
* À l'intérieur du dossier des contrôleurs, ajoutez une nouvelle classe.Voici un exemple de contrôleur simple:

```csharp
using Microsoft.AspNetCore.Mvc;

[Route("api/[controller]")]
[ApiController]
public class SampleController : ControllerBase
{
    [HttpGet]
    public IActionResult Get()
    {
        return Ok("This is a sample controller endpoint.");
    }
}
```
* L'attribut [Route ("" API / [Controller] ")] définit l'itinéraire de base pour le contrôleur.Dans ce cas, il serait accessible à / API / échantillon.

## 3. Routage et points de terminaison

* Blazor WebAssembly Core Hosted Applications Utilisez le routage pour cartographier les URL vers les actions du contrôleur.Vous pouvez configurer des itinéraires à l'aide d'attributs comme [httpget], [httppost], etc. par exemple:

```csharp
[HttpGet("example/{id}")]
public IActionResult ExampleAction(int id)
{
    // Logique d'action du contrôleur ici
}

```

* Cette action est accessible sur / api / échantillon / exemple / 42, où 42 est la valeur du paramètre ID.

## 4. Actions du contrôleur

Les actions du contrôleur sont des méthodes à l'intérieur d'une classe de contrôleur.Ils effectuent des opérations spécifiques et renvoient les résultats au client.

Voici un exemple d'une action qui renvoie une réponse:

```csharp
 [HttpGet("Fetch/{id}")]
 public async Task<IActionResult> GetDevis(int id)
 {
     var response = await devisService.GetDevis(id);
     return StatusCode(response.StatusCode, response);
 }
```
- `[httpget (" fetch / {id} ")]`: Il s'agit d'un attribut spécifiant que cette action est pour gérer les demandes de GET HTTP.Il définit également un itinéraire pour l'action.Dans ce cas, il est configuré pour répondre aux demandes au format `/ fetch / {id}`, où `{id}` est un paramètre qui peut être passé dans l'URL.

- `Tâche asynchrone publique <IActionResult> GetDevis (int id)`: Il s'agit de la signature de la méthode pour l'action.Il s'agit d'une méthode publique nommée «Getdevis» qui prend un paramètre entier `id».La méthode renvoie une `tâche <IActionResult> ', indiquant qu'il s'agit d'une méthode asynchrone et renverra un objet qui représente une réponse HTTP.

- `Var Response = Await DevisService.getDevis (ID);`: Dans cette ligne, il appelle une méthode asynchrone nommée `GetDevis» sur l'objet `DevisService».Cette méthode est attendue, ce qui signifie qu'elle s'exécute de manière asynchrone, ce qui fait probablement une opération à distance ou longue pour récupérer des données liées à «ID» fournie.

- `return statuscode (Response.Staturcode, Response);`: Cette ligne construit une réponse HTTP.Il renvoie une réponse avec un code d'état basé sur `Response.statuscode`, qui est probablement déterminé par le résultat de l'appel` DevisService.getDevis ».L'objet de réponse est renvoyé comme le contenu de la réponse.

En résumé, cette action de contrôleur est conçue pour gérer les demandes de GET HTTP à une URL avec le format `/ fetch / {id}." Il invoque une méthode de service asynchrone (`DevisService.getDevis`)«Fourni dans l'URL, puis il construit une réponse HTTP avec le code d'état approprié et les données récupérées dans le corps de réponse.Cette réponse est ce que le client reçoit lors de la demande de GET à ce point de terminaison.
## 5. Conclusion

Avec ces bases, vous pouvez créer et travailler avec des contrôleurs dans une application hébergée Blazor WebAssembly Core.Les contrôleurs servent de pont entre votre application Blazor côté client et l'API côté serveur, permettant la communication et l'échange de données.
