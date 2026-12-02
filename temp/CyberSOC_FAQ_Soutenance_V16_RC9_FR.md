# CyberSOC — Préparation des questions / réponses

**DELL TECHNOLOGIES — Usage interne | Référence : soutenance V16 RC9 | 1er décembre 2026**

Objectif : répondre naturellement en français aux questions de BNP Paribas, donner envie d'avancer avec Dell et préserver la précision technique. Les questions sont anticipées, non recueillies auprès du client. Les réponses sont formulées pour être prononcées ; les repères entre crochets sont destinés uniquement à la préparation de l'orateur. P0 = question pouvant peser sur la sélection ; P1 = question d'approfondissement. Ce classement est une appréciation de préparation, pas un classement exprimé par BNP.

## A. Stratégie, choix de solution et préférence Dell

### Q01 — P0 — Pourquoi changer de solution si MinIO fonctionne déjà ?
Nous ne remettons pas en cause le fonctionnement de votre existant. Votre besoin passe de 20 à 70 Po sur cinq ans, soit 3,5 fois plus de capacité. Dans notre scénario à densité constante, le parc de référence évoluerait de 57 à 200 serveurs par site Marne, soit 114 à 400 serveurs au total (scénario à densité constante, non inventaire). Dell propose deux façons différentes d'accompagner cette croissance : densifier le stockage objet avec ObjectScale ou augmenter principalement les médias d'archive avec Hybrid. Nous comparons les investissements futurs et le service rendu, pas seulement le nombre de machines.

*Repères : V16 slides 2, 17, 18, 19 ; KB §02, §06 ; projection, pas inventaire ni limite de MinIO.*

### Q02 — P0 — Pourquoi deux offres et laquelle conseillez-vous ?
Si vous voulez garder les objets en ligne, ObjectScale est la proposition naturelle : un S3 natif Dell, sans rappel bande. Si l'essentiel de la croissance correspond à une rétention longue et que les restaurations historiques peuvent intégrer un délai de rappel, Hybrid permet de découpler davantage la croissance des médias de celle des ressources actives. Nous avons construit les deux offres autour de vos fenêtres de sauvegarde et de restauration ; le choix final se fait sur le profil d'accès, la reprise et le coût complet.

*Repères : V16 slides 2, 3, 4, 5, 7, 8, 10, 11, 12, 13, 19 ; KB §03–06.*

### Q03 — P0 — Pourquoi Dell plutôt qu'un assemblage de fournisseurs spécialisés ?
Avec ObjectScale, nous maîtrisons directement la technologie objet. Avec Hybrid, nous associons nos équipements Dell à l'intelligence d'archivage Versity et aux bibliothèques Spectra Logic. Nous proposons de porter la conception, la transition et l'évolution de la solution. Le dispositif Dell Collaborative Assistance offre aussi un point de contact jusqu'à l'isolation du problème pour les produits et contrats éligibles. L'intérêt est de traiter votre besoin comme un projet d'ensemble, et pas comme une somme de composants.

*Repères : V16 slides 6, 20, 31 ; KB §05 ; Dell Collaborative Assistance, octobre 2026.*

### Q04 — P1 — Ces solutions existent-elles réellement à cette échelle ?
Nous disposons de références industrielles complémentaires : TACC RANCH, archive scientifique du Texas Advanced Computing Center (University of Texas at Austin), conçue pour 1 Eo ; NCSA Granite, archive de recherche de l'University of Illinois, plus de 300 Po de capacité répliquée annoncée ; Crédit Agricole CIB, déploiement bancaire de deux TFinity rapporté par Spectra. TACC ne réplique pas les données utilisateurs ; les deux copies NCSA sont dans une même bibliothèque. En préparation interne, Commerzbank illustre l’expérience Versity avec Veritas NetBackup, bande et stockage S3 ; le support fourni ne permet pas de l’attribuer à ObjectScale ni à Elasticsearch. Ces références ne constituent pas une recette CyberSOC.

*Repères : V16 S6 ; support constructeur BNP Paribas Dell Slides.pptx, slides 13–16 pour Commerzbank (interne) ; attribution et droits à confirmer.*

### Q05 — P0 — Quel engagement attendez-vous de BNP à l'issue de la soutenance ?
Nous proposons un prochain échange pour préciser vos priorités et avancer vers une proposition finale Dell, sur l'une ou les deux architectures. Nous mobiliserons les experts pertinents selon les sujets ; un atelier applicatif est une possibilité, non un passage obligé. Nous ne demandons pas de choix immédiat ni d'engagement de résultat de BNP.

*Repères : V16 S20–22 ; atelier facultatif.*

## B. Elasticsearch, S3 et expérience de restauration

### Q06 — P0 — Est-ce que l'on change notre architecture Elasticsearch ?
Nous intervenons sur le stockage des snapshots, pas sur le stockage primaire des index Elasticsearch. L'interface de repository reste S3. Il faudra enregistrer et configurer le repository cible, notamment l'endpoint, les identifiants, les paramètres réseau et de débit, puis confirmer le comportement avec votre version. Le principe est de conserver vos usages de sauvegarde et de restauration, sans présenter la migration comme un simple changement transparent d'adresse.

