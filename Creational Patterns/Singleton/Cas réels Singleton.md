# Cas d'utilisation réels du Design Pattern : Singleton

Ce document détaille plusieurs cas réels d'application du patron **Singleton**, analysés à travers leur situation métier, une analogie concrète, le problème rencontré sans le patron et la solution apportée.

---

## Cas 1 : Gestionnaire de Pool de Connexions à la Base de Données

### 1. Situation / Contexte
Un serveur web gère des milliers de requêtes d'utilisateurs par minute. Ouvrir et fermer une connexion réseau physique vers la base de données à chaque requête est extrêmement lourd et lent. Le système maintient donc un "pool" (une réserve) de connexions ouvertes et réutilisables.

### 2. Analogie de la vie quotidienne
Une station de taxis centrale dans une grande entreprise. Au lieu d'acheter une voiture pour chaque employé, l'entreprise gère une flotte unique. La station centrale contrôle et distribue les clés des véhicules disponibles aux employés qui en ont besoin, puis les récupère une fois le déplacement terminé.

### 3. Le Problème (sans Singleton)
Si différentes parties de l'application (Gestion des utilisateurs, Facturation, Catalogue) créent chacune leur propre gestionnaire de pool, plusieurs réserves de connexions indépendantes sont ouvertes. Le serveur de base de données se retrouve rapidement saturé, refuse les nouvelles connexions et fait planter l'application.

### 4. La Solution (avec Singleton)
Un unique objet `GestionnaireDePool` est créé pour toute l'application. Il centralise la distribution des connexions réseau, garantit le respect de la limite maximale tolérée par le serveur et évite tout gaspillage de ressources.

---

## Cas 2 : Gestionnaire de Configuration Centralisé

### 1. Situation / Contexte
Une application possède des paramètres globaux lus au démarrage depuis un fichier de configuration ou des variables d'environnement (URL des serveurs, clés d'API, limites de temps d'attente, mode sombre/clair).

### 2. Analogie de la vie quotidienne
Le panneau d'affichage officiel à l'entrée d'un immeuble commercial. Il indique les consignes de sécurité, les horaires d'ouverture et le règlement intérieur. Il n'existe qu'un seul panneau de référence, consulté par tous les visiteurs et employés.

### 3. Le Problème (sans Singleton)
Si chaque composant relit le fichier de configuration sur le disque dur dès qu'il a besoin d'une information, l'application subit d'importantes baisses de performance. De plus, si un paramètre est modifié en mémoire par un composant, les autres parties du programme risquent de travailler avec des valeurs obsolètes ou incohérentes.

### 4. La Solution (avec Singleton)
Un Singleton charge l'ensemble des paramètres en mémoire une seule fois lors du démarrage. Il offre un point d'accès global unique en lecture pour toute l'application, garantissant que tous les modules partagent la même vision exacte de la configuration.

---

## Cas 3 : Journaliseur d'Événements (System Logger)

### 1. Situation / Contexte
Une application doit enregistrer l'ensemble des événements, erreurs et avertissements dans un fichier journal (*log file*) unique sur le disque ou vers un service de surveillance centralisé.

### 2. Analogie de la vie quotidienne
Le registre de sécurité à l'accueil d'une usine. Tous les gardiens, employés et visiteurs qui entrent ou sortent inscrivent leurs passages chronologiquement dans le même registre physique officiel.

### 3. Le Problème (sans Singleton)
Si plusieurs modules créent leurs propres objets de journalisation, ils tenteront tous d'écrire simultanément dans le même fichier sur le disque. Cela provoque des conflits d'accès (fichier verrouillé), des pertes de données ou un mélange d'erreurs incohérent impossible à relire.

### 4. La Solution (avec Singleton)
Le journaliseur est implémenté en Singleton. Il reçoit toutes les demandes de logs provenant des différents coins de l'application et gère l'écriture dans le fichier de manière centralisée, ordonnée et sécurisée.

---

## Cas 4 : Gestionnaire de Cache en Mémoire

### 1. Situation / Contexte
Pour accélérer les temps de réponse, une application conserve en mémoire vive (RAM) les données fréquemment consultées (ex. le profil de l'utilisateur connecté ou le catalogue de produits).

### 2. Analogie de la vie quotidienne
Un réfrigérateur partagé dans une colocation. Tout le monde y dépose de la nourriture et tout le monde y vérifie ce qui est disponible avant de décider d'aller faire des courses.

### 3. Le Problème (sans Singleton)
Si chaque partie de l'application possède son propre cache isolé, la mémoire de la machine est gaspillée par des doublons. Pire encore, si le composant de facturation met à jour l'adresse du client dans son propre cache, le composant d'expédition continuera d'utiliser l'ancienne adresse stockée dans son cache local.

### 4. La Solution (avec Singleton)
Un Singleton met à disposition un espace mémoire unique et partagé. Lorsqu'une donnée est mise à jour ou invalidée, le changement est immédiatement effectif et visible pour l'ensemble du système.