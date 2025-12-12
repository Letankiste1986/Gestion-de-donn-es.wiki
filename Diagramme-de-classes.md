```mermaid
classDiagram
    %% --- CLASSES ABSTRAITES ---
    class Personne {
        <<Abstract>>
        -id: int
        -nom: String
        -prenom: String
        -email: String
        -telephone: String
        -adresse: String
    }

    class BienImmobilier {
        <<Abstract>>
        -id_bien: int
        -adresse: String
        -prix_demande: Float
        -revenu_cadastral: Float
        -statut: EnumStatut
        -surface_habitable: Float
        +estDisponible() Boolean
        +publierAnnonce() void
        +changerStatut(nouveauStatut) void
    }

    %% --- ACTEURS ---
    class Collaborateur {
        -id_collaborateur: int
        -login: String
        -date_embauche: Date
        +proposerCreneaux(visite: Visite) void
        +enregistrerVisite(visite: Visite) void
        +communiquerInfos(acheteur: Acheteur) void
        +gererBien(bien: BienImmobilier) void
    }

    class Acheteur {
        -budget_max: Float
        -critere_ville: String
        -critere_surface_min: Float
        +rechercherBien() List~Bien~
        +demanderVisite(bien: BienImmobilier) void
        +validerCreneau(date: Date) Boolean
        +demanderAutreSlot() void
        +faireOffre(bien: BienImmobilier, montant: Float) Offre
    }

    class Vendeur {
        -coordonnees_bancaires: String
        -disponibilites: String
        +validerDisponibilite(date: Date) Boolean
        +accepterOffre(offre: Offre) Boolean
    }

    %% --- TYPES DE BIENS ---
    class Maison {
        -nb_facades: int
        -jardin: Boolean
        -nb_chambres: int
        -annee_construction: int
        -type_chauffage: String
    }

    class Appartement {
        -etage: int
        -charges_copro: Float
        -ascenseur: Boolean
        -balcon: Boolean
        -nb_sdb: int
    }

    class Terrain {
        -constructible: Boolean
        -viabilise: Boolean
        -type_sol: String
    }

    %% --- CLASSES D'ASSOCIATION / EVENEMENTS ---
    class Visite {
        -id_visite: int
        -date_heure: DateTime
        -statut: EnumStatutVisite
        -compte_rendu: String
        +confirmer() void
        +annuler() void
        +setCompteRendu(texte: String) void
    }

    class Offre {
        -id_offre: int
        -montant: Float
        -date_offre: Date
        -statut: EnumStatutOffre
        +accepter() void
        +refuser() void
        +contreProposer(montant: Float) void
    }

    class Facture {
        -id_facture: int
        -montant_total: Float
        -date_emission: Date
        +genererPDF() Blob
        +envoyerAuNotaire() void
    }

    class Satisfaction {
        -note: int
        -commentaire: String
        -date: Date
    }

    %% --- RELATIONS D'HERITAGE ---
    Personne <|-- Collaborateur
    Personne <|-- Acheteur
    Personne <|-- Vendeur

    BienImmobilier <|-- Maison
    BienImmobilier <|-- Appartement
    BienImmobilier <|-- Terrain

    %% --- RELATIONS D'ASSOCIATION ---
    Collaborateur "1" --> "*" BienImmobilier : Gere >
    Vendeur "1" --> "*" BienImmobilier : Possede >
    
    Acheteur "1" --> "*" Visite : Demande >
    Collaborateur "1" --> "*" Visite : Organise >
    BienImmobilier "1" --> "*" Visite : Concerne >
    
    Acheteur "1" --> "*" Offre : Emet >
    BienImmobilier "1" --> "*" Offre : Reçoit >
    
    Offre "1" --> "0..1" Facture : Genere >
    
    Acheteur "1" --> "*" Satisfaction : Donne >
    Visite "1" --> "0..1" Satisfaction : Evalue >
```