*Repères : V16 slides 3, 4, 5, 28, 30 ; KB §01 ; E1, E2.*

### Q07 — P0 — Elasticsearch peut-il restaurer un snapshot dont les données sont sur bande ?
C'est précisément l'intérêt du mode Standard de Versity. Même si un objet n'est plus présent sur disque, il reste présenté en classe S3 STANDARD. Elasticsearch émet son GET habituel ; ScoutAM déclenche le rappel vers le cache. L'application n'a pas à lancer une demande Glacier RestoreObject dans ce mode. Versity nous confirme ce fonctionnement et la possibilité d'adapter les timeouts. La confirmation applicative porte sur la restauration d'un index utilisable dans vos conditions, pas seulement sur la lecture d'un objet.

*Repères : V16 slides 4, 5, 8, 28 ; retour Versity, N1 ; V1, V2, E1.*

### Q08 — P0 — Pourquoi garder les métadonnées Elasticsearch en ligne ?
Les métadonnées du repository servent notamment à identifier les snapshots et les objets nécessaires à une restauration. Versity confirme qu'il peut configurer ScoutAM pour conserver ces métadonnées sur disque, tout en les archivant également sur bande avec les données. Cela permet de dissocier les opérations sur les métadonnées du rappel des données volumineuses. La politique de placement doit être adaptée au repository et à votre version ; ce n'est pas une garantie que toute opération Elasticsearch s'exécutera sans aucun rappel.

*Repères : V16 slides 5, 8 ; N1 ; E1, E2.*

### Q09 — P0 — S3 compatible signifie-t-il certifié ou déjà validé pour Elasticsearch ?
La compatibilité S3 est une base nécessaire, mais Elasticsearch sollicite aussi la cohérence du repository, les écritures concurrentes, les lectures partielles et le traitement des erreurs. Versity a déjà travaillé sur des corrections génériques du Gateway à partir de cas Elasticsearch. Dans le retour reçu, Versity ne connaît pas de client utilisant spécifiquement Elasticsearch et ScoutAM ensemble. Nous disposons donc d'arguments d'ingénierie solides ; nous ne présentons pas ce couple comme déjà qualifié sur bande pour CyberSOC. Elastic met à disposition des APIs de vérification et d'analyse du repository ; elles permettent d'évaluer des comportements S3, sans remplacer la validation d'une restauration à froid. Il reste à confirmer que la version commerciale proposée intègre les correctifs pertinents.

*Repères : V16 slides 5, 28 ; N1 ; KB §08 ; E3, E4 ; G1. Version exacte et correctifs de la cible à confirmer.*

### Q10 — P0 — Combien de temps faut-il pour retrouver un événement ancien ?
ObjectScale conserve les objets en ligne. Hybrid utilise le pool flash unique si les données y sont présentes ; sinon ScoutAM déclenche le rappel via les Tape Movers depuis les copies disponibles, éventuellement en parallèle. Le stockage PowerVault est géré par les serveurs Versity, sans accès direct des movers aux baies. Le délai jusqu'à l'index utilisable comprend le chargement, le positionnement, le transfert et la reconstruction Elasticsearch. Aucun délai unique ni taux de hit mesuré n'est revendiqué.

*Repères : V16 S5, S8, S23, S28 ; O04.*

### Q11 — P0 — Que se passe-t-il si un GET expire pendant le rappel ?
En mode Standard, la lecture reste une opération S3 ordinaire, mais un rappel peut durer plus longtemps qu'une lecture disque. Versity indique que l'on peut devoir ajuster les timeouts. Il faut prendre en compte aussi les délais des proxies et équipements réseau, les retries, les lectures par plages et les requêtes simultanées. Nous proposons de confirmer ces paramètres avec vos équipes ; augmenter un timeout ne suffit pas à démontrer la restauration de bout en bout.

*Repères : N1 ; V16 slides 5, 8, 28 ; E2 ; G1.*

### Q12 — P1 — Faut-il utiliser Glacier ou Deepfreeze ?
Non pour le repository actif de référence. Le mode Standard permet le rappel via GET ; en mode Glacier, un objet uniquement sur bande est présenté en GLACIER et une lecture directe renvoie une erreur 403, avant un workflow RestoreObject puis GET. Elastic déconseille les transitions vers des classes non prises en charge pour un repository actif. Deepfreeze est une piste distincte : il organise notamment la rotation et la réactivation de repositories archivés. Versity voit un potentiel d'optimisation, mais n'a pas encore engagé de travail avec Elastic sur cette intégration. Notre proposition actuelle ne dépend pas de Deepfreeze.

*Repères : N1 ; V16 slides 5, 28 ; E1, E5.*

### Q13 — P1 — Est-ce la même chose que Frozen Tier ou searchable snapshots ?
Non. Le besoin présenté porte sur un repository de snapshots et leur restauration. Les searchable snapshots permettent à Elasticsearch de consulter des données montées depuis un repository, avec des contraintes d'accès différentes. Nous ne transposons pas à ce cas d'usage la compatibilité ou les performances attendues du restore classique ; il faudrait une qualification spécifique.

*Repères : V16 slides 28 ; E5 ; KB §01, §08.*

