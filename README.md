# TP React Débutant

## Description
Ce TP a pour objectif d’apprendre les bases de React à travers des exercices simples et pratiques. Il couvre :  

- La création de **formulaires contrôlés et non-contrôlés**  
- Le **partage de données** entre composants (lifting state up)  
- L’utilisation du **contexte React** pour gérer des informations globales  

Chaque étape est expliquée de manière progressive pour faciliter la compréhension.

## Fonctionnalités du TP
1. **Formulaire contrôlé** : Les champs sont liés à l’état (`useState`) et se mettent à jour automatiquement.  
2. **Formulaire non-contrôlé** : Les champs récupèrent directement leur valeur grâce à des références (`useRef`).  
3. **Affichage des formulaires** : Les deux types de formulaires sont affichés dans l’application principale (`App.js`).  
4. **Partage d’état entre parent et enfant** : Un convertisseur de température montre comment un parent peut gérer l’état et le partager à un composant enfant.  
5. **Contexte utilisateur** : Utilisation de `createContext` et `useContext` pour gérer et partager les informations d’un utilisateur à travers plusieurs composants.  

## Installation et démarrage
Pour lancer le projet :  

```bash
npx create-react-app tp-react-debutant
cd tp-react-debutant
npm start
```
Le projet s’ouvre automatiquement dans le navigateur.
## Résultat attendu
L’application finale permet :
- De remplir et soumettre un formulaire contrôlé et un formulaire non-contrôlé
- De saisir une température et de la voir mise à jour en temps réel
- De voir l’état d’un utilisateur (connecté ou déconnecté) grâce au contexte
  
https://github.com/user-attachments/assets/d771eee7-50df-49d8-9eda-1bfd4d661e0a






















