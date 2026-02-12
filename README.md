# ADL Propal Review

Agent Microsoft 365 Copilot spécialisé dans la revue de propositions commerciales (propals). Il analyse automatiquement vos documents et extrait les informations clés : client, ADL, projet, montant, type d'engagement, et vérifie la présence des éléments essentiels (contexte, RACI, planning, livrables, synthèse financière, gouvernance).

> 📖 **Pour l'installation et la configuration**, consultez le [Wiki - Installation](https://github.com/Avanade-Region-Gallia/ADL-Propal-Review-V4/wiki/Installation)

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

Ajoutez un fichier de proposition et demandez une analyse