### Q14 — P1 — Comment sait-on qu'une restauration a réellement réussi ?
Le résultat attendu n'est pas un GET réussi mais un index exploitable, sur un cluster Elasticsearch cible disposant des versions compatibles, de la capacité disque et des ressources de reconstruction nécessaires. Nous partons d'un snapshot terminé, restaurons les index nécessaires, contrôlons leur état et leur complétude, puis validons une requête d'investigation définie avec vos Application Owners. Les outils de vérification du repository sont complémentaires ; ils ne remplacent pas cette validation métier.

*Repères : V16 slides 4, 28 ; E3/E4 ; KB §05.*

### Q15 — P0 — Si notre version Elasticsearch évolue, les snapshots anciens resteront-ils restaurables ?
Le stockage S3 protège les objets, mais la compatibilité de restauration relève aussi d'Elasticsearch. La version du cluster qui restaure, la version du snapshot et celle des index doivent être compatibles. Pour une rétention longue, il faut prévoir une stratégie de versions, éventuellement un environnement de restauration compatible ou un processus de réindexation approuvé. Ce n'est pas un problème propre à la bande et aucune des deux offres ne supprime cette exigence.

*Repères : E6/E7 ; V16 slides 4, 28, 30. Confirmation avec les Application Owners.*

### Q16 — P0 — Les 20 à 70 Po correspondent-ils au volume de logs ou au volume réel des snapshots ?
Le dimensionnement part de 20 à 70 Po utiles logiques du repository S3 protégé, et non du volume brut des événements ingérés. Elasticsearch réutilise les segments inchangés entre snapshots d'un même repository. Le volume à conserver dépend donc du profil d'évolution des index et de la durée de rétention. Nous ne créditons pas une compression ou une déduplication supplémentaire pour réduire la capacité proposée ; nous devons confirmer la définition du volume de référence avec vous.

*Repères : V16 slides 3 ; KB §01/06 ; E7. Durée de rétention non fixée dans les sources actives.*

## C. Hybrid Archive — pool flash, bandes et croissance

### Q17 — P0 — Pourquoi deux PowerVault dans un pool unique ?
Les deux ME5224 et leurs extensions constituent un pool logique all-flash unique géré par ScoutAM/ScoutFS. La première baie porte les données, la seconde des données et des métadonnées. Elles ne sont ni deux copies intégrales du cache ni un RAID physique commun. Les serveurs Versity pilotent les écritures, le staging et le rappel ; les Tape Movers ne transfèrent pas directement vers PowerVault.

*Repères : V16 S7–8, S24 ; confirmation humaine R2.*

### Q18 — P1 — Quelle capacité de cache est prévue et combien de jours de données reste-t-il en ligne ?
Les deux baies offrent 614,4 To de données et 9,6 To de métadonnées calculés après protection, avant overhead et réserves du système de fichiers. On présente environ 600 To de données. Le rapport 614,4/85 vaut environ 7,23 volumes de 85 To, et non une durée ni un taux de hit garanti. La capacité allouable et la politique d'éviction restent à qualifier.

*Repères : V16 S24 ; O03.*

### Q19 — P0 — Quand les données quittent-elles le disque ? Peut-on perdre une copie ?
Versity nous confirme que le cache reste conservé jusqu'à l'achèvement des deux copies bande. Les deux écritures sont lancées en parallèle ; une copie ONGOING ne compte pas comme COMPLETE. Pour les données complètes, on passe de 1 à 2 puis 3 copies sur trois sites, et à 2 après éviction. L'ordre d'achèvement est interchangeable. La cohérence du snapshot entier et le jalon d'accusé de réception restent à confirmer.

*Repères : V16 S7–9, S14 ; O04/O05.*

### Q20 — P0 — 700 cartouches suffisent-elles réellement pour 20 Po ?
Chaque cartouche LTO-10 est donnée pour 30 To natifs, sans compter de compression. 700 cartouches représentent donc 21 Po natifs par bibliothèque. Pour atteindre 20 Po utiles, il faut un remplissage effectif d'au moins 95,24 %. C'est une marge à confirmer avec les réserves et les politiques de média. L'avantage est que les bibliothèques disposent déjà d'emplacements physiques pour augmenter le nombre de cartouches si le dimensionnement final le demande.

*Repères : V16 slides 10, 25 ; Spectra v4-3 pp.1–4 ; KB §03/13.*

### Q21 — P0 — Comment passe-t-on de 20 à 70 Po ?
Chaque T950 est proposé avec trois frames et 3 200 emplacements physiques, soit 96 Po natifs potentiels par bibliothèque. À remplissage idéal, 70 Po demanderaient 2 334 cartouches par copie, et 2 340 activations de slots par lots de dix. Le nombre réel de médias sera déterminé par le remplissage et les réserves, y compris les emplacements et médias nécessaires à l'exploitation. On peut donc faire croître la capacité média dans les frames prévues ; les lecteurs, le cache et les autres ressources actives évoluent selon les besoins de service.

*Repères : V16 slides 10, 17, 25 ; Spectra v4-3 ; KB §03. Ne pas annoncer 96 Po utiles ou absence de downtime.*

