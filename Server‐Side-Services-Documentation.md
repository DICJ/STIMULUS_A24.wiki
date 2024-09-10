# Services côté serveur dans Blazor WebAssembly Core Hosted Applications

Dans une application hébergée Blazor WebAssembly Core, vous avez la possibilité d'utiliser des services côté serveur pour effectuer diverses tâches et interagir avec le serveur.Cela fournit un moyen pratique de séparer la logique côté client et côté serveur, ce qui rend votre application plus organisée et maintenable.

## Que sont les services côté serveur?

Les services côté serveur sont des classes ou des composants qui s'exécutent sur le serveur et sont accessibles à partir du client Blazor WebAssembly.Ces services sont généralement utilisés pour des tâches telles que la récupération des données, l'authentification, l'autorisation et la logique métier.Ils aident à décharger les opérations liées au serveur et fournissent une API propre à l'application côté client pour interagir avec le serveur.
## Avantages des services côté serveur

- **Séparation des préoccupations:** Les services côté serveur aident à maintenir une séparation claire entre le côté serveur et la logique côté client, ce qui rend votre base de code plus organisée et maintenable.

- **Réutilisabilité:** Vous pouvez réutiliser le même service dans plusieurs composants, en évitant la duplication de code et en garantissant la cohérence.

- **Testabilité:** Les services côté serveur peuvent être facilement testés unitaires, vous permettant d'assurer la fiabilité de votre logique côté serveur.

- **Sécurité:** En encapsulant la logique côté serveur dans les services, vous pouvez contrôler et sécuriser l'accès aux opérations sensibles.
## Exemple

### **Interface: `IDevisService`**

L'interface `idevisservice` définit le contrat de gestion des opérations liées à Devis.Il comprend des méthodes de création, de récupération, de mise à jour et de suppression des éléments Devis.Chaque méthode renvoie un «apirsonse» contenant le résultat et le code d'état.
```csharp
using GDPC.Shared.Models.DTOs;
using GDPC.Shared.Models.Entities;

namespace GDPC.Server.Services.DevisService
{
    public interface IDevisService 
    {
        Task<APIResponse<Devis>> CreateDevis(Devis devis);
        Task<APIResponse<Devis>> GetDevis(int id);
        Task<APIResponse<IEnumerable<Devis>>> GetAllDevis();
        Task<APIResponse<Devis>> UpdateDevis(int id, Devis devis);
        Task<APIResponse<bool>> DeleteDevis(int id);
    }
}
```

### **Services: `DevisService`**

La classe `DevisService` implémente l'interface `idevisservice`.Il fournit l'implémentation réelle pour la création, la récupération, la mise à jour et la suppression des enregistrements Devis à l'aide du `GDPCContext`.
```csharp
using GDPC.Server.Data;
using GDPC.Shared.Models.DTOs;
using GDPC.Shared.Models.Entities;
using Microsoft.EntityFrameworkCore;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;

namespace GDPC.Server.Services.DevisService
{
    public class DevisService : IDevisService
    {
        private readonly GDPCContext gDPCContext;

        public DevisService(GDPCContext gDPCContext)
        {
            this.gDPCContext = gDPCContext;
        }

        // ... (Methods for creating, retrieving, updating, and deleting Devis)

    }
}

```
### **Methods**
`CreatedEvish`
> Crée un nouveau `Devis` enregistrer et renvoie un `APIResponse` contenant le créé `Devis` ou un message d'erreur.
```csharp
Task<APIResponse<Devis>> CreateDevis(Devis devis)
```

`GetDevis`
> Récupère un`Devis`Enregistrement par son `id`et renvoie un `APIResponse` contenant le`Devis`ou un message d'erreur.
```csharp
Task<APIResponse<Devis>> GetDevis(int id)
```

`GetAllDevis`
>Récupère tout`Devis`enregistre et renvoie un `APIResponse` contenant une liste de `Devis` ou un message d'erreur.
```csharp
Task<APIResponse<IEnumerable<Devis>> GetAllDevis()
```

`UpdateDevis`
> Met à jour un existant `Devis` Enregistrer avec le donné `id` et renvoie un`APIResponse` contenant la mise à jour `Devis` ou un message d'erreur.
```csharp
Task<APIResponse<Devis>> UpdateDevis(int id, Devis devis)
```

`DeleteDevis`
> Supprime un`Devis` Enregistrement par son`id` et renvoie un`APIResponse` indiquant le succès ou l'échec.
```csharp
Task<APIResponse<bool>> DeleteDevis(int id)
```
### **Usage**
Vous pouvez utiliser le DevisService et son interface iDevisService pour interagir avec les entités Devis dans votre application hébergée Blazor WebAssembly Core.

**Program : `Program.cs`**
```csharp
using Microsoft.AspNetCore.ResponseCompression;
using Microsoft.EntityFrameworkCore;
using GDPC.Server.Data;
// Add Reference for DevisService
using GDPC.Server.Services.DevisService;

//...

builder.Services.AddDbContextPool<GDPCContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("GDPCConnection")));

// Add service scope
builder.Services.AddScoped<IDevisService, DevisService>();

var app = builder.Build();

//...

```

## Conclusion

Les services côté serveur dans une application hébergée de base WebAssembly Blazor sont essentiels pour gérer les tâches liées au serveur et maintenir une architecture propre.En créant et en utilisant ces services, vous pouvez améliorer l'organisation et l'efficacité de votre application.

N'oubliez pas de configurer soigneusement vos services, de mettre en œuvre une autorisation appropriée et de tirer le meilleur parti de la séparation des préoccupations qu'ils fournissent.

Pour plus d'informations et d'exemples, reportez-vous à la [documentation Blazor] officielle (https://docs.microsoft.com/en-us/aspnet/core/blazor).

N'hésitez pas à personnaliser cette documentation en fonction de vos besoins spécifiques, et n'oubliez pas de remplacer "MyServerService" et "GetData" par les noms réels de votre service et de vos méthodes.

