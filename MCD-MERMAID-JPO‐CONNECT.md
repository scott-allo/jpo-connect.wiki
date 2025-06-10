# Modèle Conceptuel de Données (MCD)

```mermaid
erDiagram

ETABLISSEMENT {
    int id_etablissement
    string nom
    string adresse
    string ville
    string code_postal
    string pays
    string description
    string image_url
}

JPO {
    int id_jpo
    string titre
    text description
    datetime date_debut
    datetime date_fin
    int capacite_max
    int inscrits
    timestamp date_creation
    tinyint actif
}

UTILISATEUR {
    int id_utilisateur
    string email
    string mot_de_passe
    string nom
    string prenom
    string telephone
    timestamp date_inscription
    tinyint compte_actif
    string provider
    string provider_id
}

ROLE {
    int id_role
    string nom
    string description
}

INSCRIPTION {
    int id_inscription
    timestamp date_inscription
    tinyint present
    int nombre_personnes
}

COMMENTAIRE {
    int id_commentaire
    text contenu
    timestamp date_creation
    tinyint modere
    tinyint note
}

NOTIFICATION {
    int id_notification
    string type
    string action
    text contenu
    timestamp date_envoi
    tinyint lu
    tinyint envoyee
}

LOG_ACTIVITE {
    int id
    string action
    string section
    timestamp date_action
    text details
}

CONTENU_SITE {
    int id
    string section
    string nom
    string contenu
    timestamp date_mise_a_jour
}

COMMENTAIRE ||--|| COMMENTAIRE : "repond_a"
ETABLISSEMENT ||--o{ JPO : "organise"
UTILISATEUR ||--o{ INSCRIPTION : "cree"
JPO ||--o{ INSCRIPTION : "concerne"
UTILISATEUR ||--o{ COMMENTAIRE : "publie"
JPO ||--o{ COMMENTAIRE : "recoit"
UTILISATEUR ||--o{ NOTIFICATION : "recoit"
JPO ||--o{ NOTIFICATION : "concerne"
UTILISATEUR ||--o{ LOG_ACTIVITE : "effectue"
UTILISATEUR ||--o{ CONTENU_SITE : "modifie"
UTILISATEUR ||--o{ ROLE : "appartient_a"
