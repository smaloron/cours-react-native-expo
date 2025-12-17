# Module 15 : Gestion des Formulaires et du Clavier

## Objectifs Pédagogiques

À la fin de ce module, vous serez capables de :
*   Maîtriser l'affichage des formulaires sans que le clavier virtuel ne cache les champs de saisie.
*   Gérer l'état des formulaires de manière performante avec `react-hook-form` pour éviter les re-rendus inutiles.
*   Sécuriser et valider les données saisies grâce à des schémas de validation robustes avec `Zod`.
*   Améliorer l'expérience utilisateur (UX) en gérant le focus et l'enchaînement automatique des champs.

## Introduction : Pourquoi les formulaires sont un enfer sur mobile ?

Imaginez que vous écrivez une lettre manuscrite importante. Soudain, quelqu'un pose sa main sur la moitié inférieure de votre feuille de papier. Vous continuez à écrire, mais vous ne voyez plus ce que vous faites. C'est frustrant et imprécis.

C'est exactement ce qui se passe sur mobile. Contrairement au web où le clavier est physique et séparé de l'écran, sur mobile, le clavier virtuel prend de la place. Il masque souvent 30 à 40% de l'écran. C'est le problème numéro 1 des développeurs web qui passent au mobile : le chevauchement (overlap).

De plus, sur un téléphone entrée de gamme, redessiner toute l'application à chaque fois que l'utilisateur tape une lettre (ce que fait `useState` par défaut) peut causer des ralentissements perceptibles.

Dans ce module, nous allons transformer cette expérience potentiellement frustrante en une interface fluide et professionnelle.

## Notions Abordées

| Notion | Compétence Visée (REAC) |
| :--- | :--- |
| `KeyboardAvoidingView` | Adapter l'interface aux contraintes physiques du mobile. |
| `react-hook-form` | Développer des composants d'interface optimisés. |
| Validation `Zod` | Implémenter des règles de gestion et de validation de données. |
| Gestion du Focus | Assurer une ergonomie et une accessibilité optimales. |

## 1. Le Clavier : Ami ou Ennemi ? (KeyboardAvoidingView)

### L'histoire
Vous venez de placer votre bouton "Se connecter" tout en bas de l'écran. C'est esthétique. L'utilisateur clique sur le champ "Email", le clavier monte... et votre bouton disparaît dessous. L'utilisateur est bloqué. Il ne peut pas valider sans masquer le clavier manuellement. C'est une impasse en termes d'expérience utilisateur.

### La Solution Technique
React Native fournit un composant natif pour cela : `KeyboardAvoidingView`. Son rôle est d'écouter les événements d'ouverture et de fermeture du clavier et d'ajuster la vue en conséquence.

Cependant, iOS et Android ne gèrent pas le clavier de la même façon :
*   **iOS :** Le clavier se superpose au contenu. Il faut souvent ajouter du `padding` pour pousser le contenu vers le haut.
*   **Android :** Le système redimensionne souvent la fenêtre de l'application automatiquement, mais pas toujours (dépend du `windowSoftInputMode` dans le Manifest).

<warning>
Le comportement est différent selon l'OS. Vous devrez souvent utiliser `Platform.OS` pour adapter la propriété `behavior`.
</warning>

### Diagramme de comportement

```plantuml
@startuml
skinparam packageStyle rectangle

rectangle "Écran Mobile" {
  ' Remplacement de area par rectangle ou card
  rectangle "Contenu Visible" as View
  rectangle "Clavier Virtuel" as Keyboard
}

' Remplacement de action par rectangle, agent ou usecase
rectangle "Sans KeyboardAvoidingView" as Action1
rectangle "Avec KeyboardAvoidingView" as Action2

Action1 -u-> View : Le clavier cache le bas\nde l'écran (Overlap)
Action2 --> View : La vue remonte ou rétrécit\npour rester visible

note right of Action2
  iOS : behavior="padding"
  Android : behavior="height" (souvent)
end note
@enduml
```

### Exemple Concret