### Q22 — P1 — Pourquoi 18 lecteurs par bibliothèque et pourquoi du SAS ?
Chaque bibliothèque est prévue avec 18 lecteurs LTO-10 SAS 12 Gb/s, pour un débit natif nominal de 400 Mo/s par lecteur, soit 7,2 Go/s théoriques. Six baies restent libres ; à 24 lecteurs, le plafond natif théorique serait 9,6 Go/s. Les Tape Movers PowerEdge assurent le transport vers les bibliothèques via SAS direct. Le câblage, les chemins redondants et le BOM SAS définitif doivent être confirmés. Le débit réel dépend de l'ordonnancement, des médias, du cache et de la charge.

*Repères : V16 slides 7, 10, 23, 24, 25 ; Spectra v4-3 pp.3–5 ; KB §03/13.*

## D. ObjectScale — architecture, performances et évolutivité

### Q23 — P0 — Quel dimensionnement ObjectScale est retenu ?
Une seule configuration : 8 nœuds de 102 HDD de 32 To par site au départ, 29 à terme. Cela correspond à 26,112 puis 94,656 Po bruts par site, et 20,128 puis 71,560 Po utiles annoncés, réserves incluses. Deux sites ne doublent pas la capacité logique.

*Repères : V16 S12, S26 ; BOM exact et capacités annoncées.*

### Q24 — P0 — Quels débits ObjectScale pouvons-nous défendre ?
Les estimations de design pour des objets de 100 Mo donnent 7,3 Go/s en création et 32,6 Go/s en lecture à A0 ; 23,4 et 109,5 à A5. A5 est par site, réplication incluse. Le périmètre A0, y compris la réplication, reste à préciser. Aucun benchmark Elasticsearch n'est revendiqué.

*Repères : V16 S13, S23 ; O02.*

### Q25 — P1 — Pourquoi retenir une trajectoire à densité constante ?
Le profil de 102 HDD par nœud reste constant. La croissance de 8 à 29 nœuds par site apporte des ressources distribuées et du stockage supplémentaire. Les estimations de design illustrent le potentiel, pas une loi de performance linéaire ni un débit applicatif garanti. Les anciens sizings exploratoires sont conservés dans l'historique interne uniquement.

*Repères : V16 S12–13, S17, S26 ; estimations.*

### Q26 — P0 — Quelle marge de capacité avez-vous intégrée ?
Les capacités utiles annoncées sont 20,128 Po au départ et 71,560 Po à terme par site, soit 0,64 % et 2,23 % au-dessus des cibles de 20 et 70 Po. Les réserves opérationnelles sont annoncées comme déjà incluses dans ces capacités. Nous ne rajoutons pas arbitrairement un deuxième forfait de réserve. Le dimensionnement final doit confirmer la politique d'erasure coding, l'espace de fonctionnement et la capacité utile réellement exploitable.

*Repères : V16 slides 12, 26 ; KB §04 ; Comparatif V16 Capacity.*

### Q27 — P1 — Que se passe-t-il en cas de panne de disque ou de nœud ?
ObjectScale distribue et protège les données localement par erasure coding : les fragments redondants permettent de reconstruire les données dans les limites du schéma de protection. La réplication géographique apporte une autre protection, contre un incident de site. Le nombre exact de pannes simultanées tolérées, les conditions de reconstruction et l'impact sur les performances dépendent de la configuration retenue. Il ne faut pas confondre protection locale et copie distante.

*Repères : V16 slides 11 ; KB §04 ; D1/D2.*

### Q28 — P1 — Pour atteindre 70 Po, faudra-t-il remplacer les nœuds initiaux ?
Le profil cible est 29 nœuds de 102 HDD de 32 To par site, 94,656 Po bruts et 71,560 Po utiles annoncés. Nous prévoyons une extension par ajout de nœuds à densité constante ; le calendrier, les versions compatibles et les éventuels renouvellements restent à définir.

*Repères : V16 S12, S17, S26.*

## E. Performances, fenêtres de service et réseau

### Q29 — P0 — Garantissez-vous la sauvegarde de 85 To en six heures ?
85 To en six heures correspondent à 3,935 Go/s de payload moyen. L'ancien design Hybrid visait 3,94 Go/s arrondis ; ce n'est pas une mesure du nouveau BOM. ObjectScale affiche 7,3 Go/s estimés à A0 pour des objets de 100 Mo, périmètre réplication à préciser. La fenêtre applicative dépend aussi du réseau, des paramètres Elasticsearch, des files d'attente et du jalon de fin de snapshot ou de protection complète.

*Repères : V16 S3, S23 ; O02/O04.*

### Q30 — P0 — Garantissez-vous la restauration de 5 Po en quatorze jours ?
5 Po en quatorze jours correspondent à 4,134 Go/s de payload moyen. L'ancien objectif Hybrid de 4,13 Go/s est arrondi et légèrement inférieur au besoin exact ; 18 lecteurs représentent 7,2 Go/s natifs théoriques par bibliothèque. ObjectScale vise 32,6 Go/s estimés en lecture A0, sur objets de 100 Mo. Nous distinguons le délai jusqu'au premier index utilisable et la restauration intégrale ; pas de garantie E2E sans qualification.

*Repères : V16 S3, S23 ; O04.*

