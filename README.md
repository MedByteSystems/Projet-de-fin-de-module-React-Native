# QuoteVault · Bibliothèque personnelle de citations

Une citation repérée sur un téléphone se perd facilement entre une capture d’écran, un message et un onglet ouvert. Quand on veut la retrouver quelques jours plus tard, on se souvient parfois de l’auteur ou d’un seul mot. Une coupure réseau complique encore la recherche.

QuoteVault permet de découvrir une citation, de la rechercher et de la conserver dans une collection locale. Le projet explore deux aspects du développement mobile, la persistance des données sur plusieurs plateformes et la gestion des interruptions de service.

**React Native · Expo · JavaScript · React Navigation · SQLite · AsyncStorage**

## Un parcours à essayer

1. Créer un profil de démonstration avec des informations fictives.
2. Explorer les citations sur [l’écran d’accueil](src/screens/HomeScreen.js) et essayer les langues disponibles.
3. [Rechercher](src/screens/SearchScreen.js) un auteur ou un mot-clé. Ajouter une citation aux favoris.
4. Fermer puis rouvrir l’application et retrouver la citation dans [la collection](src/screens/FavoritesScreen.js). Comparer avec un deuxième profil de test.
5. Sur un appareil compatible, ouvrir [la carte de partage](src/components/QuotePoster.js) et essayer la génération d’un document.
6. Couper la connexion après le chargement de l’application et consulter les favoris. Comparer ce qui reste disponible avec une nouvelle recherche en ligne.

## Organisation du code

| Besoin | Choix d’implémentation |
| --- | --- |
| Passer de la découverte à la collection | Le [navigateur](src/navigation/AppNavigator.js) organise les écrans et la session. |
| Retrouver une citation | Le [client de recherche](src/services/quoteApi.js) interroge des services distants et prévoit des exemples de secours. |
| Changer de langue | Le [service de traduction](src/services/translationService.js) sollicite un service externe et contient un dictionnaire de repli. |
| Conserver les favoris | La [couche de stockage](src/services/storage.js) distingue les profils et utilise SQLite sur mobile ou AsyncStorage sur le Web. |
| Partager un extrait | Le [composant de présentation](src/components/QuotePoster.js) utilise les fonctions d’impression et de partage d’Expo. |

## Lancer le projet

Avec Node.js 22 et npm, depuis un nouveau dossier de travail, exécuter les commandes suivantes.

```bash
git clone https://github.com/MedByteSystems/Projet-de-fin-de-module-React-Native.git
cd Projet-de-fin-de-module-React-Native
npm ci
npm run web
```

Pour une cible mobile, lancer `npm start` et utiliser un environnement compatible avec Expo SDK 54. Les possibilités d’impression et de partage varient selon la plateforme.

## Limites

Le catalogue de secours est réduit. Les traductions et les recherches en ligne dépendent de services tiers. Les comptes sont locaux et destinés aux essais. Utiliser uniquement un mot de passe fictif et unique. Une mise en production nécessiterait notamment de remplacer le mécanisme d’authentification local et de revoir la gestion des données personnelles.
