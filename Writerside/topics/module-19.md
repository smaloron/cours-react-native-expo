Voici le support de cours pour le **Module 19**.

# Module 19 : Tests E2E (End-to-End) avec Maestro

## Objectifs Pédagogiques

À la fin de ce module, vous serez capables de :

* Comprendre la différence fondamentale entre les tests unitaires et les tests de bout en bout (E2E).
* Installer et configurer Maestro pour tester une application React Native (Expo).
* Écrire des scénarios de test complets en langage YAML simple et lisible.
* Automatiser la vérification des parcours utilisateurs critiques (Login, Achat, Déconnexion).

## Introduction : Embauchez un robot testeur

Imaginez que vous construisez une voiture.

* **Test Unitaire :** Vous vérifiez que la vis du moteur est bien serrée.
* **Test d'Intégration :** Vous vérifiez que le moteur tourne quand on met le contact.
* **Test E2E (End-to-End) :** Vous engagez un pilote pour conduire la voiture sur l'autoroute pendant 100km, ouvrir les
  fenêtres, mettre la radio et freiner brusquement.

Les tests unitaires (Jest) sont excellents pour la logique, mais ils ne voient pas ce qui s'affiche à l'écran. Ils ne
savent pas que votre bouton "Payer" est caché par le clavier virtuel.
Les tests E2E simulent un véritable utilisateur qui tape sur l'écran. Jusqu'à récemment, c'était difficile et lent (avec
Detox ou Appium).

Aujourd'hui, nous allons découvrir **Maestro**, l'outil révolutionnaire qui permet d'écrire des tests aussi simplement
qu'on écrit une liste de courses.

## Notions Abordées

| Notion              | Compétence Visée (REAC)                                     |
|:--------------------|:------------------------------------------------------------|
| Tests "Boîte Noire" | Vérifier la conformité de l'application aux spécifications. |
| Flows YAML          | Automatiser les campagnes de test.                          |
| Assertions UI       | Garantir la qualité visuelle et fonctionnelle.              |

## 1. Pourquoi Maestro a remplacé Detox ?

### L'histoire

Pendant des années, le standard était Detox. C'était un outil "Grey Box" (Boîte Grise) : il s'insérait à l'intérieur de
l'application. Cela demandait une configuration native complexe, faisait souvent planter les builds, et les tests
étaient instables (flaky).
Maestro arrive avec une philosophie "Black Box" (Boîte Noire). Il ne connaît rien de votre code React Native. Il ne voit
que ce qui est affiché sur l'écran du téléphone, exactement comme un humain. Il communique avec l'appareil via les
outils standards (ADB pour Android, IDB pour iOS).

### Diagramme de fonctionnement

```plantuml
@startuml

package "Ordinateur de Dev" {
  [Fichier test.yaml] as YAML
  [Maestro CLI] as CLI
}

package "Émulateur Android / iOS" {
  [Votre App] as App
  [Système OS] as OS
}

YAML -d--> CLI : Lecture des instructions
CLI ---> OS : Envoie commandes (Tap, Scroll)\nvia ADB/IDB
OS -> App : Simule l'interaction tactile
App -d-> OS : Met à jour l'écran
OS -u-> CLI : Renvoie l'état de l'écran (Screenshot/Hierarchie)
CLI -> CLI : Vérifie les assertions
@enduml
```

### Installation Rapide

Sur macOS / Linux :
`curl -Ls "https://get.maestro.mobile.dev" | bash`

Sur Windows (via WSL est recommandé, ou PowerShell) :
`powershell -Command "iwr -useb https://get.maestro.mobile.dev | iex"`

### Théorie

Maestro ne teste pas votre code JavaScript. Il teste votre **produit fini**. C'est pourquoi il fonctionne aussi bien sur
une app Expo en développement (via Expo Go) que sur un APK de production.

## 2. Écrire son premier "Flow" en YAML

### L'histoire {id="l-histoire_3"}

Pas besoin d'apprendre une nouvelle syntaxe JavaScript complexe. Les tests Maestro s'écrivent en YAML. C'est lisible par
un chef de projet ou un client. Si vous savez écrire "Appuie sur le bouton", vous savez utiliser Maestro.

### Syntaxe de base

Un fichier `.yaml` commence par l'ID de l'application à lancer. Ensuite, c'est une suite d'instructions séquentielle.

### Exemple Concret

Créez un fichier `login.yaml` :

```yaml
appId: com.monapp.demo # L'ID défini dans app.json (package/bundleIdentifier)
---
# 1. Lancement de l'app
- launchApp

# 2. Vérification qu'on est sur l'accueil
- assertVisible: "Bienvenue"

# 3. Saisie du formulaire
- tapOn: "Email"
- inputText: "test@example.com"
- tapOn: "Mot de passe"
- inputText: "password123"

# 4. Action
- tapOn: "Se connecter"

# 5. Validation du résultat
- assertVisible: "Tableau de bord"
- assertNotVisible: "Se connecter"
```