### Q31 — P0 — Peut-on sauvegarder et restaurer en même temps ?
C'est un point important. Les deux fenêtres correspondent à environ 8,07 Go/s de payload cumulé si elles se superposent intégralement. Cela ne signifie pas que chaque octet passera par la bande, mais si une bibliothèque devait lire et écrire les deux flux intégralement et simultanément, ce serait au-dessus de son plafond natif de 7,2 Go/s à 18 lecteurs. Le cache, l'ordonnancement, la priorité de restauration et les six baies supplémentaires sont les leviers à étudier. Le service mixte doit être confirmé, sans additionner les deux bibliothèques pour une copie unique.

*Repères : KB §03/07 ; V16 slides 10, 23 ; calcul 3,935185 + 4,133598 = 8,068783. Cas de stress, pas débit nominal permanent.*

### Q32 — P1 — Pourquoi ne pas comparer 109,5 Go/s ObjectScale à 7,2 Go/s bande ?
Les deux chiffres ne décrivent pas la même chose. 109,5 Go/s est une estimation de lecture ObjectScale A5 à 70 Po, sur objets de 100 Mo, par site. 7,2 Go/s est le plafond natif théorique de 18 lecteurs dans une bibliothèque ; Hybrid peut également lire depuis le cache. La comparaison pertinente est le temps de restauration applicative sur un profil et un périmètre de service identiques. ObjectScale évite le délai mécanique de rappel, ce qui constitue un avantage clair pour des accès imprévisibles.

*Repères : V16 slides 8, 10, 11, 12, 13, 23 ; KB §03/04.*

### Q33 — P1 — Combien de ports et quelle bande passante réseau prévoir ?
Les deux débits cibles correspondent à environ 31,5 et 33,1 Gbit/s de payload. ObjectScale présente 32/16 interfaces données/management à A0 et 116/58 à A5 sur les deux sites. MinIO : 228/57 puis 800/200 par site, soit 456/114 puis 1 600/400 sur les deux sites dans le modèle. Ce ne sont pas des uplinks. Les interfaces Hybrid, les surcharges, la simultanéité, la réplication et les chemins redondants doivent être dimensionnés avec le réseau final.

*Repères : V16 S18, S27 ; O07.*

### Q34 — P1 — Un objet de 100 Mo représente-t-il vraiment nos snapshots ?
100 Mo est l'hypothèse des estimations ObjectScale, non une observation de votre repository. La distribution des tailles, les opérations sur métadonnées, les lectures par plages et la concurrence restent à caractériser.

*Repères : V16 S13, S23 ; O02/O04.*

## F. Résilience, sécurité et conformité

### Q35 — P0 — Que se passe-t-il si Marne Nord ou Marne Est est indisponible ?
En cas d'indisponibilité d'un site Marne, Hybrid conserve le même endpoint S3 et ScoutAM peut rappeler depuis le cache ou la copie disponible. ObjectScale peut donner accès aux données répliquées sur le site survivant via ADO activé et routage adapté. TSO détecte par défaut après 15 minutes, configurable jusqu'à 5 minutes selon confirmation projet. Ce délai n'est pas le RTO applicatif ; priorité au snapshot cohérent.

*Repères : V16 S14, S29 ; O05.*

### Q36 — P0 — Le RPO est-il vraiment proche de zéro ?
Le RPO proche de zéro est un objectif. Hybrid protège progressivement chaque donnée complète : cache conservé jusqu'aux deux copies bande, jusqu'à trois copies temporaires. ObjectScale réplique de façon asynchrone. Le RPO métier dépend du dernier snapshot complet et cohérent récupérable et de sa fréquence, pas uniquement du retard de réplication ou du nombre de copies.

*Repères : V16 S9, S14, S29 ; O05.*

### Q37 — P0 — Que signifie la reprise en quatre heures ?
L'objectif d'étude est de rétablir l'accès au repository depuis le site survivant en quatre heures au plus. Cela ne signifie pas restaurer 5 Po en quatre heures. La fenêtre de restauration de masse reste de quatorze jours. Le scénario de reprise doit confirmer le point de récupération, le mode d'accès, les clés, la cohérence et le retour à deux copies. Les engagements contractuels seront définis sur cette base.

*Repères : V16 slides 3, 14, 29 ; KB §01/07.*

### Q38 — P0 — Peut-on continuer à écrire pendant la perte d'un site ?
En mode dégradé, la priorité est la restauration d'un repository cohérent. Hybrid conserve les données en attente de seconde copie ; le comportement d'acceptation et la capacité disponible restent à qualifier. Pour ObjectScale, ADO peut être configuré selon les modes disponibles ; la lecture seule est à étudier si la priorité est la reprise. La documentation Dell 4.0 signale un risque sur certaines versions verrouillées en TSO avec ADO et Object Lock. Un seul cluster doit écrire dans le repository ; le mode exact et la version restent ouverts.

*Repères : V16 S14–15, S29 ; O05/O08 ; Dell HA et 4.0 (rapport P4).*