```tsx
import React from 'react';
import { 
  KeyboardAvoidingView, 
  StyleSheet, 
  Platform, 
  TextInput, 
  View, 
  Button 
} from 'react-native';

export default function KeyboardExample() {
  return (
    <KeyboardAvoidingView
      // Sur iOS, on ajoute du padding pour pousser le contenu.
      // Sur Android, 'height' fonctionne souvent mieux.
      behavior={Platform.OS === 'ios' ? 'padding' : 'height'}
      style={styles.container}
    >
      <View style={styles.inner}>
        <TextInput 
            placeholder="Votre message..." 
            style={styles.input} 
        />
        <Button title="Envoyer" onPress={() => {}} />
      </View>
    </KeyboardAvoidingView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
  },
  inner: {
    flex: 1,
    justifyContent: 'flex-end', // Contenu en bas
    marginBottom: 36,
    padding: 24,
  },
  input: {
    height: 40,
    borderColor: '#ccc',
    borderWidth: 1,
    marginBottom: 20,
    paddingHorizontal: 10,
    borderRadius: 5,
  },
});
```

### Théorie
`KeyboardAvoidingView` agit comme un conteneur flexible. La propriété `behavior` est cruciale :
1.  `padding` : Ajoute du padding en bas de la vue égal à la hauteur du clavier. (Recommandé iOS).
2.  `height` : Réduit la hauteur de la vue pour qu'elle tienne dans l'espace restant. (Recommandé Android).
3.  `position` : Déplace la vue verticalement.

### Exercice 1 : Sauvez le bouton !
Créez un écran avec un titre tout en haut ("Connexion") et un champ de saisie + un bouton "Valider" tout en bas de l'écran.
Faites en sorte que lorsque vous cliquez sur le champ, le bouton "Valider" remonte au-dessus du clavier et reste accessible pour cliquer.

#### Correction exercice 1 {collapsible="true"}

```tsx
import React from 'react';
import { 
  KeyboardAvoidingView, 
  Platform, 
  StyleSheet, 
  Text, 
  TextInput, 
  TouchableOpacity, 
  View, 
  SafeAreaView 
} from 'react-native';

const LoginScreen = () => {
  return (
    <SafeAreaView style={{ flex: 1 }}>
      <KeyboardAvoidingView
        behavior={Platform.OS === "ios" ? "padding" : "height"}
        style={styles.container}
      >
        <View style={styles.header}>
          <Text style={styles.title}>Connexion</Text>
        </View>

        <View style={styles.footer}>
          <TextInput 
            style={styles.input} 
            placeholder="Email" 
            placeholderTextColor="#999"
          />
          <TouchableOpacity style={styles.button}>
            <Text style={styles.buttonText}>Valider</Text>
          </TouchableOpacity>
        </View>
      </KeyboardAvoidingView>
    </SafeAreaView>
  );
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
    // Pousse header en haut, footer en bas
    justifyContent: 'space-between', 
  },
  header: {
    padding: 20,
    alignItems: 'center',
  },
  title: {
    fontSize: 32,
    fontWeight: 'bold',
  },
  footer: {
    padding: 20,
    // Astuce : un petit paddingBottom supplémentaire
    paddingBottom: 40, 
  },
  input: {
    height: 50,
    backgroundColor: '#f0f0f0',
    borderRadius: 8,
    paddingHorizontal: 15,
    marginBottom: 15,
    fontSize: 16,
  },
  button: {
    backgroundColor: '#007AFF',
    height: 50,
    borderRadius: 8,
    justifyContent: 'center',
    alignItems: 'center',
  },
  buttonText: {
    color: 'white',
    fontSize: 18,
    fontWeight: '600',
  },
});

export default LoginScreen;
```

## 2. Performance et Gestion d'État (react-hook-form)

### L'histoire {id="l-histoire_3"}
Utiliser `useState` pour un formulaire, c'est comme appeler votre patron à chaque fois que vous tapez une lettre dans un rapport pour lui dire "J'ai ajouté un 'a'". C'est inefficace.
Si vous avez 10 champs, et que vous tapez vite, React va re-rendu (re-render) votre composant des centaines de fois. Sur un iPhone dernier cri, cela passe inaperçu. Sur un Android d'entrée de gamme, le clavier va commencer à ralentir (lag).

