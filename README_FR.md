# Utiliser Ollama avec Claude Code

Cette documentation explique comment installer et configurer **Ollama** avec **Claude Code** pour utiliser des modèles open source en local.

---

## 1. Installation de Claude Code

Claude Code est l'outil de codage agentique d'Anthropic. Il se charge d'analyser, modifier et exécuter du code dans votre répertoire de travail.

**Documentation officielle :**
- [claude.com/product/claude-code](https://claude.com/product/claude-code)
- [github.com/anthropics/claude-code](https://github.com/anthropics/claude-code)

### Via le script d'installation (recommandé)

**macOS / Linux**
```bash
curl -fsSL https://claude.ai/install.sh | bash
```

**Windows (PowerShell)**
```powershell
irm https://claude.ai/install.ps1 | iex
```

### Via npm

**macOS / Linux / Windows**
```bash
npm install -g @anthropic-ai/claude-code
```

> **Note :** L'installation via npm est fonctionnelle mais peut afficher des avertissements de dépréciation selon les versions.

---

## 2. Installation d'Ollama

Ollama expose une API compatible Anthropic, ce qui permet à Claude Code de s'y connecter et d'utiliser des modèles locaux.

**Documentation officielle :** [docs.ollama.com/integrations/claude-code](https://docs.ollama.com/integrations/claude-code)

### Installation

**macOS / Linux**
```bash
curl -fsSL https://ollama.com/install.sh | bash
```

**Windows**

Téléchargez et exécutez l'installateur depuis [ollama.com/download](https://ollama.com/download), ou via winget :
```powershell
winget install Ollama.Ollama
```

### Authentification / Création de compte

Si vous utilisez les modèles cloud d'Ollama, vous devez vous authentifier :

**macOS / Linux / Windows**
```bash
ollama signin
```

Ou créez un compte sur [ollama.com](https://ollama.com) et suivez les instructions. Pour les modèles purement locaux, cette étape n'est pas obligatoire.

### Démarrage du service en arrière-plan

**macOS / Linux**
```bash
ollama serve &
```

**Windows (PowerShell)**
```powershell
Start-Process ollama -ArgumentList "serve" -WindowStyle Hidden
```

> Sur Windows, Ollama peut aussi se lancer automatiquement au démarrage via l'application installée (icône dans la barre des tâches).

Le service écoute par défaut sur `http://localhost:11434`.

### Téléchargement du modèle

**macOS / Linux / Windows**
```bash
ollama pull qwen3-coder:480b-cloud
```

> **Modèles recommandés :** `qwen3-coder`, `glm-4.7`, `gpt-oss:20b`, `gpt-oss:120b`. Les modèles cloud sont disponibles sur [ollama.com/search?c=cloud](https://ollama.com/search?c=cloud).

> **Note :** Claude Code nécessite une grande fenêtre de contexte. Un minimum de 64k tokens est recommandé. Consultez la [doc sur la longueur de contexte](https://docs.ollama.com/context-length) pour ajuster ce paramètre dans Ollama.

---

## 3. Configuration de l'intégration

### Configuration rapide (recommandée)

Ollama propose une commande tout-en-un pour configurer et lancer l'intégration :

**macOS / Linux / Windows**
```bash
ollama launch claude
```

Pour configurer sans lancer immédiatement :

```bash
ollama launch claude --config
```

### Configuration manuelle

Si vous préférez configurer manuellement, définissez les variables d'environnement suivantes.

**macOS / Linux** (à ajouter dans `.bashrc`, `.zshrc`, etc.) :
```bash
export ANTHROPIC_AUTH_TOKEN=ollama
export ANTHROPIC_API_KEY=""
export ANTHROPIC_BASE_URL=http://localhost:11434
```

**Windows (PowerShell)** — pour la session courante :
```powershell
$env:ANTHROPIC_AUTH_TOKEN="ollama"
$env:ANTHROPIC_API_KEY=""
$env:ANTHROPIC_BASE_URL="http://localhost:11434"
```

Pour les rendre permanentes sous Windows :
```powershell
[System.Environment]::SetEnvironmentVariable("ANTHROPIC_AUTH_TOKEN","ollama","User")
[System.Environment]::SetEnvironmentVariable("ANTHROPIC_API_KEY","","User")
[System.Environment]::SetEnvironmentVariable("ANTHROPIC_BASE_URL","http://localhost:11434","User")
```

### Alias utiles

**macOS / Linux** :
```bash
# Utiliser Claude Code avec le modèle Ollama par défaut
alias claude="claude --model qwen3-coder:480b-cloud"

# Mode sans confirmation de permissions (à utiliser avec précaution)
alias claude-yolo="claude --dangerously-skip-permissions"
```

Ajoutez ces lignes dans votre fichier de configuration shell, puis rechargez-le :
```bash
source ~/.bashrc   # ou source ~/.zshrc
```

**Windows (PowerShell)** — ajoutez dans votre profil PowerShell (`notepad $PROFILE`) :
```powershell
function claude { claude.cmd --model qwen3-coder:480b-cloud @args }
function claude-yolo { claude.cmd --dangerously-skip-permissions @args }
```

---

## 4. Utilisation

Une fois configuré, lancez Claude Code normalement :

```bash
claude "Refactorise ce fichier Python pour améliorer la lisibilité"
```

---

## Systèmes supportés

- Linux
- macOS
- Windows (natif via PowerShell)
- Android (via Termux)

---

## Ressources

- [Documentation officielle Ollama](https://docs.ollama.com/)
- [Intégration Claude Code × Ollama](https://docs.ollama.com/integrations/claude-code)
- [Claude Code sur GitHub](https://github.com/anthropics/claude-code)
- [Modèle qwen3-coder sur Ollama](https://ollama.com/library/qwen3-coder)
- [Longueur de contexte dans Ollama](https://docs.ollama.com/context-length)

