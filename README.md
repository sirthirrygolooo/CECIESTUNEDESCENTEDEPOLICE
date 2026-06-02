# CECIESTUNEDESCENTEDEPOLICE
Agent d'aide à la recherche de malfrats fugitifs du FBI 👀

# Plugin Claude Code pour la traque & la Sécurité Civile (API FBI Wanted)

Ce plugin ajoute un ensemble cohérent de compétences (skills) à l'agent Claude Code pour aider à la prise de décision rapide lors de la détection d'individus dangereux ou de menaces terroristes sur un territoire.

## Installation Locale
Pour déployer et tester ce plugin sur votre terminal :

```bash
# Cloner le dépôt
git clone https://github.com/sirthirrygolooo/CECIESTUNEDESCENTEDEPOLICE.git
cd CECIESTUNEDESCENTEDEPOLICE

# Installer les dépendances Python
pip install -r requirements.txt

# Installer les skills dans le répertoire Claude Code
cp -r fbi_wanted_emergency/ ~/.claude/skills/
cp -r fbi_geo_match/ ~/.claude/skills/
cp -r confinement_protocole/ ~/.claude/skills/
```
