# Module 7 : Deep Linking et URL Schemes

Votre application est une île déserte si personne ne peut y accéder directement depuis l'extérieur.
Imaginez le scénario suivant : un utilisateur reçoit un email "Réinitialiser votre mot de passe". S'il clique sur le
lien et que cela ouvre le navigateur web mobile au lieu de votre belle application React Native, l'expérience est
cassée. Il doit se loguer, naviguer... c'est pénible.

Le **Deep Linking**, c'est la capacité de lancer votre application depuis une source externe (Email, SMS, autre app) et
d'atterrir **exactement** sur la bonne page (par exemple : le détail du produit n°42).

## Objectifs Pédagogiques

À la fin de ce module, vous serez capables de :

* Configurer un `scheme` unique (le "prénom" de votre app) dans `app.json`.
* Comprendre comment Expo Router transforme une URL technique (`myapp://user/1`) en route active.
* Tester les ouvertures d'application via la ligne de commande (ADB/URI Scheme).
* Récupérer des paramètres depuis l'URL externe pour personnaliser l'affichage.

---

## 1. Le "Scheme" : Le Nom Secret de votre App

### Introduction : Le mot magique

Sur votre téléphone, quand vous cliquez sur un lien commençant par `http://...`, le système d'exploitation (Android ou
iOS) crie : *"Qui sait gérer ça ?"*. Chrome, Safari et Firefox lèvent la main.

Si vous voulez que **votre** application lève la main, il lui faut son propre protocole, son propre préfixe.
Par exemple :

* `whatsapp://` ouvre WhatsApp.
* `spotify://` ouvre Spotify.
* `uber://` ouvre Uber.

C'est ce qu'on appelle le **URL Scheme**.

### Configuration

Cela se passe (comme souvent !) dans le fichier `app.json`. C'est la carte d'identité de votre app.

```json
{
  "expo": {
    "name": "Mon App Cool",
    "slug": "mon-app-cool",
    "scheme": "cda-app"
  }
}
```

<warning>
    <strong>Attention :</strong> Le scheme doit être unique, tout en minuscules, sans caractères spéciaux. Évitez les noms trop génériques comme "app" ou "shop", sinon vous entrerez en conflit avec d'autres applications installées sur le téléphone de l'utilisateur.
</warning>

Désormais, si le téléphone rencontre un lien `cda-app://quelquechose`, il saura qu'il doit réveiller votre application.

### Diagramme de flux : De l'Email à l'Écran

```plantuml
@startuml
skinparam sequenceMessageAlign center
actor Utilisateur
participant OS as "Android / iOS"
participant App as "Votre App"
participant Router as "Expo Router"

Utilisateur -> OS : Clique sur "cda-app://promo/hiver"
activate OS

OS -> OS : Qui gère "cda-app" ?
OS -> App : Réveille l'application (Launch)
deactivate OS
activate App

App -> Router : Passe l'URL "/promo/hiver"
activate Router

Router -> Router : Analyse l'arborescence\nCherche app/promo/[id].js

Router -> App : Monte le composant correspondant
deactivate Router

App --> Utilisateur : Affiche la page Promo
deactivate App
@enduml
```

---

## 2. Le Routing Automatique avec Expo

### Introduction

Dans l'ancien temps (React Navigation classique), il fallait écrire des fonctions complexes pour décortiquer l'URL, la
couper aux `/`, et décider quel écran afficher. C'était l'enfer.

Avec **Expo Router**, c'est magique. Si votre architecture de fichiers correspond à l'URL, ça marche tout seul. C'est le
principe du **Deep Linking implicite**.

* Lien : `cda-app://settings/account`
* Expo cherche : `app/settings/account.js` -> Trouvé ! -> Affiché.

### Exercice 1 : Configuration et Test CLI

**Scénario :** Vous voulez que votre application réponde au protocole `my-test-app`.

1. Modifiez votre `app.json` pour ajouter le scheme `my-test-app`.
2. Lancez votre serveur de développement : `npx expo start`.
3. Pour tester, nous n'allons pas nous envoyer un email à nous-mêmes. Nous allons utiliser la ligne de commande pour
   simuler un clic. Ouvrez un **nouveau terminal** et lancez :

```bash
# Si vous êtes sur Android (Émulateur)
npx uri-scheme open my-test-app:// --android

# Si vous êtes sur iOS (Simulateur)
npx uri-scheme open my-test-app:// --ios
```

**Question :** Que se passe-t-il sur l'émulateur ?

### Correction exercice 1

{collapsible="true"}
> **Résultat attendu :**
> Si l'application était fermée ou en arrière-plan, elle doit s'ouvrir et passer au premier plan.
>
> Si vous obtenez une erreur, essayez de relancer le prebuild ou le serveur de développement (`app.json` nécessite
parfois un redémarrage complet avec `npx expo start -c` pour vider le cache).
>
> *Note technique :* `npx uri-scheme` utilise en réalité `adb shell am start ...` sur Android et
`xcrun simctl openurl ...` sur iOS.

---

## 3. Récupérer les paramètres

Quand on fait du deep linking, on veut souvent passer des données.
Exemple : `cda-app://user/42` ou `cda-app://search?query=react`.

Avec Expo Router, c'est transparent via le hook `useLocalSearchParams`.

* Si le fichier est `app/user/[id].js`, l'URL `cda-app://user/42` remplira la variable `id` avec `42`.
* Si l'URL contient des paramètres de requête (`?query=react`), ils seront aussi dans l'objet retourné par le hook.

---

## TP Guidé : Le Lien de Parrainage (Referral System)

