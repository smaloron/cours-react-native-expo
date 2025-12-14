# Module 14 : Maintenance et OTA (Over The Air Updates)

Imaginez la scène : Vous venez de publier votre application sur l'App Store et le Play Store. Champagne ! 🍾
Elle est installée sur le téléphone de 10 000 utilisateurs.

Soudain, le téléphone sonne. C'est le drame. Il y a une faute d'orthographe énorme sur le bouton d'achat ("Acheter
mintenant"), ou pire, un bug JavaScript qui empêche de se connecter.

Si vous suivez la voie classique :

1. Vous corrigez le code.
2. Vous lancez un nouveau Build (20 min).
3. Vous uploadez le binaire sur les Stores.
4. **Vous attendez que Apple/Google valide la mise à jour** (24h à 48h).
5. **Vous attendez que les utilisateurs décident de faire la mise à jour** via le store.

C'est trop long. Vous perdez de l'argent.

Avec **EAS Update (OTA - Over The Air)**, vous pouvez pousser une correction JavaScript **instantanément** sur les
téléphones de vos utilisateurs, sans passer par la validation des stores. C'est comme télécharger une nouvelle page web.

## Objectifs Pédagogiques

À la fin de ce module, vous serez capables de :

* Comprendre la distinction critique entre une mise à jour **JS** (OTA possible) et une mise à jour **Native** (Build
  requis).
* Utiliser la commande `eas update` pour déployer un correctif.
* Gérer les Canaux (Channels) pour ne pas casser la production en testant.

---

## 1. La Règle d'Or de l'OTA

### Introduction : Repeindre la voiture en roulant

Une application React Native est composée de deux couches :

1. **La Coquille Native (Le Moteur) :** Le code Java/Kotlin/Swift, le fichier `AndroidManifest.xml`, l'icône de l'app,
   le Splash Screen, et les binaires des librairies natives (`node_modules` qui contiennent du code natif).
