# Continuite culturelle, IA communautaire encadree et mediation holographique : cadre scientifique pour un pilote local au Canada

**Safe AI Learning Station - Note de recherche pre-pilote - Version francaise 1.1 (brouillon revise)**

**Auteur :** Jean-Francois Brisson (Spark AI NLP / Fredericton Holograms, Fredericton, N.-B., Canada)
**Statut :** Protocole conceptuel et synthese pre-pilote. Aucun deploiement de terrain n'a eu lieu.
**Portee :** pilote d'accueil de 90 jours (Fredericton / Canada atlantique)
**Date :** decembre 2026

## 1. Objet et portee epistemique

Alors que l'IA generative transforme les milieux educatifs, culturels et civiques, les collectivites canadiennes - notamment au Canada atlantique, en milieu rural et dans les reseaux diriges par des personnes handicapees - font face a des ecarts d'accessibilite croissants et au risque de dilution des recits culturels locaux. Cette note decrit les fondements empiriques et l'architecture de securite du programme Safe AI Learning Station.

Les cadres canadiens de sante publique reconnaissent la continuite culturelle, la langue et le sentiment d'appartenance comme facteurs de protection de la sante mentale positive (Agence de la sante publique du Canada, 2024). La station associe une projection holographique accessible, une animation humaine et des garde-fous logiciels testes jusqu'ici sur des donnees synthetiques seulement. Elle exige un mediateur humain et n'est pas concue pour un usage sans surveillance.

La note distingue (a) les donnees publiees evaluees par les pairs, (b) les tests logiciels sur donnees synthetiques et (c) les cibles de terrain non encore executees.

## 2. Fondements scientifiques

### 2.1 Continuite culturelle et retablissement psychosocial
Une continuite culturelle percue plus elevee est associee a des schemas de soi plus coherents, a une meilleure estime de soi et a une detresse psychologique moindre (Zhang et Li, 2026). [A CONFIRMER : devis et population tels que decrits dans l'article.] Il s'agit d'associations et non d'effets causaux, issues d'une population et d'un contexte differents de ceux du pilote propose.

Les revues systematiques sur le patrimoine culturel comme ressource de sante suggerent que les pratiques patrimoniales et narratives participatives peuvent soutenir les dimensions CHIME : lien social, espoir, identite, sens et pouvoir d'agir (Lopez Mera et coll., 2026 ; Li et coll., 2025). L'effet protecteur depend de la securite et de l'inclusion du milieu social ; le cadre d'accueil humain reste determinant.

### 2.2 Mediation visuelle et holographie
Externaliser un recit sous forme visuelle ou spatialisee peut favoriser l'attention partagee et le dialogue intergenerationnel. Le benefice attendu provient de la co-creation participative, du consentement culturel explicite et d'un mediateur humain, non du dispositif optique seul. C'est une hypothese a tester lors du pilote, non un resultat etabli.

### 2.3 IA communautaire et complexite
Selon une lecture par les systemes complexes, l'IA favorise la cohesion lorsqu'elle soutient des boucles de retroaction transparentes. Il s'agit d'un cadre conceptuel, non d'un resultat empirique du programme.

## 3. Architecture et etat des preuves

| Composant | Role | Garde-fou | Etat actuel des preuves |
|---|---|---|---|
| Safe AI Learning Station | Unite holographique compacte et atelier avec guides fictifs co-concus | Animation humaine ; consentement explicite ; aucun avis clinique ; aucune usurpation de personnes reelles | Plan operationnel ; non deploye |
| spark-rag-guardrail | RAG ancre dans des sources patrimoniales locales (ChromaDB / Ollama) | Refus fail-closed sous un seuil de pertinence [A CONFIRMER : valeur du seuil et methode de reglage] | Tests d'integration CI sur jeux synthetiques ; aucune donnee de visiteurs |
| oes32-residual et membrane-shield | Detection deterministe d'anomalies residuelles ; machine d'etats a capacites (Ed25519) | Double validation des calibrations ; aucun droit d'envoi ou de depense autonome | Tests unitaires et de contrat en CI sur entrees synthetiques |
| HoloWorldBridge (HWB-Mesh) | Telepresence holographique proposee entre poles communautaires | Diffusion par etapes : un pole local et une revue independante avant tout jumelage | Prototype d'interface et cibles de conception ; aucun pole connecte |

Depots et versions des composants : [A CONFIRMER : liens, etiquettes de version ou empreintes de commit].

## 4. Protocole de pilote d'accueil de 90 jours

Un etablissement hote a Fredericton ou au Canada atlantique (musee, bibliotheque publique, centre communautaire ou ecole) fournit l'espace, le temps de facilitation et le contexte historique local. L'equipe de recherche fournit l'equipement, des modules d'accessibilite bilingues FR/EN, la formation, la maintenance et des rapports mensuels.

| Axe | Hypothese testable | Indicateurs (sans donnees cliniques sensibles) |
|---|---|---|
| 1. Accessibilite et inclusion | L'interface multimodale (sous-titres en direct, mode calme, langage clair bilingue) permet une participation active des personnes handicapees avec un soutien minimal du mediateur | Taux de completion, grille d'audit d'accessibilite, retours qualitatifs des visiteurs et du personnel |
| 2. Litteratie IA et confiance | L'affichage des sources et des limites de l'IA ameliore l'esprit critique face aux reponses generees | Court questionnaire avant/apres (verification des sources, limites de l'IA, limites de refus) |
| 3. Pertinence culturelle et appartenance | La co-creation de modules d'histoire locale renforce l'appartenance et les echanges intergenerationnels | Ateliers co-animes, frequence des interactions visiteurs-mediateurs, breve echelle d'appartenance (a finaliser avec l'hote) |
| 4. Fiabilite operationnelle | Les garde-fous limitent les affirmations non verifiees tout en maintenant une charge de travail raisonnable | Journaux de refus anonymises (taux examine chaque mois ; sans cible fixe), temps de maintenance hebdomadaire, bilan de conformite vie privee |

### 4.1 Limites du devis et parametres ouverts
- Le devis avant/apres n'a pas de groupe temoin ; les resultats seront descriptifs et ne permettront pas de conclure a un effet causal.
- Taille d'echantillon, plan d'analyse et criteres d'arret : a definir avec l'hote et un comite de revue independant avant le lancement.
- Ethique de la recherche : une evaluation par un comite d'ethique de la recherche (EPTC 2) et le respect des lois applicables sur la vie privee sont requis avant toute collecte aupres des visiteurs. [A CONFIRMER : comite et politique de l'hote]
- Gouvernance des contenus : les histoires et savoirs locaux et autochtones exigent le consentement des communautes concernees et une revue communautaire avant publication d'un module. Les donnees autochtones devraient suivre les principes PCAP(R) le cas echeant. La station n'usurpe l'identite d'aucune personne reelle.
- Vie privee : aucune donnee identifiable n'est conservee au-dela du protocole approuve ; les journaux de refus sont anonymises.

### 4.2 Invitation aux partenaires
Le protocole est concu pour etre auditable, modulaire et reproductible. Organismes culturels, municipalites, universites et ministeres peuvent accueillir une premiere phase de 90 jours, assortie d'un comite de revue independant, avant toute mise a l'echelle provinciale ou nationale.

## 5. References

Voir la liste complete dans [brief_EN.md](brief_EN.md#5-references) (references 1 a 4, identiques).

## Contact et licence
Contact : [A CONFIRMER : adresse de contact]. Licence : CC BY 4.0. L'auteur conserve le droit d'auteur ; attribution requise.