### Lancer le test

Assurez-vous que votre émulateur tourne et que l'app est installée.
Dans le terminal : `maestro test login.yaml`

### Exercice 1 : Le testeur curieux

Écrivez un fichier `navigation.yaml`.
**Scénario :**

1. Lancer l'application.
2. Vérifier que le texte "Accueil" est visible.
3. Appuyer sur un bouton nommé "Profil".
4. Vérifier que le texte "Mon Compte" est visible.
5. Appuyer sur un bouton "Retour".

#### Correction exercice 1 {collapsible="true"}

```yaml
appId: com.monprojet.expo
---
- launchApp

# Étape 1 : Vérifier l'accueil
- assertVisible: "Accueil"

# Étape 2 : Aller sur le profil
- tapOn: "Profil"
- assertVisible: "Mon Compte"

# Étape 3 : Revenir
# Si vous n'avez pas de bouton retour explicite, 
# vous pouvez utiliser le bouton natif Android :
# - back
- tapOn: "Retour"

# Étape 4 : Vérifier qu'on est revenu
- assertVisible: "Accueil"
```

## 3. Interactions Avancées et Sélecteurs

### L'histoire {id="l-histoire_2"}

Parfois, dire `tapOn: "Valider"` ne suffit pas, car il y a deux boutons "Valider" (un en haut, un en bas). Ou alors,
l'élément est en bas d'une longue liste et n'est pas encore visible.
Maestro gère le scroll intelligemment, mais il faut parfois être plus précis.

### Les Commandes Clés

* `scroll` : Scrolle vers le bas.
* `swipe` : Glisse le doigt (gauche/droite/haut/bas).
* `extendedWait` : Attend un peu plus longtemps (utile pour les appels réseau).
* `tapOn` avec `id` : Au lieu du texte, on utilise le `testID` (prop React Native).

### Côté React Native

Pour aider Maestro, ajoutez la prop `testID` sur vos composants importants :

```tsx
<Button testID="login-button" title="Se connecter" onPress={...}/>
```

### Côté Maestro (YAML)

```yaml
- tapOn:
    id: "login-button"
```

### Exemple Concret : Scroll jusqu'à trouver

```yaml
- scrollUntilVisible:
    element:
      text: "Conditions Générales"
    direction: DOWN
    timeout: 10000 # Max 10 secondes
- tapOn: "Conditions Générales"
```

### Exercice 2 : Remplir un formulaire complexe

Imaginez un formulaire d'inscription long.
Créez un flow qui :

1. Remplit le "Prénom".
2. Scrolle pour atteindre la case "J'accepte les CGU".
3. Coche la case.
4. Appuie sur "S'inscrire".
5. Vérifie qu'un message "Succès" apparaît.

#### Correction exercice 2 {collapsible="true"}

```yaml
appId: com.monprojet.expo
---
- launchApp

# Remplissage haut de page
- tapOn: "Prénom"
- inputText: "Jean"
- hideKeyboard # Important pour ne pas masquer la suite !

# Recherche du bas de page
- scrollUntilVisible:
    element:
      id: "checkbox-cgu" # Supposons qu'on a mis ce testID
    direction: DOWN

# Interaction
- tapOn:
    id: "checkbox-cgu"
- tapOn: "S'inscrire"

# Vérification
- assertVisible: "Succès"
```

## 4. Maestro Studio : L'assistant magique

### L'histoire {id="l-histoire_1"}

Vous ne connaissez pas les `testID` de l'application ? Vous ne savez pas exactement quel texte détecte Maestro ?
Maestro Studio est une interface web locale qui se connecte à votre émulateur. Elle vous permet de cliquer sur l'écran
de l'émulateur et de voir : "Ah, ce bouton a l'ID `submit-btn`". Elle génère même le YAML pour vous !

### Utilisation

1. Lancez votre émulateur et l'application.
2. Tapez dans le terminal : `maestro studio`.
3. Une page web s'ouvre.
4. Interagissez avec l'interface pour construire votre test visuellement.

C'est l'outil indispensable pour debugger quand un test échoue ("Pourquoi il ne trouve pas mon bouton ?").

## TP Récapitulatif : Le Scénario Critique

Vous allez automatiser le test le plus important d'une application E-commerce : le parcours d'achat simplifié.

**Pré-requis React Native :**
Avoir une application simple avec :

* Un écran de Login.
* Une liste de produits.
* Un écran de détail produit avec bouton "Ajouter au panier".
* Un écran Panier avec un bouton "Payer".