### Q39 — P0 — Sommes-nous protégés contre une suppression malveillante ou un ransomware ?
La protection géographique n'est pas à elle seule une protection contre la suppression. ObjectScale propose Versioning et Object Lock, sous réserve d'une politique compatible avec le cycle de vie des snapshots. Hybrid dispose de politiques de rétention et de copies sur bande ; les médias WORM ne sont pas inclus explicitement dans l'offre. Nous devons définir la rétention, les rôles administratifs et le point de récupération protégé. Une copie répliquée ou archivée ne doit pas être présentée comme systématiquement immuable.

*Repères : V16 slides 15, 29 ; KB §03/04/07 ; D3, E1.*

### Q40 — P1 — La bande constitue-t-elle un air gap ?
Une cartouche non montée n'est pas électriquement connectée à un lecteur, ce qui offre une séparation physique intéressante. Mais dans une bibliothèque robotisée, le système d'archivage peut encore demander son montage. Il ne s'agit donc pas d'un air gap garanti contre toutes les actions administratives ou logicielles. Si BNP souhaite une isolation renforcée, il faut définir les politiques, les droits et le processus de restauration correspondant.

*Repères : V16 slides 15 ; Spectra v4-3 ; KB §03/07.*

### Q41 — P0 — Pouvons-nous utiliser notre KMS externe et conserver la maîtrise des clés ?
ObjectScale dispose du chiffrement objet au repos D@RE et d'une gestion externe KMIP. Hybrid s'appuie sur les SED PowerVault et le chiffrement matériel AES-256 LTO avec gestion de clés externe. Le KMS BNP, ses versions, certificats, rotation, activation et récupération de clés doivent être confirmés ; KMIP documenté ne signifie pas intégration opérationnelle.

*Repères : V16 S15, S29 ; O08.*

### Q42 — P1 — Comment contrôlez-vous l'intégrité des bandes si vous chiffrez avec KMIP ?
Les bibliothèques Spectra disposent d'outils de suivi des médias, des lecteurs et de l'environnement, notamment Media Lifecycle Management. Le point à connaître est que PostScan et KMIP ne sont pas cumulables sur la même partition dans la proposition actuelle. Nous privilégions l'exigence KMIP et définissons les autres mécanismes de contrôle adaptés, ainsi que la vérification des données restaurées. On ne promet pas simultanément deux fonctions incompatibles.

*Repères : Spectra v4-3 p.14 ; KB §07/13 ; V16 slides 15, 16, 29.*

### Q43 — P1 — Le chiffrement couvre-t-il également les flux réseau et les données temporaires ?
Le chiffrement au repos et le chiffrement des flux répondent à deux besoins distincts. Nous prévoyons de confirmer TLS sur les interfaces concernées, les échanges intersites, la protection des accès NFS et le stockage local des serveurs, notamment les données temporaires. La matrice finale doit permettre de vérifier chaque chemin, chaque support et la disponibilité des clés. Nous ne déduisons pas une couverture complète de la seule présence de disques SED.

*Repères : V16 slides 15, 29 ; KB §07/08.*

## G. Exploitation, support et migration

### Q44 — P0 — Elastic nous supportera-t-il si le repository est sur un stockage S3 tiers ?
Le fait que les deux offres présentent une interface S3 ne suffit pas à établir les conditions de support Elastic. Elastic documente les exigences de compatibilité des repositories S3 tiers ; nous devons confirmer votre mode de déploiement, la version, le contrat Elastic et le périmètre de prise en charge. Dell propose de coordonner les échanges avec Elastic et les partenaires dans le cadre éligible. Nous ne promettons pas une certification Elastic ni un engagement d'Elastic non confirmé.

*Repères : E1/E6 ; Dell Collaborative Assistance ; V16 slides 20, 28, 31.*

### Q45 — P0 — Qui appeler en cas d'incident impliquant Elasticsearch, Versity et Spectra ?
Dell propose de coordonner l'incident. Dans le cadre éligible de Collaborative Assistance, Dell s'efforce de rester le point de contact jusqu'à l'isolation du problème, contacte le partenaire concerné et suit l'avancement dans la mesure du raisonnable. Elasticsearch, Versity et Spectra Logic figurent dans la liste d'octobre 2026. Le périmètre exact dépend des contrats, des versions et de l'éligibilité des produits. Il ne s'agit pas d'un SLA unique de résolution de bout en bout.

*Repères : V16 slides 20, 31 ; document Dell Collaborative Assistance, octobre 2026, pp.1–2 ; KB §05.*

### Q46 — P1 — Comment savoir où se trouve un problème pendant une restauration ?
ScoutAM permet de suivre le cache, les copies et les files de staging. LumOS permet de suivre la santé des médias, des lecteurs et de la robotique. ObjectScale expose des informations sur le cluster, la réplication et les opérations S3. Le principe est de corréler ces éléments aux erreurs et à la progression Elasticsearch afin d'identifier le bon domaine de diagnostic. Les interfaces montrées dans le deck sont des exemples constructeur, pas des mesures BNP.

*Repères : V16 slides 16, 20 ; KB §05/08/13 ; D2.*