Nous allons simuler un système de parrainage. Le service marketing veut envoyer des liens du type
`cda-promo://offer/CODE_PROMO`. Quand l'utilisateur clique, il arrive sur une page spéciale qui affiche son code en
gros.

### Étape 1 : Configuration du Scheme

Dans `app.json`, définissez :

```json
"scheme": "cda-promo"
```

### Étape 2 : Création de la Route

Nous avons besoin d'une route dynamique pour capturer le code.
Créez le fichier : `app/offer/[code].js`.

```javascript
import {useLocalSearchParams, Stack, useRouter} from 'expo-router';
import {View, Text, StyleSheet, Button} from 'react-native';

export default function OfferScreen() {
    // 1. On récupère le paramètre dynamique de l'URL
    const {code} = useLocalSearchParams();
    const router = useRouter();

    return (
        <View style={styles.container}>
            {/* Configuration du Header spécifique à cet écran */}
            <Stack.Screen options={{title: 'Offre Spéciale 🎉'}}/>

            <Text style={styles.label}>Code Promo Reçu :</Text>

            {/* Affichage du code récupéré */}
            <Text style={styles.code}>{code}</Text>

            <Text style={styles.description}>
                Votre réduction a été appliquée automatiquement !
            </Text>

            <Button title="Retour à l'accueil" onPress={() => router.replace('/')}/>
        </View>
    );
}

const styles = StyleSheet.create({
    container: {flex: 1, alignItems: 'center', justifyContent: 'center', padding: 20, backgroundColor: '#f9f9f9'},
    label: {fontSize: 18, color: '#555'},
    code: {fontSize: 40, fontWeight: 'bold', color: '#6200ee', marginVertical: 20, letterSpacing: 2},
    description: {textAlign: 'center', color: '#888', marginBottom: 30}
});
```

### Étape 3 : Test en conditions réelles

1. Relancez le serveur (`npx expo start`).
2. Simulez l'ouverture via le terminal :
   ```bash
   npx uri-scheme open cda-promo://offer/SUPER_CDA_2024 --android
   ```

### Correction TP

{collapsible="true"}
> **Vérification :**
> 1. L'application doit s'ouvrir immédiatement (même si vous étiez sur l'accueil).
> 2. L'écran doit afficher "SUPER_CDA_2024" en gros et en violet.
> 3. Le titre de la page (Header) doit être "Offre Spéciale 🎉".
>
> Si cela ne marche pas :
> * Vérifiez que le fichier est bien nommé `[code].js` (avec les crochets).
> * Vérifiez qu'il est dans un dossier `app/offer/`.
> * Vérifiez que vous avez bien utilisé le scheme `cda-promo` dans la commande CLI.

---

## Auto-évaluation

Testez vos connaissances sur ce module court mais crucial.

### QCM

**1. Où doit-on définir le `scheme` de l'application ?**

1. Dans `app.json`
2. Dans `App.js`
3. Dans `package.json`

**2. Si j'ai la route `app/product/[id].js` et que j'ouvre l'URL `myscheme://product/123`, comment récupérer "123" dans
mon composant ?**


1. `const id = props.route.params.id;`
2. `const id = window.location.href;`
3. `const { id } = useLocalSearchParams();`

**3. Quelle commande permet de tester un deep link sur Android sans s'envoyer d'email ?**

1. `npx uri-scheme open ... --android`
2. `npx expo start --link`
3. `npm run android link`

### Questions Ouvertes

**4. Expliquez le rôle d'Expo Router lorsqu'un Deep Link atteint l'application.**

**5. Pourquoi faut-il choisir un nom de `scheme` original (ex: `cda-projet-x`) plutôt qu'un nom commun (
ex: `app`, `shop`) ?**

### Correction Auto-évaluation {collapsible="true"}

**Réponses QCM :**

1. **1** (`app.json` sous la clé `expo.scheme`).
2. **3** (C'est le hook standard d'Expo Router).
3. **1** (Cette commande utilise ADB pour envoyer un "Intent" au système Android).

**Réponses Questions Ouvertes :**

4. Lorsqu'un Deep Link réveille l'app, Expo Router intercepte l'URL fournie par le système d'exploitation. Il compare
   le chemin de l'URL (ex: `/offer/123`) avec l'arborescence des fichiers du dossier `app/`. S'il trouve une
   correspondance, il navigue automatiquement vers cet écran et injecte les paramètres.
5. Les schemes ne sont pas régulés centralement. Si deux applications installées sur le même téléphone utilisent le
     scheme `shop://`, quand l'utilisateur cliquera sur un lien, Android/iOS lui demandera de choisir quelle application
     ouvrir (dialogue de désambiguïsation), ce qui dégrade l'expérience utilisateur. Un nom unique évite ce conflit.

---

## Conclusion

Le Deep Linking est le pont entre votre application et le reste du monde numérique.
Grâce à **Expo Router**, la complexité technique a disparu : il suffit d'organiser ses fichiers correctement.

Maintenant que vous savez faire entrer les utilisateurs dans votre application depuis l'extérieur, nous allons voir
comment gérer les données une fois qu'ils sont à l'intérieur.
Rendez-vous au **Module 8 : State Management & Réseau** !

## Projets suggérés

* **Niveau Débutant :** Ajoutez un bouton "Partager" dans votre application qui copie le lien `monscheme://page/x` dans
  le presse-papier. Collez-le dans les notes du téléphone et cliquez dessus pour vérifier que ça rouvre l'app.
* **Niveau Intermédiaire :** Gérez une URL avec des Query Params complexes, ex:
  `myapp://search?q=chaussures&sort=price_asc`. Créez une page de recherche qui lit ces paramètres et affiche "
  Recherche : Chaussures, Tri : Prix croissant".