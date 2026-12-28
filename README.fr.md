# À propos de moi

Je suis Aniss, étudiant en 5e année d'ingénierie spécialisé en Intelligence Artificielle et Science des Données.

L'intelligence artificielle a profondément transformé ma vision et mon parcours. Alors que beaucoup l'utilisent uniquement pour gagner en vitesse, j'accorde une importance primordiale à la conception et à l'originalité. Aujourd'hui, on observe une standardisation des applications générées par l'IA ; ma force réside dans ma capacité à aller à contre-courant grâce à une maîtrise approfondie des outils et une veille technologique constante sur le marché mondial.

Je consacre une grande partie de mon temps à explorer, tester et repousser les limites des dernières innovations en IA pour donner vie à des projets créatifs et inédits, rarement vus en ligne.

Explorez mon portfolio

Je vous invite à parcourir mes projets ci-dessous. Pour chacun d'eux, une courte vidéo de présentation est disponible pour vous donner un aperçu concret des fonctionnalités et de la valeur ajoutée de l'application.

🇬🇧 [English version](README.md)

---

## Projets académiques

### [Agentic Vectorial Graph RAG](https://github.com/anissfhd/agentic-vectorial-graph-rag)
*Projet de fin d'année (PFA), 4e année, spécialité IA*

Un assistant documentaire sur une thèse scientifique de 206 pages qui **décide lui-même** comment répondre : recherche vectorielle, graphe de connaissances, les deux, ou « Je ne sais pas ». 7 méthodes de chunking et 7 modèles d'embedding réellement comparés, un graphe Neo4j Aura de 66 nœuds et 171 relations, et un agent Q-Learning orchestré par LangGraph. Chaque chiffre du README remonte à un artefact versionné y compris celui qui dit que la fusion RRF a *dégradé* les résultats.

`Python` `LangGraph` `FAISS` `Neo4j` `Q-Learning` `FastAPI` `React`

### [MaintiDoc : assistant de maintenance aéronautique](https://github.com/anissfhd/maintidoc)
*Projet intégrateur, cours d'IA générative (GenAI), 2026–2027*

Un assistant qui répond en français à partir de 23 manuels techniques en anglais et montre la page qui justifie chaque réponse. Il accepte du texte ou une photo, consulte 190 960 rapports de la FAA par un serveur MCP et prépare des tickets qu'**une personne doit valider**.

`Python` `LangGraph` `MCP` `Qdrant` `FastAPI` `Telegram` `Docker`

### [VigieInterne : détection des menaces internes](https://github.com/anissfhd/vigie-interne)
*Module : Processus décisionnel Big Data*

Une plateforme Big Data qui classe les journées de travail à examiner en priorité par un analyste sécurité. Un seul flux Kafka, rejouable, alimente Spark et un lac Delta. Sur le jeu de données synthétique CERT r4.2, 1,7 million d'événements ont été rejoués et le modèle a retrouvé **les 14 personnes malveillantes** de la période de test, contre 9 pour une règle simple.

`Kafka` `Spark` `Delta Lake` `Airflow` `MLflow` `Superset` `Docker`

### [Vision 3D à partir de deux photos](https://github.com/anissfhd/vision-3d-stereo)
*Module : Artificial Vision, 2026–2027*

Deux photos prises côte à côte suffisent pour calculer la distance des objets et reconstruire la scène en 3D. Quatre méthodes sont comparées aux vraies distances : l'erreur passe de **30,6 %** avec celle codée à la main à **8,9 %** avec la meilleure d'OpenCV.

`Python` `OpenCV` `Vision stéréo` `Reconstruction 3D`

### [Deep Learning — MLP, CNN, Seq2Seq](https://github.com/anissfhd/Projet-Deep-Learning)
*Projet de fin de module, Deep Learning, 2025–2026*

Trois architectures pour trois topologies de données, avec la convolution et le pooling **écrits à la main** puis vérifiés contre PyTorch (différence maximale : 0). Démontre expérimentalement pourquoi l'initialisation constante des poids échoue la symétrie des neurones et ce que le biais inductif apporte réellement.

`PyTorch` `LeNet-5` `GRU` `Beam Search` `MNIST`

### FAILSAFE : jeu d'action
*Projet académique en équipe, dépôt privé*

Un jeu d'action Godot qui se passe dans un ordinateur, où chaque boss est un composant : alimentation, RAM, SSD, carte graphique et processeur. J'ai contribué aux combats du boss final, NEXUS.

`Godot` `GDScript` `Développement de jeu`

---

## Projets personnels : IA & Machine Learning

