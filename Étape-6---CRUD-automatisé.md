Ajouter un nouveau contrôleur, en choisissant le template **MVC Controller with views using Entity Framework**.

L'objectif est de générer un contrôleur avec toutes les actions et vues nécessaires pour pouvoir effectuer les opérations CRUD sur la table des recettes.

Par CRUD, on entend Create, Read, Update, Delete.

![Step  6 - 1](https://github.com/mrrenaud/MIC-Cookbook-Web/raw/master/resources/images/6-1.jpg)

![Step  6 - 2](https://github.com/mrrenaud/MIC-Cookbook-Web/raw/master/resources/images/6-2.jpg)

Renseignez le modèle pour lequel vous souhaitez générer des contrôleurs (Recipe) et le contexte dans lequel on peut trouver ce modèle (CookBookContext).

![Step  6 - 3](https://github.com/mrrenaud/MIC-Cookbook-Web/raw/master/resources/images/6-3.jpg)

Mettez à jour la vue Index

```csharp
@model IEnumerable<Mic.CookBook.Web.Models.Recipe>

@{
    ViewData["Title"] = "Index";
}

<p>
    <a asp-action="Create">Créer une nouvelle recette</a>
</p>

<table class="table">
    <thead>
    <tr>
        <th>
            @Html.DisplayNameFor(model => model.Name)
        </th>
        <th>
            @Html.DisplayNameFor(model => model.Image)
        </th>
        <th>
            @Html.DisplayNameFor(model => model.Category)
        </th>
        <th></th>
    </tr>
    </thead>
    <tbody>
    @foreach (var item in Model)
    {
        <tr>
            <td>
                @Html.DisplayFor(modelItem => item.Name)
            </td>
            <td>
                <img src="@item.Image" style="max-width: 50px;" />
            </td>
            <td>
                @Html.DisplayFor(modelItem => item.Category)
            </td>
            <td>
                <a asp-action="Edit" asp-controller="Recipes" asp-route-id="@item.Id" asp-route-name="@item.Name" asp-area="Administration" class="btn btn-info">Modifier</a>
                <a asp-action="Delete" asp-controller="Recipes" asp-route-id="@item.Id" asp-route-name="@item.Name" asp-area="Administration" class="btn btn-danger">Supprimer</a>
            </td>
        </tr>
    }
    </tbody>
</table>
```


[Précédent](https://github.com/mrrenaud/MIC-Cookbook-Web/wiki/%C3%89tape-5---Area-&-Administration)
[Suivant](https://github.com/mrrenaud/MIC-Cookbook-Web/wiki/%C3%89tape-7---T%C3%A9l%C3%A9chargement-d'image)