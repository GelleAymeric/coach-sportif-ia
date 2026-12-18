# Coach IA pour sport fonctionnel (CrossFit / Hyrox)

Application de coaching pilotée par un agent IA, destinée aux pratiquants de
CrossFit, Hyrox et sport fonctionnel.

## Fonctionnalités visées
- Journal de séances (WODs, entraînements Hyrox, force)
- Suivi de la progression : records personnels, volume, temps par station
- Génération de programmes personnalisés selon objectifs, niveau et matériel
- Adaptation du plan selon la fatigue, les blessures et la disponibilité
- Programmes de mobilité adaptés : routines courtes (échauffement, récupération,
  séance dédiée) générées selon les mouvements du jour, les zones raides ou
  douloureuses déclarées et le niveau du pratiquant
- Analyse d'une course Hyrox : points faibles par station, stratégie d'allure

## Domaine métier
- CrossFit : WODs (AMRAP, EMOM, For Time), mouvements gymnastiques,
  haltérophilie, charges en % du 1RM, benchmarks (Fran, Murph...), scaling
  (Rx / scaled)
- Hyrox : 8 x (1 km de course + 1 station : SkiErg, sled push, sled pull,
  burpee broad jumps, rowing, farmers carry, sandbag lunges, wall balls),
  temps par segment, allures, transitions
- Mobilité : épaules (overhead, snatch, kipping), hanches et chevilles (squat,
  fentes), thoracique, poignets (front rack, handstand) ; échauffement
  dynamique, étirements, travail de contrôle articulaire, routines de
  récupération après effort
- Suivi : charges, répétitions, temps, RPE, fatigue, récupération, blessures

## Stack technique
- Python 3, environnement virtuel `.venv`
- Agent IA : API d'un LLM avec appel d'outils (tool use), boucle d'agent écrite
  à la main, sans framework d'agents
- Stockage : JSON/CSV au départ, puis SQLite
- API : FastAPI
- Interface : web ou mobile (à définir)

## Conventions
- Code et commentaires clairs, fonctions courtes et typées (type hints)
- Un module par responsabilité (données, outils de l'agent, logique de coaching)
- Les secrets (clés d'API) sont dans `.env`, jamais commités
- Commits petits et fréquents, messages explicites
- Tests pour la logique de calcul (records, volume, allures)

## Feuille de route
1. Lecture d'un fichier de séances et calcul de statistiques
2. Premier appel à un LLM : bilan en texte des séances
3. Agent avec outils : historique, ajout de séance, charge hebdomadaire
4. Coach complet : mémoire SQLite, programmes personnalisés (force,
   conditionnement et mobilité), garde-fous
5. API FastAPI puis interface

## Sécurité et santé
Le coach ne remplace ni un avis médical ni un coach diplômé. L'agent doit
rappeler cette limite pour les charges lourdes, la douleur et la récupération,
et valider ses sorties avant de les présenter.

Pour la mobilité, l'agent ne pose aucun diagnostic. En cas de douleur persistante
ou aiguë, il oriente vers un professionnel de santé (médecin, kinésithérapeute).