### [NeuroEntrepreneur AI Coach](https://github.com/anissfhd/neuroentrepreneur)
Un coach conversationnel qui aide à clarifier une idée, à étudier un marché et à transformer une offre choisie en plan de tâches. LangGraph orchestre le dialogue et les confirmations, SQLite conserve l’historique et un processus dédié surveille les échéances.

`Python` `LangGraph` `OpenAI` `Streamlit` `SQLite` `Docker`

### [Taxi Joliette Voice Agent](https://github.com/anissfhd/taxi-joliette-voice-agent)
Un agent téléphonique IA qui prend des réservations de taxi en français québécois. La conversation est la partie facile la difficile est de **ne jamais créer deux fois la même course**, résolue par la sérialisation par appel doublée d'une idempotence `request_id`, et par un `z.literal(true)` Zod qui rend structurellement impossible de réserver sans confirmation explicite du client.

`TypeScript` `Twilio ConversationRelay` `OpenAI` `n8n` `Zod` `Docker`

### [Qualité de l'air — Détection d'anomalies](https://github.com/anissfhd/air-quality-anomaly-detection)
Un an de mesures horaires de capteurs, et deux détecteurs d'anomalies qui ne s'accordent que sur **42 %** des événements. Le désaccord est le résultat : le Z-score se déclenche sur un polluant extrême, l'Isolation Forest sur une combinaison inhabituelle.

`pandas` `scikit-learn` `Isolation Forest` `Régression Ridge` `Jupyter`

### [Sales AI Platform — Spécification](https://github.com/anissfhd/sales-ai-platform-specs)
Un travail de conception plutôt que du code : environ 68 000 mots définissant une plateforme autonome de prospection B2B multi-pays un cycle de vie en 13 étapes, la conformité comme barrière stricte, et un benchmark fournisseur complet.

`System Design` `Spécification produit` `Architecture`

---

## Projets personnels : Développement logiciel

### [Site d'un cabinet de psychologie](https://github.com/anissfhd/cabinet-psychologue-website)
Un site pensé pour des parents inquiets : une vidéo de fond pilotée par le scroll, **figée sur chaque chapitre puis relancée à la frame exacte où elle s'était arrêtée**, une page dédiée à la prise de rendez-vous, et un envoi de mail qui ne stocke volontairement aucune donnée de santé.

`Next.js` `TypeScript` `Tailwind CSS` `Framer Motion` `Lenis`

### [HD Radar — Trainer de jeu](https://github.com/anissfhd/hd-radar-trainer)
Un trainer pour un jeu de 2002 sans SDK ni code source : radar et ESP en surimpression, création et contrôle de jusqu'à 50 soldats, clonage de véhicules, et deux utilitaires qui donnent à l'hôte l'autorité sur l'IA ennemie en coopération LAN. Environ 35 000 lignes de C++, bâties sur des offsets et des signatures mesurés dans le processus en cours.

`C++17` `Reverse engineering` `DirectX 9` `Dear ImGui` `Win32`

### [CDHubs — E-commerce de produits digitaux](https://github.com/anissfhd/cdhubs-digital-products)
Une boutique de vente de produits numériques, en trois briques déployables : une API NestJS + Prisma sur 11 modèles, une console d'administration Next.js, et une vitrine statique bilingue français/arabe pensée pour l'hébergement mutualisé.

`NestJS` `Prisma` `PostgreSQL` `Next.js` `TypeScript`

### [Club Sport — Plateforme de gestion](https://github.com/anissfhd/club-sport-management)
Membres, événements, entraînements, paiements et notifications au même endroit. Les échéances de paiement sont modélisées comme des lignes plutôt que comme un drapeau, ce qui rend la question « qui doit encore quoi » répondable.

`Django REST Framework` `Next.js` `JWT` `Tailwind CSS` `MySQL`

### [Azelle — Application d'échange linguistique](https://github.com/anissfhd/azelle-android)
Application Android qui met en relation autour de l'échange linguistique. Un onboarding guidé en 10 étapes construit un profil linguistique, langue maternelle, langues apprises avec un niveau pour chacune avec une progression persistée côté serveur : fermer l'application en cours d'inscription reprend là où on s'était arrêté.

`Kotlin` `Jetpack Compose` `Material 3` `Supabase`

### [Chess Infinity](https://github.com/anissfhd/chess-infinity)
Application Flutter de gestion de tournois pour un club d'échecs. Prototype à un stade précoce, un écran de lancement animé sur une ossature six plateformes.

`Flutter` `Dart`

---

<sub>Chaque dépôt documente ce qui fonctionne, ce qui ne fonctionne pas, et ce qui manque encore.</sub>