### Q47 — P0 — Les SLA des composants couvrent-ils notre RTO de quatre heures ?
Non, ce sont deux engagements de nature différente. L'offre Spectra prévoit actuellement cinq ans de support 5×9 NBD et une maintenance préventive annuelle ; PowerVault est proposé avec ProSupport One Data Center Strategic 4 h pendant 60 mois et KYHD, selon la synthèse de configuration et sous réserve du contrat. Un délai d'intervention matériel n'est pas un délai de rétablissement du service. Le RTO s'appuie notamment sur le site survivant, les procédures de reprise et les dépendances applicatives ; les niveaux de support et les engagements opérationnels doivent être alignés dans la proposition ferme.

*Repères : V16 slides 14, 31 ; Spectra v4-3 ; KB §03/05/13. Pas de 24×7/4 h Spectra inclus par défaut.*

### Q48 — P0 — Comment migrer les snapshots historiques sans interrompre CyberSOC ?
Dell peut accompagner une transition progressive : repository cible distinct, vérification des restaurations, coexistence puis transfert cohérent des historiques si nécessaire. Plusieurs snapshots partagent des segments ; une copie sélective d'objets ne garantit pas la cohérence. Préserver une image complète et cohérente du repository sans écritures concurrentes ou via capture atomique compatible ; contrôler l'intégrité avant usage. Outils, planning, réversibilité et prestation restent à définir.

*Repères : V16 S30 ; Elastic self-managed repositories ; O09.*

### Q49 — P1 — Que se passe-t-il si nous supprimons un snapshot arrivé en fin de rétention ?
Elasticsearch doit rester maître du cycle de vie du repository : des données peuvent être partagées entre plusieurs snapshots. Les politiques d'archivage et de protection doivent respecter ce fonctionnement. Sur ObjectScale, Object Lock peut empêcher certaines suppressions pendant la durée de rétention. Sur Hybrid, le recyclage des médias dépend de la politique d'archivage. On ne configure pas une expiration indépendante des objets d'un repository actif sans accord applicatif.

*Repères : V16 slides 15, 28, 29, 30 ; E1, D3 ; KB §07.*

### Q50 — P1 — Existe-t-il un risque de verrouillage fournisseur ?
L'accès S3 est un bon point de départ pour conserver une interface commune, mais cela ne rend pas les politiques de protection, les catalogues ni les formats d'archive interchangeables. Nous devons prévoir la réversibilité dès la conception : accès aux snapshots, mécanisme d'export ou de migration contrôlé, capacité de transfert, calendrier et coûts de sortie. Nous ne présumons pas une migration transparente entre plateformes ou une lecture des bandes indépendamment de la couche logicielle.

*Repères : V16 slides 30 ; KB §05 ; recommandation de préparation, pas de clause de réversibilité acquise.*

## H. Datacenter, économie et décision d'achat

### Q51 — P0 — Quelle solution consomme le moins d'énergie ?
Hybrid dispose d'un levier média passif ; ObjectScale d'un levier de densité. Les 28 puis 100 kVA ObjectScale sont des provisions d'étude pour deux sites, hors switches, non des moyennes. Hybrid : 8,03 kW IT indicatifs A0, soit 8,45 kVA avec PF 0,95, non une moyenne ni une provision. MinIO : 42,69 puis 149,80 kVA moyens modélisés par site, soit 85,39 puis 299,60 kVA au total (85,4 → 299,6 sur S18). Hybrid : 1,80 kW par Marne et 4,43 kW à Léon Frot. Comparer les coûts exige des moyennes et un périmètre homogènes ; aucun gagnant énergétique quantifié à ce stade.

*Repères : V16 S18, S27 ; O07.*

### Q52 — P1 — Quelle empreinte devons-nous réserver dans les datacenters ?
ObjectScale : 4 puis 8 racks BOM pour deux sites, 80 puis 290U matériels. MinIO : 3 puis 10 racks minimum arithmétique par Marne, soit 6 puis 20 au total (228 → 800U). Hybrid : 3 frames et 4U par Marne, 24U à Léon Frot (20U flash et 4U ScoutAM), soit 32U et 6 frames au sol, plus 4U de commutation hypothétiques ; sept équivalents racks dans le modèle à infrastructure constante, pas sept racks physiques. Les racks facturés, dégagements, charges au sol, réseau et provision finale restent à préciser.

*Repères : V16 S18, S27 ; O07.*

### Q53 — P0 — Quelle solution est la moins chère sur cinq ans ?
La slide 19 compare uniquement les deux offres Dell : ObjectScale et Hybrid. Elle présente quatre postes : CAPEX initial, CAPEX croissance, énergie et espace racks sur cinq ans, en k€ HT. Les tarifs d’étude sont 1 k€/kW/an et 10 k€/équivalent rack/an. ObjectScale : moyenne de 28 et 100 kVA convertie à PF 0,95 et 100 % de provision, soit 60,8 kW ; énergie 304 k€, espace 300 k€ (6 racks en moyenne). Hybrid : 8,03 kW IT et 7 équivalents racks constants par hypothèse ; énergie 40,15 k€, espace 350 k€. Les sous-totaux datacenter indicatifs sont 604 et 390,15 k€ ; ce ne sont ni des coûts mesurés ni un TCO exhaustif. Les autres OPEX et le refroidissement sont exclus. Six champs (quatre CAPEX, deux totaux) restent à renseigner localement. Aucun gagnant économique global déclaré.

*Repères : V16 S19 ; comparatif V16 ; O01/O07.*

