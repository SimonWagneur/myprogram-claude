# Le plugin MyProgram pour Claude — guide pour les sessions Claude

Ce dépôt est la **marketplace** du plugin MyProgram pour Claude (F3-D440). Il ne
contient aucun code : un connecteur qui pointe vers le serveur MCP de production
(`https://my-program.app/mcp`, fonction Edge `mcp` du dépôt `myprogram-mobile`)
et cinq skills qui disent à Claude comment s'en servir.

```
.claude-plugin/marketplace.json        la marketplace « myprogram » (un plugin)
plugins/myprogram/.claude-plugin/plugin.json
plugins/myprogram/.mcp.json            le serveur, en HTTP ; OAuth par enregistrement dynamique
plugins/myprogram/skills/*/SKILL.md    getting-started, training-programs, nutrition, weekly-review, app-help
plugins/myprogram/.claude-plugin/icon.png  l'icône de l'app (1024 px), là où le répertoire la cherche
plugins/myprogram/README.md            la fiche, pour qui l'installe et pour la revue du répertoire
```

## Règles

- **Les textes du plugin sont en anglais** (fiche, README, skills) : ils servent tous
  les athlètes, et la revue du répertoire de Claude les lit. Les skills disent de
  répondre dans la langue du profil. Ce guide et les commits restent en **français**.
- **La conduite fait foi côté serveur** : les instructions du serveur MCP
  (`INSTRUCTIONS`, `supabase/functions/mcp/protocole.ts` de `myprogram-mobile`) et les
  descriptions d'outils. Une skill les applique à un cas d'usage, elle ne les
  contredit jamais. Un outil renommé ou ajouté côté serveur se reporte ici.
- **N'invente aucun libellé** d'écran : les chemins de l'app viennent du centre d'aide
  (`myprogram-web/src/content/aide/`).
- **Une version par sortie** : tout changement monte `version` dans `plugin.json` **et**
  dans l'entrée de `marketplace.json` (elles doivent être égales), puis
  `claude plugin tag plugins/myprogram --push`.

## Vérifier avant de pousser

```bash
claude plugin validate . --strict
claude plugin validate plugins/myprogram --profile directory --strict
```

Les deux doivent passer. Pour l'essayer sans toucher à sa configuration : un `HOME`
jetable, `claude plugin marketplace add <ce dossier>`, `claude plugin install
myprogram@myprogram`, `claude mcp list` (attendu : « Needs authentication »).

## Où il est branché

- Le bouton « Connecter Claude » de l'app passe par `my-program.app/connecter?a=claude`,
  qui ouvre aujourd'hui l'ajout d'un **connecteur personnalisé** dans Claude
  (`FICHE_PLUGIN`, `myprogram-web/src/lib/connexionAssistant.ts`). Quand le plugin est
  publié dans le répertoire de Claude, `FICHE_PLUGIN.claude` pointe vers sa fiche.
- La connexion elle-même (passage depuis l'app, accord dans l'app, code par e-mail) :
  `myprogram-mobile/docs/mcp/README.md`, « Se connecter sans mot de passe (F3-D440) ».
