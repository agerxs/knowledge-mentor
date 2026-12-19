# Knowledge Mentor

**Coder avec l’IA sans arrêter d’apprendre.**

Un Agent Skill proposé par **Elvis AMANI**, à l'occasion du **DevFest Côte d’Ivoire du 19 décembre 2026**. Il aide à réduire le risque de dette de connaissance : livrer des fonctionnalités sans perdre sa capacité à comprendre, vérifier, modifier et diagnostiquer son logiciel.

> Déléguer ce que je maîtrise. Challenger ce que je pense maîtriser. Pratiquer ce que je ne maîtrise pas.

## Trois modes de travail

| Mode | Objectif |
| --- | --- |
| Exécution | Déléguer une tâche déjà maîtrisée et vérifier le résultat. |
| Collaboration | Confronter son analyse, valider un plan, puis effectuer une revue critique. |
| Apprentissage | Recevoir des indices progressifs, pratiquer soi-même, puis vérifier sa compréhension. |

Le Skill est indépendant du langage : Python, JavaScript, Java, PHP, Go, etc. Il s'appuie sur les acquis du développeur et adapte la profondeur d'apprentissage à ses responsabilités.

## Installation dans Google Antigravity

### 1. Installation manuelle (tous systèmes)

1. Ouvrez [SKILL.md](SKILL.md) dans ce dépôt, puis téléchargez le fichier brut (Raw).
2. Ouvrez votre projet dans Antigravity.
3. À la racine du projet, créez le dossier `.agents/skills/knowledge-mentor/` et placez-y le fichier téléchargé, nommé exactement `SKILL.md`.

```text
mon-projet/
└── .agents/
    └── skills/
        └── knowledge-mentor/
            └── SKILL.md
```

### 2. Installation rapide par terminal (macOS/Linux)

Depuis la racine du projet :

```sh
mkdir -p .agents/skills/knowledge-mentor
curl -fsSL https://raw.githubusercontent.com/agerxs/knowledge-mentor/main/SKILL.md \
  -o .agents/skills/knowledge-mentor/SKILL.md
```

### 3. Installation globale (tous vos projets)

Sur macOS/Linux :

```sh
mkdir -p ~/.gemini/config/skills/knowledge-mentor
curl -fsSL https://raw.githubusercontent.com/agerxs/knowledge-mentor/main/SKILL.md \
  -o ~/.gemini/config/skills/knowledge-mentor/SKILL.md
```

Sur Windows, dans PowerShell :

```powershell
$dir = Join-Path $HOME ".gemini/config/skills/knowledge-mentor"
New-Item -ItemType Directory -Force -Path $dir | Out-Null
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/agerxs/knowledge-mentor/main/SKILL.md" -OutFile (Join-Path $dir "SKILL.md")
```

### 4. Vérifier l'installation

- Ouvrez une nouvelle conversation Antigravity dans votre projet.
- Dans l'IDE, vérifiez si Knowledge Mentor apparaît dans le menu **Customizations** du panneau Agent.
- Si votre interface accepte les commandes de Skills, saisissez `/knowledge-mentor`. Sinon, demandez explicitement « Utilise le Skill knowledge-mentor pour cette tâche. »
- Testez avec l'exemple d'apprentissage ci-dessous : l'agent doit proposer une démarche de mentorat plutôt que générer d'emblée toute la solution.

Pour désinstaller le Skill, supprimez uniquement son dossier `knowledge-mentor` à l'emplacement où vous l'avez installé. Pour mettre à jour une copie de base, remplacez son fichier `SKILL.md` par la dernière version après avoir sauvegardé vos personnalisations éventuelles.

Consultez la [documentation officielle des Agent Skills d'Antigravity](https://antigravity.google/docs/skills/) pour les variantes propres à votre version. Le fichier suit le format Agent Skills et peut être adapté à d'autres agents compatibles ; leur prise en charge n'a pas été testée. Aucun script, abonnement supplémentaire ou clé API n'est nécessaire pour installer ce fichier ; l'usage de l'agent reste soumis à ses propres conditions.

## Utilisation

Dans Antigravity, invoquez le Skill avec `/knowledge-mentor` lorsque votre interface le permet, ou demandez explicitement à votre agent d’utiliser le Skill.

### Collaboration

> Mode collaboration. Je veux traiter les notifications de paiement. Voici mon architecture : … Challenge mon analyse, identifie les risques et propose un plan détaillé. Ne code pas avant ma validation.

### Apprentissage

> Mode apprentissage. Je maîtrise JavaScript mais je débute en Python. Guide-moi pour implémenter l’idempotence d’un paiement, avec un indice à la fois. Laisse-moi écrire ma solution.

### Exécution

> Mode exécution. Je maîtrise ce sujet. Implémente cette modification, vérifie les tests et résume les décisions importantes.

## Déroulement

Diagnostic → analyse personnelle → challenge → plan validé → pratique ciblée → revue → évaluation → capitalisation.

Le Skill distingue la production de la maîtrise. Une séance peut se terminer avec une fonctionnalité livrée, des connaissances effectivement pratiquées et un exercice à refaire sans assistance.

## Statut

Première version de démonstration : le contenu et le format ont été vérifiés. Les comportements en conditions réelles dépendent du modèle et de l'agent ; ils doivent être testés et affinés en pratique. Un Skill n'est pas un mécanisme de sécurité ni une garantie d'apprentissage durable.

Les exemples de paiement sont fictifs et pédagogiques, et ne constituent pas une implémentation destinée à la production.

Les retours et contributions sont les bienvenus via les issues et pull requests.

## Licence

[MIT](LICENSE).
