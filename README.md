# Projet-ProgramationMobileAstridRafMax

# Cahier des charges

| **Rubrique** | **Votre réponse** |
|---|---|
| **Nom de l'application** | GetYourFood |
| **Membres du groupe et rôles** | Astrid : Responsable interface<br>Maximilien : Responsable interface<br>Rafaël : Responsable qualité et temps |
| **Problème résolu (1 phrase)** | L'application permet de garder une trace des restaurants que l'on souhaite essayer et de ceux que l'on a déjà visités, afin de ne jamais oublier une bonne adresse. |
| **Public visé (1 phrase)** | Toute personne aimant découvrir de nouveaux restaurants et souhaitant organiser ses sorties au restaurant. |
| **Fonctionnalités indispensables** | - Afficher une liste de restaurants avec leur nom et leur catégorie.<br>- Consulter les détails d'un restaurant (nom, adresse, type de cuisine et description).<br>- Ajouter un restaurant grâce à un formulaire.<br>- Vérifier que les champs obligatoires sont remplis.<br>- Marquer un restaurant comme « À tester » ou « Déjà testé ».<br>- Sauvegarder le dernier filtre utilisé avec SharedPreferences. |
| **Fonctionnalités souhaitables** | - Filtrer les restaurants selon leur statut (« À tester » ou « Déjà testé »).<br>- Rechercher un restaurant par son nom.<br>- Ajouter une note personnelle après avoir visité un restaurant. |
| **Fonctionnalités bonus** | - Ajouter des restaurants aux favoris.<br>- Classer les restaurants selon leur note.<br>- Ajouter une fourchette de prix (€, €€, €€€). |
| **Écrans (1 phrase par écran)** | **1. MainActivity :** écran principal affichant la liste des restaurants avec leur nom, leur catégorie et leur statut.<br><br>**2. DetailActivity :** écran affichant les informations détaillées du restaurant sélectionné (adresse, type de cuisine, description et note personnelle).<br><br>**3. AjoutActivity :** écran contenant un formulaire permettant d'ajouter un restaurant à la liste. |
| **Données manipulées** | Un restaurant contient : un nom, une adresse, un type de cuisine, une description, une fourchette de prix, un statut (« À tester » ou « Déjà testé ») et éventuellement une note personnelle. |


test
| **Données sauvegardées (SharedPreferences)** | Le dernier filtre sélectionné (« Tous », « À tester » ou « Déjà testés ») est sauvegardé afin d'être conservé lorsque l'utilisateur ferme et relance l'application. |