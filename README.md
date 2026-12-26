# Olympus OM-2 : modèle FreeCAD

Maquette mécanique paramétrique du boîtier Olympus OM-2, en 38 pièces séparées.
Elle sert de base à d'autres projets autour de l'appareil (dos, accessoires, modifications).

*English: parametric FreeCAD mock-up of the Olympus OM-2 camera body, in 38 separate parts. Meant as a base model for other projects. Not yet checked against a real camera.*

![Boîtier assemblé](images/assemble.png)

> **État : non validé.** Les cotes n'ont pas encore été vérifiées sur un vrai boîtier. Ne pas usiner ni imprimer à partir des cotes « hypothèse ».

## Contenu

| Fichier | Rôle |
|---|---|
| `olympus_om2.FCStd` | Modèle FreeCAD (créé avec la version 1.1) |
| `olympus_om2_regeneration.FCMacro` | Recalcule les pièces à partir de la feuille `Cotes` |

## Utilisation

- `Cotes.eclate` : 0 = assemblé, 1 = vue éclatée.
- `Cotes.ouverture_dos` : angle d'ouverture de la porte, en degrés.
- Pour toute autre cote : modifier la valeur, puis relancer la macro.
- Origine du modèle : centre de l'image, sur le plan film. X vers le rembobinage, Y vers l'arrière, Z vers le haut.

![Vue éclatée](images/eclate.png)
![Dos ouvert](images/dos_ouvert.png)

## Fiabilité des cotes

La couleur de chaque valeur dans la feuille `Cotes` indique d'où elle vient :

- **Vert** : valeur publiée (dimensions du boîtier, tirage de 46 mm, etc.).
- **Jaune** : relevée sur les photos du manuel, environ ± 1 mm.
- **Rouge** : hypothèse, à mesurer.

## À mesurer sur un vrai boîtier

- [ ] Hauteur des rails intérieurs (`rail_haut`)
- [ ] Recul du rideau devant le plan film (`rideau_y`)
- [ ] Gorges anti-lumière (`gor_l`, `gor_p`)
- [ ] Charnière (`char_dx`, `char_y`, `char_d`)
- [ ] Porte et presse-film (`dos_ep`, `retour_y`, `pres_ep`)
- [ ] Toutes les cotes en jaune

## Sources

- [Manuel de l'OM-2](https://www.manualslib.com/manual/3405674/Olympus-Om-2.html)
- [Réglage du tirage et rails film des boîtiers OM](http://olympus.dementix.org/Hardware/tutorials/FocusAdjustment/omadjust.html)

## Licence

MIT. Projet indépendant, sans lien avec Olympus ni OM Digital Solutions.