2. **Le Bundle JS (La Peinture & L'Intérieur) :** Votre code React (`.js`), vos styles, vos images locales, vos
   traductions.

<warning>
    <strong>CRUCIAL :</strong> Vous ne pouvez mettre à jour "Over The Air" <strong>QUE la partie 2 (JS)</strong>.
</warning>

Si vous essayez de pousser une mise à jour qui utilise une nouvelle librairie native (ex: vous venez d'installer
`expo-camera` alors qu'elle n'était pas là avant), l'application de l'utilisateur va recevoir le nouveau JS qui
demande "Ouvre la caméra". Mais le vieux moteur natif installé sur son téléphone ne sait pas comment ouvrir la caméra. *
*L'application va crasher.**

### Diagramme de Décision

```plantuml
@startuml
start
:J'ai fait une modification dans mon code;

if (J'ai touché à app.json (Icon, Splash, Permissions) ?) then (oui)
  :Refaire un BUILD (EAS Build);
  :Soumettre au Store;
  stop
elseif (J'ai fait 'npm install' d'une lib native ?) then (oui)
  :Refaire un BUILD (EAS Build);
  :Soumettre au Store;
  stop
else (non, juste du JS/CSS/Images)
  :Faire une UPDATE (EAS Update);
  :L'utilisateur la reçoit au redémarrage;
  stop
endif
@enduml
```

### Exercice 1 : Le Juge de l'Update

Pour chaque scénario, dites si une mise à jour OTA (`eas update`) suffit ou s'il faut un nouveau Build (`eas build`).

1. J'ai changé la couleur du Header de bleu à rouge.
2. J'ai ajouté la permission "Caméra" dans `app.json`.
3. J'ai corrigé une faute de frappe dans un `<Text>`.
4. J'ai installé `react-native-maps` pour ajouter une carte.
5. J'ai changé l'URL de mon API dans mon fichier `.env`.

### Correction exercice 1

{collapsible="true"}
> 1. **OTA** (Style = JS).
> 2. **Build** (Config native).
> 3. **OTA** (Contenu = JS).
> 4. **Build** (Nouvelle librairie native).
> 5. **OTA** (Variable JS).

---

## 2. Canaux et Branches

### Introduction

Vous ne voulez pas envoyer votre code de test directement aux 10 000 utilisateurs de la production.
EAS utilise des **Channels** (Canaux) pour diriger les mises à jour.

* L'application téléchargée sur l'App Store est configurée pour écouter le canal `production`.
* L'application de test (Preview) sur le téléphone de votre chef écoute le canal `preview`.

Quand vous publiez une update, vous dites : *"Ceci est pour le canal production"*.

### La commande magique

```bash
eas update --branch production --message "Fix typo on login button"
```

---

## TP Guidé : Le Hotfix en Direct

Nous allons simuler un bug critique et le corriger en direct.

**Pré-requis :** Avoir fait le Module 13 (Avoir configuré EAS). Idéalement, avoir l'application installée sur son
téléphone via un Build Preview ou un Dev Client.

### Étape 1 : Créer le "Bug"

Dans votre `App.js`, ajoutez un texte bien visible :
`<Text style={{fontSize: 30, color: 'red'}}>Bienvenue sur l'aplication</Text>`
*(Notez la faute à "aplication").*

Si vous testez sur un simulateur ou via Expo Go, c'est facile. Imaginez maintenant que cette version est installée "en
dur".

### Étape 2 : La Correction

Modifiez le code :
`<Text style={{fontSize: 30, color: 'green'}}>Bienvenue sur l'application</Text>`
*(Correction de la faute et changement de couleur).*

### Étape 3 : Le Déploiement

Dans le terminal :

```bash
eas update --branch preview --message "Correction orthographe accueil"
```

*(On utilise `preview` si votre build précédent était en preview).*

EAS va empaqueter le nouveau bundle JS et l'envoyer sur les serveurs.

### Étape 4 : La Magie

1. Ouvrez l'application sur votre téléphone (celle installée via le build, pas Expo Go).
2. Vous voyez encore la faute (rouge).
3. Fermez complètement l'application (tuez le processus).
4. Rouvrez l'application.
    * *Sous le capot :* L'app détecte une mise à jour, la télécharge en arrière-plan, mais affiche encore la vieille
      version pour ne pas faire attendre l'utilisateur.
5. Fermez et rouvrez une deuxième fois.
    * *Boum !* Le texte est vert et corrigé.

### Correction TP

{collapsible="true"}
> Si le texte est passé au vert, bravo ! Vous avez contourné le cycle lent de déploiement.
>
> *Note :* On peut configurer le comportement des mises à jour (ex: forcer l'utilisateur à attendre le téléchargement au
> démarrage) via le module `expo-updates`.

---

## Auto-évaluation

### QCM

**1. Quelle partie de l'application est mise à jour lors d'un `eas update` ?**

1. Le fichier `.apk` entier.
2. Uniquement le bundle JavaScript et les assets (images locales).
3. La version d'Android du téléphone.

**2. Que se passe-t-il si je fais un `eas update` après avoir ajouté une librairie native (ex: Stripe) sans refaire de
build ?**

1. L'application fonctionnera parfaitement.
2. L'application crashera dès qu'elle essaiera d'utiliser Stripe, car le code JS appellera une fonction native qui
   n'existe pas dans le binaire installé.
3. Expo bloquera la commande et m'empêchera de le faire.

**3. Comment l'application sait-elle qu'il y a une mise à jour ?**

1. Elle envoie un SMS à l'utilisateur.
2. Au démarrage, elle interroge les serveurs d'Expo pour voir si un nouveau bundle est disponible pour son canal (
   Channel).
3. C'est Apple/Google qui prévient l'app.

### Questions Ouvertes

**4. Expliquez l'intérêt des "Channels" (Canaux) dans EAS Update.**

**5. Citez un cas d'usage réel où l'OTA est indispensable.**

### Correction Auto-évaluation {collapsible="true"}

**Réponses QCM :**

1. **2** (Le "cerveau" de l'app, pas le corps).
2. **2** (C'est le crash classique des débutants en OTA).
3. **2** (Le protocole expo-updates).

**Réponses Questions Ouvertes :**

4. Les Channels permettent de gérer plusieurs environnements. On peut avoir un canal `staging` pour les testeurs QA (
   qui reçoivent les updates tous les jours) et un canal `production` pour les vrais clients (qui ne reçoivent que les
   versions stables). Cela évite d'envoyer un bug en prod par erreur.
5. Un bug bloquant critique découvert le jour du lancement (ex: l'API a changé d'URL ou un bouton "Payer" ne marche
     pas). Attendre 48h la validation Apple ferait perdre trop d'argent et de crédibilité. L'OTA règle le souci en 5
     minutes.

---

