# D750 : les neuf Picture Control sur la carte mémoire

Pour charger les neuf recettes dans un D750 **sans ordinateur ni USB**, par le menu du boîtier. Ce sont exactement les réglages chargés en C-1 à C-9 sur le boîtier de l'auteur (base, crans au quart, clarté, nom, courbe perso à l'octet près) : même précision que par USB.

## Charger

1. Copier le dossier `NIKON` de ce dossier à la racine de la carte du **logement 1** (les fichiers vont dans `NIKON/CUSTOMPC/`).
2. Menu Prise de vue › Gérer le Picture Control › Charger/enregistrer › **Copier vers l'appareil**, choisir un fichier, puis un emplacement C-1 à C-9 (manuel du D750, p. 171 à 174).
3. Régler la balance des blancs de chaque rendu (elle n'est pas dans le Picture Control) : la recette a été calculée pour elle.

| Fichier | Emplacement de l'auteur | Nom | Base | Balance des blancs |
|---|---|---|---|---|
| `PICCON01.NP2` | C-1 | KODACHROME | Standard | 6 250 K |
| `PICCON02.NP2` | C-2 | CLASSIC CHROME | Standard | 5 600 K |
| `PICCON03.NP2` | C-3 | CLASSIC NEG | Standard | 5 600 K |
| `PICCON04.NP2` | C-4 | POSITIVE | Standard | 5 600 K |
| `PICCON05.NP2` | C-5 | PORTRA 400 | Standard | 5 600 K |
| `PICCON06.NP2` | C-6 | HASSELBLAD | Standard | 5 600 K |
| `PICCON07.NP2` | C-7 | TRI-X | Monochrome | 10 000 K |
| `PICCON08.NP2` | C-8 | HP5+ | Monochrome | 10 000 K |
| `PICCON09.NP2` | C-9 | FP4+ | Monochrome | 10 000 K |

Oui, 10 000 K aussi en noir et blanc : la balance change la façon dont les couleurs se mélangent en gris.

## Comment ils sont faits

[`../../outils/d750_carte.py`](../../outils/d750_carte.py) part des blocs relus par USB juste après chaque écriture dans le boîtier (`sondes/d750/usb/`, liste dans [`../d750/HISTORIQUE.md`](../d750/HISTORIQUE.md)), écrit chaque fichier avec `picture_control.ecrire_np2(…, courbe=…)` (la courbe du boîtier recopiée telle quelle), puis le relit et le compare au bloc : nom, base, réglages, 257 valeurs de la courbe. `python3 outils/d750_carte.py --self-test` refait tout dans un dossier temporaire.

Format **NP2** et non NCP : c'est le format que le D750 cherche sur la carte (chaînes `B:\NIKON\CUSTOMPC\`, `PICCON`, `NP2` de son firmware), et le NCP ne garde ni les quarts de cran ni la clarté dont se servent ces recettes. Le chargeur de la carte du firmware attend la même courbe de 578 octets que l'USB (voir [`../../recherche/d750-picture-control-usb.md`](../../recherche/d750-picture-control-usb.md)).

État : fichiers relus et vérifiés contre les blocs du boîtier ; un NP2 écrit par `picture_control.py` est rendu par NX Studio exactement comme le NEF qui porte les mêmes réglages. Le chargement par la carte d'un NP2 écrit ici n'a pas encore été essayé sur un D750 : si le boîtier en refuse un, ouvrez une issue.

## Autres boîtiers

Les boîtiers Nikon qui lisent le NP2 (liste dans l'aide de Picture Control Utility 2) devraient accepter ces fichiers, mais les recettes sont calculées sur le rendu Standard du D750 : sur un autre capteur, les couleurs ne tomberont plus aussi juste. Non essayé.
