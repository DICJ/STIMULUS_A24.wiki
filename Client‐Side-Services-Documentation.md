## Aperçu
[Voir la vidéos sur les services](https://youtu.be/q3hQmQmli2Y)

Le service côté client dans une application hébergée Blazor WebAssembly Core est responsable de la gestion des opérations CRUD (créer, lire, mettre à jour, supprimer) pour diverses entités de données.Cette documentation fournit un exemple de mise en œuvre d'une interface générique et d'un service spécifique pour gérer Devis.

### Interface générique

L'interface générique, `ImodelService <T>`, définit un ensemble d'opérations communes que tout service d'entité de données doit implémenter.Il fournit un contrat pour effectuer des actions telles que la création, la lecture, la mise à jour et la suppression des entités de données.
```csharp
using GDPC.Shared.Models.DTOs;
using GDPC.Shared.Models.Entities;

namespace GDPC.Client.Services
{
    public interface IModelService<T>
    {
        Task<APIResponse<T>> Create(T item);
       
        Task<APIResponse<T>> Get(int id);
       
        Task<APIResponse<IEnumerable<T>>> GetAll();

        Task<APIResponse<IEnumerable<T>>> GetFromParentId(int id);
        
        Task<APIResponse<T>> Update(int id, T item);
       
        Task<APIResponse<bool>> Delete(int id);
    }
}
```
### Exemple de service: DevisService

La classe «DevisService» est une implémentation concrète de l'interface de service générique pour gérer les entités Devis.Il utilise des demandes HTTP pour interagir avec les points de terminaison API (contrôleurs) pour Devis.
```csharp
using GDPC.Shared.Models.DTOs;
using GDPC.Shared.Models.Entities;
using Radzen;
using System.Net.Http.Json;

namespace GDPC.Client.Services.DevisService
{
    public class DevisService : IModelService<Devis>
    {
        private readonly HttpClient _httpClient;
      
        public DevisService(HttpClient httpClient) 
        {
            _httpClient = httpClient;
        }

        public async Task<APIResponse<Devis>> Create(Devis devis)
        {
            var result = await _httpClient.PostAsJsonAsync<Devis>("api/Devis/Create", devis);
            return await result.Content.ReadFromJsonAsync<APIResponse<Devis>>();
        }

        public async Task<APIResponse<Devis>> Get(int id)
        {
            var result = await _httpClient.GetFromJsonAsync<APIResponse<Devis>>($"api/Devis/Fetch/{id}");
            return result;
        }

        public async Task<APIResponse<IEnumerable<Devis>>> GetAll()
        {
            var result = await _httpClient.GetFromJsonAsync<APIResponse<IEnumerable<Devis>>>("api/Devis/Fetch/All");
            return result;
        }

        public async Task<APIResponse<Devis>> Update(int id, Devis devis)
        {
            var result = await _httpClient.PutAsJsonAsync($"api/Devis/Update/{id}", devis);
            return await result.Content.ReadFromJsonAsync<APIResponse<Devis>>();
        }

        public async Task<APIResponse<bool>> Delete(int id)
        {
            var result = await _httpClient.DeleteAsync($"api/Devis/Delete/{id}");
            return await result.Content.ReadFromJsonAsync<APIResponse<bool>>();
        }

        public Task<APIResponse<IEnumerable<Devis>>> GetFromParentId(int id)
        {
            throw new NotImplementedException();
        }
    }
}
```

## Comment utiliser DevisService

Pour utiliser le «DevisService» pour gérer les entités Devis dans votre application Blazor, suivez ces étapes:

* **Injection de dépendance**:Enregistrez le `DevisService` dans le conteneur d'injection de dépendance de votre application.Vous pouvez le faire dans votre fichier `programme.cs`.

```csharp
using GDPC.Client;

// Add using for service
using GDPC.Client.Services;
using GDPC.Client.Services.ActiviteApprentissageService;
using GDPC.Client.Services.CompetenceService;
using GDPC.Client.Services.ContexteRealisationService;
using GDPC.Client.Services.CriterePerformanceCompetenceService;
using GDPC.Client.Services.CriterePerformanceElementService;
using GDPC.Client.Services.DepartementService;
using GDPC.Client.Services.DevisService;
using GDPC.Client.Services.ElementCompetenceService;
using GDPC.Client.Services.PrecisionService;
using GDPC.Client.Services.ProgrammeService;
using GDPC.Client.Services.UtilisateurService;

//...

builder.Services.AddScoped(sp => new HttpClient { BaseAddress = new Uri(builder.HostEnvironment.BaseAddress) });

// Dependency Injection
builder.Services.AddScoped<IModelService<ActiviteApprentissage>, ActiviteApprentissageService>();
builder.Services.AddScoped<IModelService<Competence>, CompetenceService>();
builder.Services.AddScoped<IModelService<ContexteRealisation>, ContexteRealisationService>();
builder.Services.AddScoped<IModelService<CriterePerformanceCompetence>, CriterePerformanceCompetenceService>();
builder.Services.AddScoped<IModelService<CriterePerformanceElement>, CriterePerformanceElementService>();
builder.Services.AddScoped<IModelService<Departement>, DepartementService>();
builder.Services.AddScoped<IModelService<Devis>, DevisService>();
builder.Services.AddScoped<IModelService<ElementCompetence>, ElementCompetenceService>();
builder.Services.AddScoped<IModelService<Precision>, PrecisionService>();
builder.Services.AddScoped<IModelService<Programme>, ProgrammeService>();
builder.Services.AddScoped<IModelService<Utilisateur>, UtilisateurService>();

//...

```

***

* **Injecter le service**: Dans vos composants ou pages de blazor, injectez le `DevisService` via l'injection de constructeur.

* **Invoquez des méthodes de service**: Vous pouvez utiliser les méthodes de service pour interagir avec les entités Devis.Par exemple:

```csharp
@using GDPC.Client.Services;
@using GDPC.Shared.Models.Entities
@using GDPC.Client.Services.DevisService
@using System.Text.Json;
@using System.Net;
@using Radzen.Blazor;
@using Radzen;
@using GDPC.Client.Shared.DataGrid;

// Inject the Service
@inject IModelService<Devis> DevisService

@page "/"

<div class="mainGrid">
    <InlineGrid T="Devis" data="devisList" count="count" isLoading="isLoading" OnLoadData="LoadData" gridTitle="Gestionnaire des Devis" />
</div>

@code {
    private RadzenDataGrid<Devis> devisGrid;
    private IEnumerable<Devis> devisList;
    private bool isLoading;
    private int count;

    protected override async Task OnInitializedAsync()
    {
        await base.OnInitializedAsync();

        devisList = Enumerable.Empty<Devis>().ToList();

        await LoadData();
    }

    private async Task LoadData()
    {
        isLoading = true;

        try
        {
		    // Invoke Service Methods
            var result = await DevisService.GetAll();

            devisList = result.Data.AsODataEnumerable().ToList();
            devisList = devisList.OrderByDescending(d => d.Annee).ToList();

            count = devisList.Count();
        }
        catch (Exception ex)
        {
            Console.WriteLine(ex);
        }

        isLoading = false;
    }
}
```