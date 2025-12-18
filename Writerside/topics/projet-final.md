# Nom du projet : **Wet My Plants** 🌿

*(Une application de rappel d'arrosage pour plantes d'intérieur)*

## Description du projet

**Wet My Plants** est une application mobile simple qui permet aux utilisateurs de créer une liste de leurs plantes et de
définir la fréquence d'arrosage. L'application affiche une liste des plantes qui ont besoin d'être arrosées "
Aujourd'hui".

### Pourquoi ce projet est utile

Beaucoup de gens achètent des plantes, mais oublient de les arroser ou les arrosent trop souvent, ce qui les tue. Cette
application remplace la charge mentale par une simple "To-Do List" visuelle dédiée uniquement aux plantes. Elle est
satisfaisante à utiliser et résout un problème réel et courant.

---

## Backlog MVP

Voici les User Stories détaillées pour le cœur de l'application.

### US-1 : Ajouter une plante au catalogue
* **En tant que** propriétaire de plantes,
* **Je veux** créer une fiche pour une nouvelle plante en indiquant son nom et sa fréquence d'arrosage,
* **Afin de** l'intégrer dans mon cycle de surveillance.

**Critères d'acceptance :**
1. L'écran de création contient un champ texte "Nom" et un champ numérique "Fréquence (jours)".
2. Le bouton "Sauvegarder" est grisé/inactif tant que les champs ne sont pas remplis.
3. La fréquence doit être un entier positif (impossible de mettre -1 jour).
4. Après sauvegarde, l'utilisateur est redirigé automatiquement vers l'écran d'accueil.
5. La plante est créée avec une date de "dernier arrosage" initialisée à la date de création.

**Tâches techniques :**
- [ ] Créer une interface TypeScript `Plant` (id, name, frequency, lastWateredDate, imageUri?).
- [ ] Installer une librairie de génération d'ID (ex: `uuid` ou `react-native-uuid`) pour gérer les clés uniques.
- [ ] Implémenter la validation du formulaire (vérifier que `name.length > 0` et `frequency > 0`).
- [ ] Gérer le clavier : le clavier numérique doit s'ouvrir pour la fréquence.

### US-2 : Visualiser l'état de santé du jardin (Liste)
* **En tant que** utilisateur,
* **Je veux** voir la liste de mes plantes triées par urgence,
* **Afin de** identifier immédiatement celles qui ont soif.

