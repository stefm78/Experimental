# Synthèse des configurations PowerVault ME5224

Usage interne Dell — données tarifaires confidentielles  
Date de synthèse : 1er décembre 2026  
Nomenclatures : exports du 30 novembre 2026

## 1. Synthèse décisionnelle

Les deux configurations utilisent la même architecture : une baie PowerVault ME5224 et quatre extensions ME524. Chaque châssis occupe 2U, soit 10U par configuration. La seconde configuration ajoute uniquement sept SSD de 3,2 To dans la dernière extension : elle apporte 22,4 To bruts supplémentaires, sans ajout de châssis ni de contrôleurs.

La consommation moyenne indicative est estimée à environ 1,58 kW pour la configuration « 300TB Data » et 1,65 kW pour la configuration « Index + 300TB Data ». Ces valeurs sont des hypothèses d’ingénierie, pas des mesures ni des résultats Dell Power Sizer.

Le principal point à valider reste la capacité utile : les intitulés des solutions ne garantissent pas 300 To disponibles après protection RAID, réserves et allocation des volumes.

Sources : pièces jointes [PowerVault+300TB+Data_1.xlsx](../PowerVault+300TB+Data_1.xlsx) et [PowerVault+Index+++300TB+Data_2.xlsx](../PowerVault+Index+++300TB+Data_2.xlsx), lignes 9 à 55 ; [fiche technique Dell PowerVault ME52xx](https://www.delltechnologies.com/asset/en-us/products/storage/technical-support/powervault-me52xx-spec-sheet.pdf).

## 2. Comparatif des nomenclatures

| Élément | Configuration 1 — 300TB Data | Configuration 2 — Index + 300TB Data |
|---|---|---|
| Référence solution | 7290105.1 | 7290029.2 |
| Baie principale | 1 × ME5224, 24 SSD | 1 × ME5224, 24 SSD |
| Extensions pleines | 3 × ME524, 24 SSD chacune | 3 × ME524, 24 SSD chacune |
| Dernière extension | 1 × ME524, 10 SSD | 1 × ME524, 17 SSD |
| Total de châssis | 5 | 5 |
| Total de SSD, calculé | 106 | 113 |
| Capacité unitaire | 3,2 To | 3,2 To |
| Capacité brute totale, calculée | 339,2 To | 361,6 To |
| Équivalent binaire, calculé | Environ 308,5 Tio | Environ 328,9 Tio |
| Emplacements occupés / disponibles | 106 / 120 | 113 / 120 |
| Emplacements libres | 14 | 7 |
| Occupation rack | 10U | 10U |

Quantités et capacités calculées à partir des nomenclatures : [configuration 1](../PowerVault+300TB+Data_1.xlsx), lignes 9, 15, 25, 30, 40 et 46 ; [configuration 2](../PowerVault+Index+++300TB+Data_2.xlsx), mêmes lignes. Format 2U confirmé par la [fiche technique Dell](https://www.delltechnologies.com/asset/en-us/products/storage/technical-support/powervault-me52xx-spec-sheet.pdf).

### Caractéristiques communes importantes

* Stockage entièrement SSD : disques 3,2 To SAS Mixed Use, SED FIPS-140, format 2,5 pouces, secteurs 512e, échangeables à chaud.
* Double contrôleur ; option de connectivité hôte SAS 12 Gbit/s indiquant huit ports. Les contrôleurs SAS sont ceux effectivement sélectionnés, et non les variantes FC ou iSCSI du catalogue.
* Les SSD portent un libellé « jusqu’à 24 Gbit/s », mais le backend ME52xx reste en SAS 12 Gbit/s : ne pas présenter ces configurations comme des baies 24 Gbit/s.
* Alimentations redondantes 580 W et deux cordons C13–C14 de 2 m par châssis, soit dix raccordements électriques par configuration.
* Rails de rack 2U et façades inclus dans les nomenclatures.
* Support configuré : ProSupport One Data Center avec intervention stratégique sous quatre heures, 60 mois ; Keep Your Hard Drive, 60 mois. Les libellés comportent des restrictions à confirmer commercialement.
* Aucun déploiement sur site inclus : installation par le client.

Sources : [configuration 1](../PowerVault+300TB+Data_1.xlsx) et [configuration 2](../PowerVault+Index+++300TB+Data_2.xlsx), lignes 11 à 23, 27 à 38 et 42 à 54 ; backend SAS 12 Gbit/s dans la [fiche technique Dell](https://www.delltechnologies.com/asset/en-us/products/storage/technical-support/powervault-me52xx-spec-sheet.pdf).

## 3. Estimation de consommation électrique

### Résultats indicatifs

Périmètre : baie principale et quatre extensions uniquement. Serveurs, réseau, onduleur et climatisation exclus.

| Indicateur estimatif | Configuration 1 | Configuration 2 |
|---|---:|---:|
| Puissance moyenne indicative | 1 580 W | 1 650 W |
| Fourchette indicative d’exploitation, arrondie | 1,3 à 2,0 kW | 1,4 à 2,1 kW |
| Énergie annuelle à la moyenne, 24 h/24 et 365 jours/an | 13,84 MWh/an | 14,45 MWh/an |

L’ajout de sept SSD représente environ 70 W supplémentaires dans ce modèle, soit environ 0,61 MWh/an en fonctionnement continu.

### Hypothèses et calculs

Les hypothèses suivantes ne sont pas des spécifications constructeur. Elles sont utilisées faute de mesure ou de simulation électrique propre aux deux configurations.

| Contribution | Hypothèse centrale | Plage de travail |
|---|---:|---:|
| ME5224 hors SSD, double contrôleur compris | 200 W | 180 à 250 W |
| Chaque ME524 hors SSD | 80 W | 70 à 110 W |
| Chaque SSD | 10 W | 8 à 12 W |

Ces contributions sont traitées comme des équivalents côté secteur ; les pertes d’alimentation sont incluses de manière approximative dans le modèle, sans rendement mesuré du système.

* Configuration 1 : 200 + (4 × 80) + (106 × 10) = 1 580 W.
* Configuration 2 : 200 + (4 × 80) + (113 × 10) = 1 650 W.
* Plage calculée configuration 1 : 1 308 à 1 962 W.
* Plage calculée configuration 2 : 1 364 à 2 046 W.
* Énergie annuelle : puissance moyenne en kW × 8 760 heures.

### Limites pour le dimensionnement électrique

La fiche Dell indique des alimentations de 580 W pour le ME5224 et le ME524. Ce chiffre ne constitue pas une mesure de consommation de la configuration. Il ne faut ni assimiler automatiquement chaque châssis à une charge permanente de 580 W, ni doubler la consommation parce que les alimentations sont redondantes.

Les fourchettes proposées ne sont pas des maxima garantis. La charge d’E/S, le modèle réel de SSD fourni, la température ambiante, la ventilation et le rendement des alimentations peuvent modifier la consommation.

Pour arrêter le dimensionnement des PDU, de l’onduleur et du refroidissement, produire une simulation [Dell Power Sizer](https://powersizer.dell.com), outil recommandé par la [fiche technique Dell](https://www.delltechnologies.com/asset/en-us/products/storage/technical-support/powervault-me52xx-spec-sheet.pdf), puis confirmer si possible par une mesure en exploitation.

## 4. Encombrement et implantation rack

Chaque configuration nécessite cinq emplacements de 2U, soit 10U au total. Les deux configurations installées ensemble occupent 20U, hors autres équipements. Le format 2U du ME5224 et du ME524 est documenté dans la [fiche technique Dell](https://www.delltechnologies.com/asset/en-us/products/storage/technical-support/powervault-me52xx-spec-sheet.pdf).

### Exemple d’implantation par configuration

| Position illustrative | Configuration 1 | Configuration 2 | Hauteur |
|---|---|---|---:|
| U9–U10 | ME524 — 10 SSD | ME524 — 17 SSD | 2U |
| U7–U8 | ME524 — 24 SSD | ME524 — 24 SSD | 2U |
| U5–U6 | ME524 — 24 SSD | ME524 — 24 SSD | 2U |
| U3–U4 | ME524 — 24 SSD | ME524 — 24 SSD | 2U |
| U1–U2 | ME5224 — 24 SSD | ME5224 — 24 SSD | 2U |
| Total | 5 châssis | 5 châssis | 10U |

Positions illustratives à adapter au rack réel. Ce tableau décrit le positionnement physique, pas le schéma de câblage SAS.

Recommandations d’installation :

* Prévoir deux voies électriques indépendantes A/B.
* Répartir les deux alimentations de chaque châssis entre A et B : cinq prises par voie et par configuration.
* Dimensionner chaque voie pour reprendre la charge complète en cas de perte de l’autre, après validation électrique.
* Vérifier profondeur utile du rack, compatibilité des rails, dégagement arrière, cheminement des câbles et charge admissible.
* Les 10U correspondent à l’encombrement des châssis seuls ; les autres équipements et contraintes de site sont à intégrer séparément.

## 5. Tarification des exports — confidentiel Dell

| Élément | Configuration 1 | Configuration 2 |
|---|---:|---:|
| Prix catalogue affiché | 2 823 826,61 € | 3 006 291,10 € |
| Prix estimé affiché | 2 823 826,61 € | 3 006 291,10 € |

Écart calculé : 182 464,49 €, soit +6,46 % par rapport à la configuration 1, pour sept SSD et 22,4 To bruts supplémentaires.

Ces montants sont repris tels quels dans les cellules des exports et doivent être revalidés commercialement. Les fichiers précisent que ces estimations ne sont pas des propositions commerciales Dell officielles, n’incluent pas les taxes, l’expédition et autres frais, sont susceptibles de modification et sont classées confidentiel Dell.

Sources : [configuration 1](../PowerVault+300TB+Data_1.xlsx) et [configuration 2](../PowerVault+Index+++300TB+Data_2.xlsx), lignes 5, 6 et 58. Retirer cette section de toute version client sans validation préalable.

## 6. Points à valider avant engagement

1. Capacité utile réellement disponible après RAID ou ADAPT, réserve de reconstruction, métadonnées et marge d’exploitation. Les fichiers ne détaillent pas ces paramètres.
2. Unité de l’objectif « 300TB » : To décimaux ou Tio binaires, et capacité brute ou utile.
3. Répartition Index/Data : la configuration 2 ne contient pas de baie d’index indépendante ; seule la dernière extension reçoit sept SSD de plus. Les volumes, pools et éventuelles exigences d’isolation ne sont pas définis dans les nomenclatures.
4. Performances : aucun gain d’IOPS, de débit ou de latence ne peut être garanti à partir du seul ajout de SSD. Valider profil d’E/S, protection, disposition des pools et accès hôtes.
5. Compatibilité et disponibilité des HBA SAS côté serveurs ; les serveurs et leurs HBA ne sont pas détaillés dans ces nomenclatures.
6. Consommation, raccordements et reprise de charge A/B : simulation Power Sizer et validation du site requises avant dimensionnement définitif.
7. Éligibilité du support, restrictions des références de service et validation des prix par un devis officiel.

## 7. Méthode et limites

* Analyse des deux pièces jointes et vérification des quantités et prix dans les cellules Excel, en tenant compte du multiplicateur de trois extensions pleines.
* Caractéristiques physiques et électriques recoupées avec les documents techniques Dell ME52xx ; la fiche technique interne consultée était indiquée mise à jour le 15 septembre 2026.
* Confiance élevée sur les quantités, les capacités brutes et les 10U ; confiance limitée sur les estimations de consommation faute de mesure et de simulation propre à ces configurations.
* Aucune consommation constructeur traçable du SSD exact 345-BHRC n’a été trouvée dans la recherche effectuée. Les résultats tiers non suffisamment probants n’ont pas été retenus pour justifier les watts.
* Aucun engagement sur la capacité utile ou les performances n’est déduit des seuls intitulés commerciaux.
* Relecture : distinction capacité brute/utile, puissance d’alimentation/consommation et différence matérielle réelle ; tarifs conservés uniquement pour un usage interne.

## Sources de référence

* Pièce jointe : [PowerVault+300TB+Data_1.xlsx](../PowerVault+300TB+Data_1.xlsx), solution 7290105.1.
* Pièce jointe : [PowerVault+Index+++300TB+Data_2.xlsx](../PowerVault+Index+++300TB+Data_2.xlsx), solution 7290029.2.
* [Dell PowerVault ME52xx — fiche technique publique](https://www.delltechnologies.com/asset/en-us/products/storage/technical-support/powervault-me52xx-spec-sheet.pdf).
* [Dell PowerVault ME5200 Series Specification Sheet — portail Dell](https://theocp.dell.com/asset-management/2VLQZBLJV7DH?WS=Teamspace_00r631_KTCDIXV1F4_10).
* [Dell PowerVault ME5224 — caractéristiques produit](https://www.dell.com/en-us/shop/ipovw/powervault-me5224).
* [Dell PowerVault ME524 — caractéristiques produit](https://www.dell.com/en-us/shop/ipovw/powervault-me524-expansion-enclosure).
* [Dell Power Sizer — validation à effectuer](https://powersizer.dell.com).

Les liens relatifs vers les pièces jointes nécessitent de conserver les fichiers Excel dans le dossier parent du document Markdown ; à défaut, se référer aux pièces jointes d’origine.