**Le Flow Maestro (TP) :**

1. Lancer l'App.
2. Se connecter avec `user` / `pass`.
3. Vérifier que la liste de produits est là.
4. Cliquer sur le produit "Chaussures".
5. Cliquer sur "Ajouter au panier".
6. Aller dans l'onglet "Panier".
7. Vérifier que "Chaussures" est présent.
8. Cliquer sur "Payer".
9. Vérifier le message "Merci pour votre achat".

**Consignes :**

* Utilisez des `assertVisible` à chaque étape pour valider la navigation.
* Utilisez `hideKeyboard` après la saisie du mot de passe.
* Nommez le fichier `checkout_flow.yaml`.

#### Correction du TP {collapsible="true"}

```yaml
appId: com.shop.demo
---
# 1. Démarrage propre (clearState efface les données précédentes)
- launchApp:
    clearState: true

# 2. Login
- assertVisible: "Bienvenue"
- tapOn: "Email"
- inputText: "client@test.com"
- tapOn: "Mot de passe"
- inputText: "azerty"
- hideKeyboard
- tapOn: "Connexion"

# 3. Liste Produits
- assertVisible: "Nos Produits"
- tapOn: "Chaussures"

# 4. Détail Produit
- assertVisible: "Détails Chaussures"
- tapOn: "Ajouter au panier"
# On vérifie un petit toast ou message de confirmation
- assertVisible: "Ajouté !"

# 5. Panier
# Supposons qu'il y a une tab bar en bas
- tapOn: "Mon Panier"
- assertVisible: "Votre commande"
- assertVisible: "Chaussures" # Vérifie que l'item est bien là

# 6. Checkout
- tapOn: "Payer"
- assertVisible: "Confirmation"
- assertVisible: "Merci pour votre achat"
```

## Auto-évaluation

<div>
Quelle est la principale différence entre Maestro et les tests unitaires (Jest) ?

1. Maestro teste le code JavaScript, Jest teste l'interface.
2. Maestro simule un utilisateur réel (boîte noire), Jest teste la logique interne (boîte blanche).
3. Maestro ne fonctionne que sur iOS.
4. Jest nécessite un émulateur pour tourner.

</div>

<div>
Dans quel langage écrit-on les scénarios de test Maestro ?

1. JavaScript
2. Python
3. YAML
4. JSON

</div>

<div>
Quelle commande permet de faire disparaître le clavier virtuel si celui-ci cache un bouton ?

1. `closeKeyboard`
2. `hideKeyboard`
3. `keyboardOff`
4. `tapOn: "Done"`

</div>

<div>
Comment identifier de manière unique un élément graphique si le texte change (ex: multilingue) ?

1. En utilisant sa position X,Y.
2. En utilisant la prop `testID` et `id:` dans le YAML.
3. En utilisant la couleur du pixel.
4. C'est impossible.

</div>

<div>
Pourquoi dit-on que Maestro est un outil "Black Box" ?
(Question ouverte)
</div>

#### Correction Auto-évaluation {collapsible="true"}

1. **2. Maestro simule un utilisateur réel...** : C'est le principe du test End-to-End.
2. **3. YAML** : Un format de données lisible par l'humain.
3. **2. `hideKeyboard`** : Commande native très utile.
4. **2. En utilisant la prop `testID`...** : C'est la bonne pratique pour des tests robustes qui résistent aux
   changements de texte.
5. **Réponse ouverte :** Car Maestro ne "voit" pas le code source de l'application. Il interagit avec l'interface
   compilée (l'écran) de l'extérieur, sans connaître la logique interne, comme le ferait un utilisateur humain.

## Conclusion

Vous avez maintenant un stagiaire infatigable : Maestro.
Il peut tester votre parcours d'achat 500 fois par jour sans se plaindre.

* Vous savez installer et configurer l'outil.
* Vous savez écrire des flows simples et complexes.
* Vous savez debugger avec Maestro Studio.

Les tests E2E sont votre filet de sécurité ultime avant de publier une application sur les stores. Si Maestro arrive à
commander un produit, vos utilisateurs le pourront aussi.

## Suggestions de Projets

* **Niveau Débutant : "Test Calculatrice"**
    * Appuyer sur "1", "+", "2", "=".
    * Vérifier (`assertVisible`) que "3" s'affiche.

* **Niveau Intermédiaire : "CRUD Todo List"**
    * Flow complet : Créer une tâche, vérifier sa présence, la cocher, la supprimer, vérifier sa disparition.

* **Niveau Avancé : "Intégration CI/CD"**
    * Configurer un workflow Github Actions qui installe Maestro, lance l'émulateur Android, exécute les tests, et
      bloque la Pull Request si un test échoue (Maestro Cloud ou self-hosted).