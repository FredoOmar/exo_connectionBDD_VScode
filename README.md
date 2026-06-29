# exo_connectionBDD_VScode

dans cette exercice nous allons mettre en pratique ce que vous avez vue jusq'a maintenan!

1- ouvre votre VScode et instaler l'extenssion postgresql de microsoft , une fois instaler, vous devez voir un icone d'elephan dans votre panelle a gauche.

clique dessus ![alt text](image.png)
 
2 - cloner le projet et lisez bien les consignes

3-  creer un fichier data.sql et a l'aide de ces scriptes vous pourriez creer une base de donner et un utilisateur avec ces privileges 

 
-- Créer l'utilisateur (avec mot de passe)
CREATE USER mon_utilisateur WITH PASSWORD 'mon_mot_de_passe';

-- Créer la base de données
CREATE DATABASE ma_base_de_donnees;

-- Donner tous les privilèges sur la base de données
GRANT ALL PRIVILEGES ON DATABASE ma_base_de_donnees TO mon_utilisateur;

-- Donner les droits sur le schéma public
GRANT ALL PRIVILEGES ON SCHEMA public TO mon_utilisateur;

-- Donner les droits sur toutes les tables existantes
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO mon_utilisateur;

-- Donner les droits sur toutes les séquences
GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA public TO mon_utilisateur;

-- Pour les futures tables créées
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL PRIVILEGES ON TABLES TO mon_utilisateur;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL PRIVILEGES ON SEQUENCES TO mon_utilisateur;

**ces code doit etre visible dans votre fichier data.sql**

4- creer un fichier schema.sql pour y placer les requette de creation de table et les les fonctions avenir.

5. pour la remplissage de votre connection posgres a vscode : suivez ces consignes:
                `  
                1-SERVER NAME (Nom du serveur)
                Si PostgreSQL est installé en local : localhost

                2. AUTHENTICATION TYPE (Type d'authentification)
                Laissez "Password" 

                3. USER NAME (Nom d'utilisateur)
                Entrez le nom d'utilisateur que vous avez créé

                Exemple : mon_utilisateur (celui que vous avez créé plus tôt)

                Par défaut pour PostgreSQL : postgres

                4. PASSWORD (Mot de passe)
                Entrez le mot de passe que vous avez défini

                Exemple : mon_mot_de_passe (celui que vous avez créé)

                5. SAVE PASSWORD (Enregistrer le mot de passe)
                ✅ Cochez si vous voulez que VS Code mémorise le mot de passe

                6. DATABASE NAME (Nom de la base de données)
                Entrez le nom de votre base de données

                Exemple : ma_base_de_donnees (celle que vous avez créée)

                Ou postgres (base système par défaut)

                7. CONNECTION NAME (Nom de la connexion)
                Un nom pour identifier cette connexion dans VS Code

                Exemple : Ma base de données locale ou BDD-Production

                8. SERVER GROUP (Groupe de serveurs)
                Laissez "Servers" par défaut


                CONNECTION PARAMETERS
                ├─ SERVER NAME *        : localhost
                ├─ AUTHENTICATION TYPE * : Password
                ├─ USER NAME *          : mon_utilisateur
                ├─ PASSWORD             : mon_mot_de_passe
                ├─ SAVE PASSWORD        : ☑ (coché)
                ├─ DATABASE NAME *      : ma_base_de_donnees
                ├─ CONNECTION NAME      : Ma BDD PostgreSQL
                └─ SERVER GROUP *       : Servers
`
6- voici le diagramme des tables 

        ┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│    fournisseur   │     │     client      │     │   reservation   │
├─────────────────┤     ├─────────────────┤     ├─────────────────┤
│ id_fournisseur  │────▶│ id_client       │◀────│ id_reservation  │
│ nom             │     │ nom             │     │ date_heure      │
│ adresse         │     │ prenom          │     │ nb_couverts     │
│ telephone       │     │ email           │     │ statut          │
│ email           │     │ telephone       │     │ id_client       │
│ note_qualite    │     │ date_naissance  │     │ id_table        │
└─────────────────┘     │ points_fidelite │     │ id_employe      │
          │              │ date_inscription│     │ observations    │
          │              └─────────────────┘     └─────────────────┘
          │                       │                         │
          ▼                       ▼                         ▼
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│     produit     │     │      table      │     │    employe      │
├─────────────────┤     ├─────────────────┤     ├─────────────────┤
│ id_produit      │     │ id_table        │     │ id_employe      │
│ nom             │     │ numero          │     │ nom             │
│ description     │     │ nb_places       │     │ prenom          │
│ prix_achat      │     │ type (salon/    │     │ role (chef/     │
│ prix_vente      │     │  salle/terrasse)│     │  sommelier/     │
│ stock_actuel    │     │ est_salon_privé │     │  serveur/       │
│ stock_alerte    │     │ id_reservation  │     │  manager)       │
│ unite_mesure    │     │  (NULL si libre)│     │ date_embauche   │
│ saison          │     └─────────────────┘     │ telephone       │
│ id_fournisseur  │                              │ email           │
│ allergenes      │                              │ salaire         │
│ categorie       │                              └─────────────────┘
└─────────────────┘                                      │
          │                                              │
          ▼                                              ▼
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   ligne_commande│     │    commande     │     │  accord_met_vin │
├─────────────────┤     ├─────────────────┤     ├─────────────────┤
│ id_ligne        │     │ id_commande     │     │ id_accord       │
│ id_commande     │────▶│ date_heure      │     │ id_produit      │
│ id_produit      │     │ statut          │     │ id_vin          │
│ quantite        │     │ montant_total   │     │ description     │
│ prix_unitaire   │     │ id_reservation  │     │ note_sommelier  │
│ reduction       │     │ id_employe      │     └─────────────────┘
└─────────────────┘     │ id_client       │
          │              │ type (salle/    │
          │              │  emporter)      │
          │              └─────────────────┘
          ▼
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│     menu        │     │   menu_plat     │     │    avis_client  │
├─────────────────┤     ├─────────────────┤     ├─────────────────┤
│ id_menu         │     │ id_menu         │     │ id_avis         │
│ nom             │     │ id_produit      │     │ id_client       │
│ saison          │────▶│ type_plat       │     │ note            │
│ prix            │     │  (entree/plat/  │     │ commentaire     │
│ description     │     │   dessert)      │     │ date_avis       │
│ nb_couverts_min │     │ ordre_service   │     │ reponse_gerant  │
│ nb_couverts_max │     └─────────────────┘     └─────────────────┘
└─────────────────┘


a- Écrivez le script SQL complet pour créer toutes les tables 

     NB: quand vous voyez TYPE (EX: type_plat ou type (salon/salle ...etc)) ces types doivent etre declarer avant leur tables respectif avec les scripts suiavnt: 
     CREATE TYPE nom_type_enum AS ENUM (
        'valeur1',
         'valeur2',
          'valeur3', 
          ...
          );

     ex:
     CREATE TYPE statut_reservation AS ENUM (
    'en_attente',
    'confirmee', 
    'annulee',
    'terminee'
);