**Critères d'acceptance :**
1. Si la liste est vide, afficher un message convivial ("Aucune plante pour le moment, ajoutez-en une !").
2. Calculer l'état de la plante : Si `(DateAujourdhui - DateDernierArrosage) >= Fréquence`, la plante est en alerte.
3. Les plantes en alerte (retard d'arrosage) apparaissent en haut de la liste avec une couleur distinctive (ex: bordure rouge ou icône goutte rouge).
4. Les plantes "OK" apparaissent en dessous (ex: icône goutte verte).
5. Afficher le nombre de jours restants avant le prochain arrosage sur chaque carte.

**Tâches techniques :**
- [ ] Installer `date-fns` ou `dayjs` pour faciliter la manipulation des dates (calcul de différence en jours).
- [ ] Créer une fonction utilitaire `getPlantStatus(plant)` qui retourne une énumération : `CRITICAL`, `WARNING`, `OK`.
- [ ] Implémenter le tri du tableau : `plants.sort()` basé sur le statut.
- [ ] Utiliser `FlatList` pour le rendu optimisé.

### US-3 : Effectuer et enregistrer un arrosage
* **En tant que** jardinier,
* **Je veux** valider l'arrosage d'une plante spécifique via un simple bouton,
* **Afin de** réinitialiser son cycle et la faire passer en statut "OK".

**Critères d'acceptance :**
1. Chaque carte de plante possède un bouton visible "Arroser".
2. Au clic, une animation ou un retour haptique (vibration) confirme l'action.
3. La date de dernier arrosage est mise à jour à `new Date()`.
4. La plante descend automatiquement dans la liste (car elle n'est plus prioritaire).

**Tâches techniques :**
- [ ] Créer la fonction `waterPlant(id)` dans le gestionnaire d'état.
- [ ] Mettre à jour l'objet plante dans le tableau en immutabilité (ex: `setPlants(prev => prev.map(...))`).
- [ ] (Optionnel) Ajouter `Vibration.vibrate()` de React Native pour le feedback tactile.


### US-4 : Persistance des données (Sauvegarde)

* **En tant que** utilisateur,
* **Je veux** retrouver mes plantes quand je ferme et rouvre l'application,
* **Afin de** ne pas avoir à tout ressaisir à chaque fois.

**Critères d'acceptance :**

1. Si je tue l'application (kill process) et que je la relance, la liste des plantes est identique.
2. L'état de l'arrosage est conservé.

**Tâches techniques :**

- [ ] Installer `@react-native-async-storage/async-storage`.
- [ ] Créer un service simple `StorageService` avec des méthodes `savePlants` et `loadPlants`.
- [ ] Charger les données au montage de l'application (`useEffect`).
- [ ] Sauvegarder les données à chaque ajout ou modification (arrosage).

---

### US-5 : Supprimer une plante

* **En tant que** utilisateur,
* **Je veux** supprimer une plante de la liste,
* **Afin de** retirer une plante morte ou donnée.

**Critères d'acceptance :**

1. Un bouton "supprimer" (poubelle) est disponible (ou appui long).
2. Une demande de confirmation s'affiche ("Êtes-vous sûr ?").
3. La plante disparaît de la liste après confirmation.

**Tâches techniques :**

- [ ] Ajouter une icône de suppression sur la `PlantCard`.
- [ ] Utiliser `Alert.alert` de React Native pour la confirmation.
- [ ] Filtrer le tableau des plantes pour retirer l'ID correspondant et sauvegarder.


---

## Backlog Bonus 

Si le candidat termine le MVP rapidement, il peut piocher dans ces fonctionnalités avancées qui augmentent la complexité technique.

### Bonus 1 : Personnalisation avec Photo (Caméra & Galerie)
* **En tant que** utilisateur,
* **Je veux** prendre une photo de ma plante ou en choisir une dans ma galerie,
* **Afin de** la reconnaître plus facilement dans la liste.

**Critères d'acceptance :**
1. Dans le formulaire d'ajout, un bouton "Ajouter une photo" est présent.
2. L'app demande la permission d'accéder à la caméra ou à la galerie.
3. Une fois la photo choisie, une miniature apparaît dans le formulaire.
4. Sur l'écran d'accueil, la photo remplace l'icône générique par défaut.

**Tâches techniques :**
- [ ] Installer `expo-image-picker`.
- [ ] Gérer les permissions (Android/iOS) dans le fichier `app.json` et au runtime.
- [ ] Stocker l'URI de l'image (le chemin local) dans l'objet `Plant`.
- [ ] Utiliser le composant `<Image />` de React Native avec un placeholder si l'image n'existe pas.

### Bonus 2 : Persistance Robuste (SQLite)
*Remplace le stockage simple AsyncStorage (JSON) par une vraie base de données relationnelle.*

* **En tant que** développeur,
* **Je veux** stocker les données dans une base SQLite locale,
* **Afin de** garantir de meilleures performances si l'utilisateur a 100 plantes et permettre des requêtes complexes futures.

**Critères d'acceptance :**
1. Au démarrage, l'application crée la table `plants` si elle n'existe pas.
2. Les ajouts, suppressions et mises à jour se font via des requêtes SQL (`INSERT`, `DELETE`, `UPDATE`).
3. Les données persistent même après redémarrage du téléphone.

**Tâches techniques :**
- [ ] Installer `expo-sqlite`.
- [ ] Créer un `DatabaseService` singleton.
- [ ] Écrire la requête de création de table : `CREATE TABLE IF NOT EXISTS plants (id TEXT PRIMARY KEY, name TEXT, frequency INTEGER, lastWateredDate TEXT, imageUri TEXT);`.
- [ ] Migrer la logique de `useState` vers des appels asynchrones à la BDD.

### Bonus 3 : Notifications Locales
* **En tant que** utilisateur étourdi,
* **Je veux** recevoir une notification push locale le matin si j'ai des plantes à arroser,
* **Afin de** ne pas avoir besoin d'ouvrir l'application pour savoir que j'ai du travail.

**Critères d'acceptance :**
1. L'utilisateur accepte les permissions de notifications au premier lancement.
2. Chaque matin à 09h00 (ou heure fixe), l'app vérifie silencieusement les plantes.
3. Si une plante est en état critique, une notification est envoyée : "🌿 [Nom de la plante] a soif !".

**Tâches techniques :**
- [ ] Installer `expo-notifications`.
- [ ] Configurer le handler de notifications.
- [ ] Planifier une notification récurrente ou calculer la date de la prochaine notification au moment de l'arrosage.

