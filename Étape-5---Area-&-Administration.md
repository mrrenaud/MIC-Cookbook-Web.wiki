Les **Area** permettent de créer une nouvelle hiérarchie dans nos routes, comme une sorte de sous-site.

C'est très utile pour séparer des grandes parties, comme par exemple celle réservée à l'administration.

En faisant une Area *Administration*, nous allons pouvoir définir de nouvelles routes et, plus tard, réserver l'ensemble de cette partie à des utilisateurs reconnus et ayant un rôle d'administrateur.

# Ajoutez une nouvelle Area

![Step  5 - 1](https://github.com/mrrenaud/MIC-Cookbook-Web/raw/master/resources/images/5-1.jpg)

![Step  5 - 2](https://github.com/mrrenaud/MIC-Cookbook-Web/raw/master/resources/images/5-2.jpg)

Cette Area permet de créer une nouvelle hiérarchie de contrôleurs et de vues.

![Step  5 - 3](https://github.com/mrrenaud/MIC-Cookbook-Web/raw/master/resources/images/5-3.jpg)

Notez l'attribut Area sur le contrôleur qui permet d'indiquer que ce contrôleur ne sera accessible qu'au sein de l'area **Administration**.

Cela permet d'éviter toute ambiguïté, puisqu'il existe déjà un HomeController accessible via la route par défaut.


```csharp
[Area("Administration")]
public class HomeController : Controller
{
    public IActionResult Index()
    {
        return View();
    }
}
```

[Précédent](https://github.com/mrrenaud/MIC-Cookbook-Web/wiki/%C3%89tape-4---WebApi) &mdash; [Suivant](https://github.com/mrrenaud/MIC-Cookbook-Web/wiki/%C3%89tape-6---CRUD-automatis%C3%A9)