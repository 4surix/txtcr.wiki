TCR (ou TXTCR), pour Text Class Request, est à la base un format de données, créé pour l'envoi de requêtes (socket) et l'enregistrement de données, avec un système pour passer de Class (Python) à Text (et inversement) facilement.

Il s'est amélioré au fil du temps, sa syntaxe a changé, il a gagné en rapidité, et voilà un **petit** aperçu de ce à quoi il ressemble actuellement :

```python
{
    "nbr_profil" 1
    1234567 {
        "id" 1234567
        "pseudo" "Pouet"
        "en_ligne" 1''
        "desc" O'Aucune'
        "plateformes" [
            ("discord" "Pouet#0123")
            ("email" "pouet@patate.fr")
        ]
        "monnaie" -123.76
    }
}
```

Le format supporte les modes indentés et non-indentés, pour plus de souplesse.

Le format s'est beaucoup amélioré avec le temps, et a commencé à devenir un petit langage de programmation. Les deux projets sont maintenant séparés, et ce dépôt se concentre sur le format de données, TCR.

Pour ceux intéressés par le langage, ça se passe ici : [TCRL](https://github.com/4surix/tcrl) 