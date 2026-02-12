# ADL Propal Review

Agent Microsoft 365 Copilot spécialisé dans la revue de propositions commerciales (propals). Il analyse automatiquement vos documents et extrait les informations clés : client, ADL, projet, montant, type d'engagement, et vérifie la présence des éléments essentiels (contexte, RACI, planning, livrables, synthèse financière, gouvernance).

---

## Prérequis

Avant de commencer, assurez-vous d'avoir les éléments suivants installés sur votre poste :

### 1. Visual Studio Code
- Téléchargez et installez **VS Code** depuis [https://code.visualstudio.com/](https://code.visualstudio.com/)
- Lancez l'installation et suivez les étapes (gardez les options par défaut)

### 2. Node.js
- Téléchargez et installez **Node.js** (version 18, 20 ou 22) depuis [https://nodejs.org/](https://nodejs.org/)
- Choisissez la version **LTS** (recommandée)
- Lancez l'installation et suivez les étapes (gardez les options par défaut)

### 3. Extension Microsoft 365 Agents Toolkit
- Ouvrez VS Code
- Cliquez sur l'icône **Extensions** dans la barre latérale gauche (ou `Ctrl+Shift+X`)
- Recherchez **Microsoft 365 Agents Toolkit**
- Cliquez sur **Installer**

### 4. Compte Microsoft 365
- Vous devez disposer d'un **compte Microsoft 365** avec une **licence Copilot** active
- Le **sideloading d'applications** doit être autorisé sur votre tenant

### 5. Git
- Téléchargez et installez **Git** depuis [https://git-scm.com/downloads](https://git-scm.com/downloads)
- Lors de l'installation, gardez les options par défaut

---

## Récupérer le projet depuis GitHub

### Si vous n'avez jamais utilisé Git

1. Ouvrez un **terminal** (PowerShell ou Invite de commandes) :
   - Appuyez sur `Windows + R`, tapez `powershell`, puis Entrée

2. Naviguez vers le dossier où vous voulez stocker le projet :
   ```
   cd C:\Users\VOTRE_NOM\Documents
   ```

3. Clonez le dépôt (copiez-collez cette commande en remplaçant l'URL par celle du dépôt) :
   ```
   git clone https://github.com/davyburgevin/ADL-Propal-Review-V4.git
   ```

4. Un dossier `ADL-Propal-Review-V4` va se créer automatiquement avec tout le projet

### Ouvrir le projet dans VS Code

1. Ouvrez **VS Code**
2. Allez dans **Fichier > Ouvrir le dossier** (ou `Ctrl+K Ctrl+O`)
3. Naviguez jusqu'au dossier `ADL-Propal-Review-V4` que vous venez de cloner
4. Cliquez sur **Sélectionner un dossier**

---

## Lancer l'agent en local

1. Dans VS Code, cliquez sur l'icône **Microsoft 365 Agents Toolkit** dans la barre latérale gauche
2. Dans la section **Accounts**, connectez-vous avec votre **compte Microsoft 365**
3. Lancez l'agent de l'une des manières suivantes :
   - Appuyez sur `F5`
   - Ou sélectionnez `Preview Local in Copilot (Edge)` ou `Preview Local in Copilot (Chrome)` dans le menu de débogage
4. Le navigateur va s'ouvrir sur Microsoft 365 Copilot
5. Sélectionnez l'agent **ADL Propal Review** dans la liste
6. Partagez un fichier de proposition commerciale et l'agent l'analysera automatiquement

---

## Structure du projet

| Dossier / Fichier | Description |
|---|---|
| `appPackage/instruction.txt` | Instructions de l'agent (comportement, règles d'analyse) |
| `appPackage/declarativeAgent.json` | Configuration de l'agent déclaratif |
| `appPackage/manifest.json` | Manifeste de l'application Microsoft 365 |
| `env/` | Fichiers d'environnement (générés automatiquement) |
| `Tableau_Client_ADL.xlsx` | Référentiel de correspondance Client / ADL |

---

## Fonctionnement de l'agent

Quand vous partagez une proposition commerciale, l'agent affiche un tableau d'analyse avec :

| Critère | Description |
|---|---|
| Nom du client | Extrait du document |
| ADL | Recherché dans le fichier Tableau_Client_ADL.xlsx |
| Nom du projet | Extrait du document |
| Montant de la proposition | Extrait du document |
| Type d'engagement | T&M, Fixed Fees ou mix |
| Rappel du contexte | ✅ ou ❌ |
| Présence de RACI | ✅ ou ❌ |
| Présence de planning | ✅ ou ❌ |
| Présence de livrables | ✅ ou ❌ |
| Présence de synthèse financière | ✅ ou ❌ |
| Présence d'un modèle de gouvernance | ✅ ou ❌ |

Après le tableau, vous pouvez taper un numéro (1 à 6) pour obtenir les détails d'un critère spécifique.
- [Add API plugins](https://learn.microsoft.com/microsoft-365-copilot/extensibility/build-declarative-agents?tabs=ttk&tutorial-step=7) for agent to interact with REST APIs.

## Addition information and references

- [Declarative agents for Microsoft 365](https://aka.ms/teams-toolkit-declarative-agent)
