# Rapport 

## Formulaire
Créé dans `src/Form/Type/AddToCartType.php`  
Contient :
- `quantity` : choisir la quantité
- `color` : choisir la couleur  
Avec un bouton pour ajouter au panier.

## Contrôleur
Dans `src/Controller/ProductController.php`  
- Route `/product`  
- Récupère et valide le formulaire  
- Transmet les données à la vue

## Vue Twig
Dans `templates/product/show.html.twig`  
- Affiche le produit : image, prix, description   

## Style
- Utilisation de Bootstrap 5 pour un design moderne  
- `custom_form.html.twig` permet de personnaliser certains champs 

## Configuration
Dans `config/packages/twig.yaml` :  

```yaml
form_themes: ['bootstrap_5_layout.html.twig', 'form/custom_form.html.twig']
