# Modèle Conceptuel de Données (MCD)

```mermaid
erDiagram

UTILISATEUR {
    int id
    varchar(255) email
    varchar(255) mot_de_passe
    varchar(100) nom
    varchar100) prenom
    varchar(20) telephone
    timestamp date_inscription
    tinyint compte_actif
    int id_role
    varchar(50) provider
    varchar(255) provider_id
}

ROLE {
    int id
    varchar(50) nom
    text description
}

ETABLISSEMENT {
    int id
    varchar(100) nom
    varchar(255) adresse
    varchar(100) ville
    varchar(10) code_postal
    varchar(50) pays
    text description
    varchar(255) image_url
}

JPO {
    int id
    varchar(255) titre
    text description
    datetime date_debut
    datetime date_fin
    int capacite_max
    int inscrits
    int id_etablissement
    timestamp date_creation
    int createur_id
    tinyint actif
}

INSCRIPTION {
    int id
    int id_utilisateur
    int id_jpo
    timestamp date_inscription
    tinyint present
    int nombre_personnes
}

COMMENTAIRE {
    int id
    text contenu
    timestamp date_creation
    int id_utilisateur
    int id_jpo
    int id_commentaire_parent
    tinyint modere
    tinyint note
}

NOTIFICATION {
    int id
    varchar(50) type
    text contenu
    timestamp date_envoi
    int id_jpo
    int id_utilisateur
    tinyint lu
    tinyint envoyee
}

CONTENU_SITE {
    int id
    varchar(50) section
    text contenu
    timestamp date_mise_a_jour
    int auteur_mise_a_jour
}

LOG_ACTIVITE {
    int id
    varchar(255) action
    timestamp date_action
    int id_utilisateur
    text details
}

UTILISATEUR ||--o{ INSCRIPTION : inscrit
UTILISATEUR ||--o{ COMMENTAIRE : publie
UTILISATEUR ||--o{ NOTIFICATION : recoit
UTILISATEUR ||--o{ LOG_ACTIVITE : effectue
UTILISATEUR ||--o{ CONTENU_SITE : met_a_jour
UTILISATEUR }o--|| ROLE : appartient_a

ETABLISSEMENT ||--o{ JPO : organise

JPO ||--o{ INSCRIPTION : concerne
JPO ||--o{ COMMENTAIRE : recoit
JPO ||--o{ NOTIFICATION : genere
JPO }o--|| UTILISATEUR : cree_par

COMMENTAIRE ||--o{ COMMENTAIRE : repond_a

```