### La Solution : React Hook Form
Cette librairie utilise une approche "Uncontrolled" (non contrôlée). Au lieu de mettre à jour l'état React à chaque frappe, elle garde les valeurs en mémoire et ne déclenche des re-rendus que lorsque c'est strictement nécessaire (ex: affichage d'une erreur).

### Comparaison de Performance

```plantuml
@startuml
participant User
participant "React Component" as React
participant "React Hook Form" as RHF

== Approche Classique (useState) ==
User -> React : Tape "a"
React -> React : Re-render complet UI
User -> React : Tape "b"
React -> React : Re-render complet UI

== Approche React Hook Form ==
User -> RHF : Tape "a"
RHF -> RHF : Mise à jour interne (Silencieux)
User -> RHF : Tape "b"
RHF -> RHF : Mise à jour interne (Silencieux)
User -> React : Submit
React -> RHF : Récupère toutes les données
@enduml
```

### Exemple Concret {id="exemple-concret_3"}
Contrairement au web où on utilise `register`, en React Native, nous utilisons le composant `Controller` qui agit comme un pont (wrapper) entre la librairie et les composants natifs comme `TextInput`.

```tsx
import React from 'react';
import { Text, View, TextInput, Button, StyleSheet } from 'react-native';
import { useForm, Controller } from 'react-hook-form';

export default function OptimizedForm() {
  // 1. Initialisation du hook
  const { 
    control, 
    handleSubmit, 
    formState: { errors } 
  } = useForm();

  // 2. Fonction appelée seulement si tout est valide
  const onSubmit = (data: any) => console.log(data);

  return (
    <View style={styles.container}>
      {/* 3. Le Controller enveloppe l'input */}
      <Controller
        control={control}
        name="firstName" // Nom du champ dans l'objet de données
        rules={{ required: true }} // Validation basique
        render={({ field: { onChange, onBlur, value } }) => (
          <TextInput
            style={styles.input}
            onBlur={onBlur}
            onChangeText={onChange} // Lien direct ici
            value={value}
            placeholder="Prénom"
          />
        )}
      />
      {errors.firstName && 
        <Text style={styles.error}>Prénom requis.</Text>
      }

      <Button title="Soumettre" onPress={handleSubmit(onSubmit)} />
    </View>
  );
}

const styles = StyleSheet.create({
  container: { padding: 20 },
  input: { 
    borderWidth: 1, 
    borderColor: '#ccc', 
    padding: 10, 
    marginBottom: 5, 
    borderRadius: 5 
  },
  error: { color: 'red', marginBottom: 10 }
});
```

### Théorie {id="th-orie_2"}
*   **`useForm`** : Le hook principal. Il retourne `control` (le cerveau), `handleSubmit` (le gestionnaire de soumission) et `formState` (l'état, ex: erreurs, isSubmitting).
*   **`Controller`** : Indispensable en React Native. Il extrait les méthodes `onChange`, `onBlur` et la `value` pour les injecter dans le composant natif.

### Exercice 2 : Login Optimisé
Transformez un formulaire de Login (Email, Password) qui utilise `useState` pour utiliser `react-hook-form`.
Affichez une erreur en rouge si les champs sont vides.

#### Correction exercice 2 {collapsible="true"}

```tsx
import React from 'react';
import { 
  View, Text, TextInput, Button, StyleSheet 
} from 'react-native';
import { useForm, Controller } from 'react-hook-form';

// Interface pour typer nos données
interface FormData {
  email: string;
  pass: string;
}

export default function LoginHookForm() {
  const { 
    control, 
    handleSubmit, 
    formState: { errors } 
  } = useForm<FormData>();

  const onSubmit = (data: FormData) => {
    alert(`Connexion de : ${data.email}`);
  };

  return (
    <View style={styles.container}>
      <Text style={styles.label}>Email</Text>
      <Controller
        control={control}
        name="email"
        rules={{ 
          required: "L'email est obligatoire",
          pattern: {
            value: /\S+@\S+\.\S+/,
            message: "Format d'email invalide"
          }
        }}
        render={({ field: { onChange, onBlur, value } }) => (
          <TextInput
            style={[styles.input, errors.email && styles.inputError]}
            onBlur={onBlur}
            onChangeText={onChange}
            value={value}
            keyboardType="email-address"
            autoCapitalize="none"
          />
        )}
      />
      {errors.email && 
        <Text style={styles.errorText}>{errors.email.message}</Text>
      }

      <Text style={styles.label}>Mot de passe</Text>
      <Controller
        control={control}
        name="pass"
        rules={{ 
            required: "Mot de passe requis", 
            minLength: { value: 6, message: "Min 6 caractères"} 
        }}
        render={({ field: { onChange, onBlur, value } }) => (
          <TextInput
            style={[styles.input, errors.pass && styles.inputError]}
            onBlur={onBlur}
            onChangeText={onChange}
            value={value}
            secureTextEntry
          />
        )}
      />
      {errors.pass && 
        <Text style={styles.errorText}>{errors.pass.message}</Text>
      }

      <Button title="Se connecter" onPress={handleSubmit(onSubmit)} />
    </View>
  );
}

const styles = StyleSheet.create({
  container: { padding: 20, paddingTop: 50 },
  label: { fontWeight: 'bold', marginBottom: 5 },
  input: { 
    borderWidth: 1, 
    borderColor: '#ccc', 
    padding: 10, 
    borderRadius: 5, 
    marginBottom: 5 
  },
  inputError: { borderColor: 'red' },
  errorText: { color: 'red', fontSize: 12, marginBottom: 15 }
});
```

## 3. Validation de Schéma avec Zod

### L'histoire {id="l-histoire_2"}
Dans l'exercice précédent, nous avons écrit des règles de validation directement dans le JSX. Si le formulaire grandit, le code de la vue devient illisible, rempli de logique métier. C'est ce qu'on appelle du "code spaghetti".
De plus, comment vérifier que "Mot de passe" et "Confirmation" sont identiques avec de simples règles ? C'est complexe à maintenir.

### La Solution : Zod
`Zod` est une librairie de validation de schéma. Imaginez-la comme un vigile à l'entrée d'une boîte de nuit. Vous lui donnez la liste des règles (tenue correcte, âge, ID) à l'avance.
On couple `Zod` à `react-hook-form` via un **resolver**.

### Exemple Concret {id="exemple-concret_2"}

1.  Installez les dépendances : `npm install zod @hookform/resolvers`
2.  Définissez le schéma :

```tsx
import { z } from 'zod';
import { zodResolver } from '@hookform/resolvers/zod';

// Définition du schéma (Le vigile)
const signUpSchema = z.object({
  username: z.string().min(3, "Pseudo trop court (3 min)"),
  email: z.string().email("Email invalide"),
  // coerce transforme string "18" en number 18
  age: z.coerce.number().min(18, "Vous devez être majeur"), 
});

// Typage automatique TypeScript déduit du schéma !
type SignUpFormType = z.infer<typeof signUpSchema>;

// Dans le composant :
const { control, handleSubmit } = useForm<SignUpFormType>({
  resolver: zodResolver(signUpSchema) // On branche le vigile ici
});
```

### Théorie {id="th-orie_1"}
La séparation des préoccupations (Separation of Concerns) est clé.
*   **La Vue (JSX)** ne s'occupe que de l'affichage.
*   **Le Schéma (Zod)** centralise toute la logique de validation.
    C'est beaucoup plus facile à tester et à maintenir.

### Exercice 3 : Validation Stricte
Créez un formulaire d'inscription avec : Email, Mot de Passe et Confirmation Mot de Passe.
Utilisez `Zod` pour valider que :
1.  L'email est valide.
2.  Le mot de passe fait au moins 8 caractères.
3.  La confirmation est **identique** au mot de passe (Indice : `.refine` dans Zod).

#### Correction exercice 3 {collapsible="true"}

```tsx
import React from 'react';
import { 
  View, Text, TextInput, Button, StyleSheet 
} from 'react-native';
import { useForm, Controller } from 'react-hook-form';
import { z } from 'zod';
import { zodResolver } from '@hookform/resolvers/zod';

// 1. Définition du schéma
const registerSchema = z.object({
  email: z.string().email("Format email invalide"),
  password: z.string().min(8, "Mot de passe : 8 caractères min."),
  confirmPassword: z.string(),
}).refine((data) => data.password === data.confirmPassword, {
  message: "Les mots de passe ne correspondent pas",
  path: ["confirmPassword"], // Où afficher l'erreur
});

type RegisterFormData = z.infer<typeof registerSchema>;

export default function RegisterWithZod() {
  const { 
    control, 
    handleSubmit, 
    formState: { errors } 
  } = useForm<RegisterFormData>({
    resolver: zodResolver(registerSchema),
  });

  const onSubmit = (data: RegisterFormData) => {
    console.log("Données valides :", data);
  };

  return (
    <View style={styles.container}>
      {/* Champ Email */}
      <Text>Email</Text>
      <Controller
        control={control}
        name="email"
        render={({ field: { onChange, onBlur, value } }) => (
          <TextInput 
            style={styles.input} 
            onBlur={onBlur} 
            onChangeText={onChange} 
            value={value} 
            autoCapitalize="none"
          />
        )}
      />
      {errors.email && 
        <Text style={styles.error}>{errors.email.message}</Text>
      }

      {/* Champ Password */}
      <Text>Mot de passe</Text>
      <Controller
        control={control}
        name="password"
        render={({ field: { onChange, onBlur, value } }) => (
          <TextInput 
            style={styles.input} 
            onBlur={onBlur} 
            onChangeText={onChange} 
            value={value} 
            secureTextEntry 
          />
        )}
      />
      {errors.password && 
        <Text style={styles.error}>{errors.password.message}</Text>
      }

      {/* Champ Confirm */}
      <Text>Confirmer</Text>
      <Controller
        control={control}
        name="confirmPassword"
        render={({ field: { onChange, onBlur, value } }) => (
          <TextInput 
            style={styles.input} 
            onBlur={onBlur} 
            onChangeText={onChange} 
            value={value} 
            secureTextEntry 
          />
        )}
      />
      {errors.confirmPassword && 
        <Text style={styles.error}>{errors.confirmPassword.message}</Text>
      }

      <Button title="S'inscrire" onPress={handleSubmit(onSubmit)} />
    </View>
  );
}

const styles = StyleSheet.create({
  container: { padding: 20, paddingTop: 50 },
  input: { 
    borderWidth: 1, 
    borderColor: '#ccc', 
    padding: 10, 
    borderRadius: 5, 
    marginBottom: 5 
  },
  error: { color: 'red', fontSize: 12, marginBottom: 15 }
});
```

## 4. Gestion du Focus (L'Art de la Fluidité)

### L'histoire {id="l-histoire_1"}
Avez-vous remarqué sur les bonnes applications : quand vous remplissez l'email et appuyez sur "Suivant" sur le clavier, le curseur saute automatiquement dans le champ "Mot de passe".
Sur les mauvaises applications, le clavier se ferme, et vous devez cliquer manuellement sur le champ suivant. C'est irritant et interrompt le flux de l'utilisateur.

### La Solution : Refs et onSubmitEditing
Nous allons utiliser le système de référence (`ref`) de React pour piloter les inputs comme des marionnettes.

### Exemple Concret {id="exemple-concret_1"}

```tsx
import React, { useRef } from 'react';
import { TextInput, View } from 'react-native';

export default function FocusFlow() {
  // 1. Créer une référence pour le 2ème input
  const passwordRef = useRef<TextInput>(null);

  return (
    <View style={{ padding: 50 }}>
      <TextInput
        placeholder="Email"
        returnKeyType="next" // Change le bouton "Entrée" en "Suivant"
        // 2. Quand on appuie sur "Suivant"...
        onSubmitEditing={() => {
          // ... on donne le focus au suivant
          passwordRef.current?.focus();
        }}
        blurOnSubmit={false} // Empêche le clavier de se fermer
      />

      <TextInput
        ref={passwordRef} // 3. On attache la référence ici
        placeholder="Mot de passe"
        returnKeyType="done"
      />
    </View>
  );
}
```

## TP Récapitulatif : Le Formulaire "Pro"

Vous allez créer un écran complet de **"Création de Profil Utilisateur"**.

**Spécifications :**
1.  **Structure :** Champs Nom, Prénom, Email, Téléphone, Bio (multiligne).
2.  **Validation (Zod) :**
    *   Nom/Prénom : min 2 caractères.
    *   Email : format valide.
    *   Téléphone : doit contenir 10 chiffres (regex ou longueur).
    *   Bio : max 100 caractères.
3.  **UX :**
    *   Utiliser `KeyboardAvoidingView` pour ne rien cacher.
    *   Le bouton "Suivant" du clavier doit passer au champ suivant (Nom -> Prénom -> Email...).
    *   Le clavier doit être adapté (Clavier numérique pour le téléphone, Clavier email pour l'email).
4.  **Feedback :**
    *   Afficher les erreurs en rouge sous chaque champ.
    *   Le bouton "Sauvegarder" doit être désactivé ou changer d'apparence si le formulaire n'est pas valide (utilisez `formState.isValid`).

<note>
Astuce : Pour le champ "Bio" (multiligne), le `returnKeyType` ne fonctionne pas toujours comme "Next" car "Entrée" sert à aller à la ligne.
</note>

#### Correction du TP {collapsible="true"}

```tsx
import React, { useRef } from 'react';
import { 
  View, 
  Text, 
  TextInput, 
  TouchableOpacity, 
  StyleSheet, 
  KeyboardAvoidingView, 
  Platform, 
  ScrollView,
  SafeAreaView
} from 'react-native';
import { useForm, Controller } from 'react-hook-form';
import { z } from 'zod';
import { zodResolver } from '@hookform/resolvers/zod';

// --- 1. Schéma Zod ---
const profileSchema = z.object({
  firstName: z.string().min(2, "Prénom trop court"),
  lastName: z.string().min(2, "Nom trop court"),
  email: z.string().email("Email invalide"),
  phone: z.string()
    .length(10, "Doit contenir 10 chiffres")
    .regex(/^\d+$/, "Chiffres uniquement"),
  bio: z.string().max(100, "Bio trop longue (max 100)"),
});

type ProfileForm = z.infer<typeof profileSchema>;

export default function ProfileCreationScreen() {
  // --- 2. Hooks & Refs ---
  const { 
    control, 
    handleSubmit, 
    formState: { errors, isValid } 
  } = useForm<ProfileForm>({
    resolver: zodResolver(profileSchema),
    mode: 'onBlur', // Valider quand on quitte le champ
  });

  const lastNameRef = useRef<TextInput>(null);
  const emailRef = useRef<TextInput>(null);
  const phoneRef = useRef<TextInput>(null);
  const bioRef = useRef<TextInput>(null);

  const onSubmit = (data: ProfileForm) => {
    console.log("Profil créé :", data);
    alert("Profil sauvegardé !");
  };

  return (
    <SafeAreaView style={{ flex: 1, backgroundColor: '#fff' }}>
      <KeyboardAvoidingView 
        style={{ flex: 1 }}
        behavior={Platform.OS === 'ios' ? 'padding' : 'height'}
        keyboardVerticalOffset={Platform.OS === 'ios' ? 0 : 20}
      >
        <ScrollView contentContainerStyle={styles.scrollContent}>
          <Text style={styles.title}>Créer mon profil</Text>

          {/* --- Prénom --- */}
          <View style={styles.inputGroup}>
            <Text style={styles.label}>Prénom</Text>
            <Controller
              control={control}
              name="firstName"
              render={({ field: { onChange, onBlur, value } }) => (
                <TextInput
                  style={[
                    styles.input, 
                    errors.firstName && styles.errorBorder
                  ]}
                  placeholder="Jean"
                  onBlur={onBlur}
                  onChangeText={onChange}
                  value={value}
                  returnKeyType="next"
                  onSubmitEditing={() => lastNameRef.current?.focus()}
                  blurOnSubmit={false}
                />
              )}
            />
            {errors.firstName && 
              <Text style={styles.errorText}>
                {errors.firstName.message}
              </Text>
            }
          </View>

          {/* --- Nom --- */}
          <View style={styles.inputGroup}>
            <Text style={styles.label}>Nom</Text>
            <Controller
              control={control}
              name="lastName"
              render={({ field: { onChange, onBlur, value } }) => (
                <TextInput
                  ref={lastNameRef}
                  style={[
                    styles.input, 
                    errors.lastName && styles.errorBorder
                  ]}
                  placeholder="Dupont"
                  onBlur={onBlur}
                  onChangeText={onChange}
                  value={value}
                  returnKeyType="next"
                  onSubmitEditing={() => emailRef.current?.focus()}
                  blurOnSubmit={false}
                />
              )}
            />
            {errors.lastName && 
              <Text style={styles.errorText}>
                {errors.lastName.message}
              </Text>
            }
          </View>

          {/* --- Email --- */}
          <View style={styles.inputGroup}>
            <Text style={styles.label}>Email</Text>
            <Controller
              control={control}
              name="email"
              render={({ field: { onChange, onBlur, value } }) => (
                <TextInput
                  ref={emailRef}
                  style={[
                    styles.input, 
                    errors.email && styles.errorBorder
                  ]}
                  placeholder="jean.dupont@mail.com"
                  keyboardType="email-address"
                  autoCapitalize="none"
                  onBlur={onBlur}
                  onChangeText={onChange}
                  value={value}
                  returnKeyType="next"
                  onSubmitEditing={() => phoneRef.current?.focus()}
                  blurOnSubmit={false}
                />
              )}
            />
            {errors.email && 
              <Text style={styles.errorText}>{errors.email.message}</Text>
            }
          </View>

          {/* --- Téléphone --- */}
          <View style={styles.inputGroup}>
            <Text style={styles.label}>Téléphone</Text>
            <Controller
              control={control}
              name="phone"
              render={({ field: { onChange, onBlur, value } }) => (
                <TextInput
                  ref={phoneRef}
                  style={[
                    styles.input, 
                    errors.phone && styles.errorBorder
                  ]}
                  placeholder="0612345678"
                  keyboardType="number-pad" // Clavier numérique
                  onBlur={onBlur}
                  onChangeText={onChange}
                  value={value}
                  returnKeyType="done" 
                />
              )}
            />
            {errors.phone && 
              <Text style={styles.errorText}>{errors.phone.message}</Text>
            }
          </View>

           {/* --- Bio --- */}
           <View style={styles.inputGroup}>
            <Text style={styles.label}>Bio</Text>
            <Controller
              control={control}
              name="bio"
              render={({ field: { onChange, onBlur, value } }) => (
                <TextInput
                  ref={bioRef}
                  style={[
                    styles.input, 
                    styles.textArea, 
                    errors.bio && styles.errorBorder
                  ]}
                  placeholder="Dites-nous en plus..."
                  multiline
                  numberOfLines={4}
                  onBlur={onBlur}
                  onChangeText={onChange}
                  value={value}
                  textAlignVertical="top"
                />
              )}
            />
            {errors.bio && 
              <Text style={styles.errorText}>{errors.bio.message}</Text>
            }
          </View>

          {/* --- Bouton Submit --- */}
          <TouchableOpacity 
            style={[styles.button, !isValid && styles.buttonDisabled]} 
            onPress={handleSubmit(onSubmit)}
            disabled={!isValid}
          >
            <Text style={styles.buttonText}>Sauvegarder</Text>
          </TouchableOpacity>

        </ScrollView>
      </KeyboardAvoidingView>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  scrollContent: { padding: 20 },
  title: { 
    fontSize: 28, 
    fontWeight: 'bold', 
    marginBottom: 20, 
    color: '#333' 
  },
  inputGroup: { marginBottom: 15 },
  label: { 
    fontSize: 16, 
    marginBottom: 5, 
    color: '#555', 
    fontWeight: '600' 
  },
  input: { 
    backgroundColor: '#f9f9f9', 
    borderWidth: 1, 
    borderColor: '#ddd', 
    borderRadius: 8, 
    padding: 12, 
    fontSize: 16 
  },
  textArea: { height: 100 },
  errorBorder: { borderColor: '#ff4444', backgroundColor: '#fff0f0' },
  errorText: { color: '#ff4444', fontSize: 12, marginTop: 4 },
  button: { 
    backgroundColor: '#007AFF', 
    padding: 16, 
    borderRadius: 12, 
    alignItems: 'center', 
    marginTop: 10 
  },
  buttonDisabled: { backgroundColor: '#aaccff' },
  buttonText: { color: '#fff', fontSize: 18, fontWeight: 'bold' }
});
```

## Auto-évaluation

Testez vos connaissances sur ce module crucial.

<div>
Sur iOS, quelle propriété `behavior` est généralement recommandée pour `KeyboardAvoidingView` ?

1. `height`
2. `position`
3. `padding`
4. `absolute`

</div>

<div>

Pourquoi `react-hook-form` est-il plus performant que `useState` pour les gros formulaires ?

1. Il utilise Redux en arrière-plan.
2. Il réduit le nombre de re-renders (composants non contrôlés).
3. Il désactive le clavier virtuel.
4. Il compile le code en C++.
</div>

<div>
Quel composant de `react-hook-form` est indispensable pour connecter un `TextInput` React Native ?

1. `<Register />`
2. `<Field />`
3. `<Controller />`
4. `<InputWrapper />`
</div>

<div>
Dans Zod, comment vérifier que deux champs sont identiques (ex: mot de passe et confirmation) ?

1. `z.string().sameAs('password')`
2. En utilisant `.refine()` sur l'objet parent.
3. C'est impossible avec Zod, il faut le faire dans le `onSubmit`.
4. `z.equal()`
</div>

<div>
Comment passer le focus au champ suivant lorsqu'on appuie sur "Suivant" sur le clavier ?
(Question ouverte)
</div>

#### Correction Auto-évaluation {collapsible="true"}

1.  **3. `padding`** : C'est le comportement standard pour éviter l'overlap sur iOS.
2.  **2. Il réduit le nombre de re-renders** : En stockant les valeurs via des références (refs) et en ne mettant à jour l'UI que si nécessaire, il évite de redessiner tout le composant à chaque frappe.
3.  **3. `<Controller />`** : React Native n'utilise pas le DOM HTML standard, donc la méthode `register` (basée sur les refs HTML) ne suffit pas. `Controller` fait le pont.
4.  **2. En utilisant `.refine()` sur l'objet parent** : On valide l'objet global pour comparer deux de ses propriétés.
5.  **Réponse ouverte :** Il faut utiliser la propriété `ref` sur le deuxième champ, et appeler la méthode `.focus()` de cette ref dans l'événement `onSubmitEditing` du premier champ.

## Conclusion

Bravo ! Vous avez survécu à la complexité des formulaires mobiles. Vous savez maintenant :
1.  Empêcher le clavier de détruire votre mise en page (`KeyboardAvoidingView`).
2.  Gérer des formulaires complexes sans ralentir l'application (`react-hook-form`).
3.  Valider vos données comme un pro (`Zod`).
4.  Offrir une expérience utilisateur fluide avec la gestion du focus.

Ces compétences distinguent immédiatement une application "amateur" d'une application "professionnelle".

### Pour aller plus loin
*   Regardez la librairie `react-native-keyboard-aware-scroll-view` si `KeyboardAvoidingView` ne suffit pas (cas très complexes avec scroll).
*   Explorez les masques de saisie (ex: formatage automatique du numéro de téléphone) avec des librairies tierces.

## Suggestions de Projets

*   **Niveau Débutant : "Page de Contact"**
    *   Un formulaire simple : Sujet, Email, Message.
    *   Validation : Message min 20 caractères.
    *   Le bouton envoie un `alert()` avec le JSON.

*   **Niveau Intermédiaire : "Checkout E-commerce"**
    *   Formulaire multi-étapes (Wizard).
    *   Étape 1 : Adresse de livraison (avec flux de focus).
    *   Étape 2 : Infos Carte Bancaire (Validation stricte avec Regex via Zod).
    *   Gérez le clavier numérique pour le code postal et la carte.