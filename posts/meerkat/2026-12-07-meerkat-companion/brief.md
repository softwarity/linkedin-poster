# Brief : vos applications internes sur le téléphone, sans publier d'application

**But du post** : faire découvrir **Meerkat Companion**, la nouvelle application mobile de Meerkat. Public : tech leads, architectes, et ceux qui ont déjà eu la demande « on pourrait l'avoir sur le téléphone ? ».

**Le cas d'usage** : une application interne marche bien sur le web, et les équipes terrain la veulent sur leur téléphone. Ou bien il faut juste leur envoyer une alerte. D'habitude, c'est un projet mobile à part entière :
- un compte développeur Apple et Google, et la revue des stores ;
- une application à construire et à maintenir ;
- un moyen de s'y connecter, et un service de notifications push.

**Avec Meerkat Companion**, ce n'est plus un projet mobile :
- **Une seule application**, publiée par Softwarity sur l'App Store et Google Play, et **remplie par votre gateway**.
- **Le menu mobile se choisit dans la console** : dans Application, Mobile, vous indiquez quelles pages de vos applications l'application propose sur téléphone et sur tablette.
- **Vos utilisateurs retrouvent ces pages connectés**, au nom, au logo et aux couleurs de votre application. Chacun ne voit que les pages que ses accès ouvrent.
- **Rien à publier** : pas de compte Apple ou Google, pas de revue, pas de code mobile. Une page changée chez vous l'est dans l'application.
- **Les notifications natives** arrivent même application fermée. Il suffit que le service publie avec le canal mobile, une seule ligne, à mettre seule dans le post :

```
"channels": ["web", "mobile"]
```

- **Chaque notification est scellée de bout en bout** pour son appareil : le relais de push, Apple et Google ne voient qu'un « Nouvelle notification » neutre.
- **L'approbation des connexions** est un second facteur : la page de connexion affiche deux chiffres, la personne les tape sur son téléphone, et la biométrie du téléphone signe la réponse. Un push accepté par habitude n'approuve rien.
- **Les administrateurs gardent la main** : ils voient les téléphones appairés d'un compte et en retirent un, même perdu. Un compte désactivé emporte ses téléphones.

**Le parcours, en trois gestes** (un par personne concernée) :
1. l'administrateur active l'application et choisit le menu ;
2. chaque utilisateur installe Meerkat Companion, puis scanne le QR code de son profil ;
3. les services publient vers le canal mobile.

**Sources** (dans `meerkat-ce`, `docs/content/fr/`) :
- `product/companion.md` ;
- `docs/mobile/overview.md` ;
- `docs/mobile/offering.md` ;
- `docs/mobile/using.md` ;
- `product/notifications.md`.

Revérifier chaque détail avant de l'écrire.

**Éditions** : Meerkat Companion fonctionne avec une gateway Enterprise. Pour l'essayer : l'édition d'évaluation, c'est tout Enterprise, gratuit, sans limite de durée, avec seulement une mention affichée. La commande à mettre sur sa propre ligne est le `docker run` de `product/editions.md` (image `softwarity/meerkat`). Le nom à chercher dans les stores est **Meerkat Companion**.

**À ne pas écrire** :
- aucun nom de produit tiers en dehors d'Apple et Google (les stores) ;
- pas de prix ;
- pas de « open source » ;
- ne pas présenter Community comme un produit à part, ni Companion comme un produit séparé de Meerkat : c'est l'application mobile de Meerkat.

**Fin du post** : une question aux lecteurs. Par exemple : « Combien de vos applications internes vos utilisateurs aimeraient-ils avoir sur leur téléphone ? Et qu'est-ce qui vous a retenu jusqu'ici ? »

**Image** : `image.png`, quatre écrans de l'application sur iPhone, la même pour toutes les langues :
- la liste des appairages ;
- la page d'une application connectée ;
- son menu ;
- une notification native.

Description : `alt.<langue>.txt`.

**Lien** : https://meerkat.softwarity.dev
