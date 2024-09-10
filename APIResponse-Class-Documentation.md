# APIResponse<T> Class Documentation

[Voir la vidéos sur les services](https://youtu.be/q3hQmQmli2Y)

## Aperçu
La classe `apiResponse <T>` est un objet générique de transfert de données (DTO) utilisé pour encapsuler les réponses des points de terminaison de l'API.Il est conçu pour fournir une structure cohérente pour les réponses API, y compris la charge utile des données, le code d'état et un message.

```csharp
Class Definition
namespace GDPC.Shared.Models.DTOs
{
    public class APIResponse<T>
    {
        public T? Data { get; set; }
        public int StatusCode { get; set; }
        public string Message { get; set; }

        public APIResponse()
        {
            Data = default(T);
            StatusCode = 200;
            Message = string.Empty;
        }

        public APIResponse(T data, int statusCode, string message)
        {
            Data = data;
            StatusCode = statusCode;
            Message = message;
        }
    }
}
```

## Propriétés

- **Données**:
  - Type: type générique `T`
  - Description: représente la charge utile de données principale de la réponse API.Il peut contenir tout type de données comme spécifié lors de l'instanciation de classe.
  - Valeur par défaut:`default(T)`

- **StatusCode**:
  - Type: `int`
  - Description: représente le code d'état HTTP de la réponse de l'API.Il indique le succès ou la défaillance de l'opération.La valeur par défaut est définie sur 200 pour une réponse réussie.

- **Message**:
  - Type: `string`
  - Description: Un message textuel associé à la réponse de l'API.Il peut être utilisé pour fournir des informations supplémentaires sur le résultat de l'opération.La valeur par défaut est une chaîne vide.
## Constructeurs

- **Default Constructor**:
  - Description: Initialise une nouvelle instance de la classe `apiResponse <T>` avec des valeurs par défaut.Les données sont définies sur la valeur par défaut du type générique, StatusCode est défini sur 200 et le message est une chaîne vide.

- **Constructeur paramétré**:
  - **Paramètres**:
    - `T data`: La charge utile des données à inclure dans la réponse.
    - `int statusCode`:Le code d'état HTTP.
    - `string message`: Un message pour décrire la réponse.
  - Description: Initialise une nouvelle instance de la classe `apiResponse <T>` avec les données spécifiées, le code d'état et le message.

## usage
Vous pouvez utiliser le`APIResponse<T>`classe pour structurer les réponses renvoyées par vos points de terminaison API.Par exemple:

```csharp
// Créer une réponse réussie avec des données
var response = new APIResponse<string>("Hello, World!", 200, "La demande a réussi");

// Création d'une réponse par défaut (code d'état 200 sans données et message vide)
var defaultResponse = new APIResponse<string>();
```
# Pourquoi devriez-vous l'utiliser

La classe `apiResponse <T>` favorise la cohérence et simplifie la structure des réponses de l'API, ce qui facilite le travail et la compréhension des données renvoyées par votre API.

## Exemples

Voici quelques exemples de la façon dont vous pourriez utiliser la classe `apirsonse <T>` dans le contexte d'une API Web:

- Renvoi d'une réponse de réussite avec les données:

```csharp
var data = new SomeData();
return new APIResponse<SomeData>(data, 200, "Données récupérées avec succès");
```

- Renvoi d'une réponse d'erreur:

```csharp
return new APIResponse<object>(null, 404, "Ressource introuvable");
```

- Renvoi d'une réponse de réussite par défaut:

```csharp
return new APIResponse<int>();
```

## Conclusion

La classe `apiResponse <T>` est un outil polyvalent pour structurer les réponses API.En encapsulant les données, les codes d'état et les messages dans un format cohérent, cela peut aider à rendre votre API plus conviviale et plus facile à travailler, à la fois pour les consommateurs d'API et les développeurs.