### Q54 — P1 — Comment avez-vous traité les investissements déjà réalisés dans MinIO ?
MinIO reste un scénario de référence technique ; il est exclu de la projection financière S19 à la demande de l’utilisateur. Les investissements historiques déjà engagés ne sont pas facturés une seconde fois. Si BNP souhaite ultérieurement un TCO complet incluant MinIO, il faudra réconcilier renouvellements, extensions, licences, maintenance, migration et services sur un périmètre commun, sans doubles comptes.

*Repères : V16 slides 19 ; Comparatif V16 TCO ; KB §06.*

### Q55 — P1 — Est-ce que la croissance sera linéaire et le budget prévisible ?
Les achats suivent la croissance réelle, pas nécessairement une interpolation linéaire. ObjectScale croît par ajout de nœuds à densité constante ; Hybrid par médias et slots, et ressources actives selon le service. Le coût d'exploitation sur cinq ans utilise une moyenne des jalons comme convention, à remplacer par le calendrier réel quand disponible.

*Repères : V16 S17–19 ; modèle V16.*

### Q56 — P0 — Quels sont les derniers points à confirmer avant de retenir Dell ?
Nous proposons un prochain échange sur vos priorités, le design préféré et une proposition finale réunissant technique, économie et services. Les sujets d'ingénierie sont suivis séparément : qualification applicative, capacité utile, reprise, KMS et CTI. Un atelier est facultatif. Aucun engagement préalable de BNP ni POC obligatoire.

*Repères : V16 S22, S28–31 ; O01–O12.*

## I. Questions complémentaires V16

### Q57 — P0 — Pourquoi ne pas annoncer un RTO de zéro ou de cinq minutes ?
Hybrid maintient le même endpoint S3 dans le scénario de perte d'un site Marne ; le rappel et la reconstruction prennent néanmoins du temps. ObjectScale : 15 minutes par défaut pour la détection TSO, configurable à 5 minutes selon confirmation projet, avec ADO activé et routage adapté. Ce ne sont pas des RTO applicatifs mesurés. L'objectif d'étude de reprise d'accès est de quatre heures ; la restauration de masse est une autre fenêtre.

*Repères : S14/S29 ; O05.*

### Q58 — P1 — Les deux bibliothèques peuvent-elles rappeler en parallèle ?
Oui selon le retour Versity relayé par le porteur du projet. Les flux remontent des bibliothèques via les Tape Movers vers ScoutAM, qui gère le cache PowerVault. Aucun doublement de débit ni temps de récupération garanti n'en découle.

*Repères : S8 ; O04 ; confirmation humaine, pas mesure.*

### Q59 — P0 — Qu'est-ce qui est inclus dans l'accompagnement Dell ?
Dell propose de mobiliser les compétences Dell, Versity et Spectra. Collaborative Assistance couvre un point de contact jusqu'à isolation dans le périmètre éligible. La migration, les prestations, le mode de support et les SLA sont à cadrer dans la proposition finale ; aucun service complet non contractualisé n'est revendiqué.

*Repères : S20/S22/S30/S31 ; O09.*

## Navigation rapide V16
| Enjeu | Slides | Point à défendre |
|---|---|---|
| Rappel Elasticsearch | 5, 8, 23, 28 | Standard S3, chemin via ScoutAM, qualification E2E |
| Protection progressive | 7–9, 14, 29 | ONGOING vs COMPLETE, cache conservé jusqu'à deux archives |
| Capacité Hybrid | 10, 24–25 | Capacité calculée flash, médias natifs par copie |
| ObjectScale | 11–13, 26 | Une configuration, estimations 100 MB |
| CTI / TCO | 17–19, 27 | 3 scénarios techniques, 2 offres financières ; moyennes ≠ provisions |
| Accompagnement | 20–22, 30–31 | Portage Dell, proposition finale, services éligibles |

## Sources et statut
Les réponses sont anticipées, non observées chez BNP. Sources actives : V16 RC9 (visuels RC8), notes qualifiées R2, référentiel actif V16 complété par les rapports RC3–RC8 et les rapports phases 2 R2 à 6. Le comparatif Excel V16 et la KB V6 RC1 restent historiques pour les décisions modifiées ; les rapports RC3–RC8 priment. La KB V5 et la FAQ V15 sont historiques ; les preuves originales restent disponibles, leurs anciennes décisions ne sont pas actives. Les liens E1–E7, V1–V2, D1–D4 et G1 du registre de la FAQ V15 restent des localisateurs de preuves historiques ; voir le rapport P4 pour les qualifications et limites de consultation. Aucune nouvelle recherche ni recette n'est revendiquée en phase 7. Ne pas transmettre ce document interne. O01–O12 restent ouverts.


## Addendum de synchronisation RC9
Q01, Q33, Q51–Q54 et navigation/sources corrigées sur la base des rapports RC3–RC8. Q55 : la moyenne des jalons est une convention de chiffrage, non un calendrier d’achat. Les 59 questions et leur classement sont conservés. Les autres réponses restent celles du référentiel antérieur, aucune nouvelle preuve technique revendiquée. Le classeur et la KB RC1 ne sont pas actualisés dans cette phase.
