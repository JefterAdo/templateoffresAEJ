# ⚡ Démarrage Rapide - 5 Minutes

## 🎯 Objectif

Recevoir un email quotidien avec les nouvelles offres d'emploi de l'AEJ.

---

## 📦 En 5 Étapes

### 1️⃣ Importer le Workflow (1 min)

```bash
# Dans n8n:
Workflows → Import from File → Sélectionner "n8n-workflow-aej-job-scraper.json"
```

### 2️⃣ Configurer Gmail (2 min)

```bash
# Dans n8n:
1. Credentials → Add Credential → Gmail OAuth2
2. Se connecter avec Google
3. Autoriser n8n
```

### 3️⃣ Modifier l'Email Destinataire (30 sec)

```bash
# Dans le workflow:
1. Cliquer sur le nœud "Envoyer Email Gmail"
2. Champ "Send To" → Remplacer par votre email
```

### 4️⃣ Ajuster les Sélecteurs CSS (1 min)

**⚠️ CRITIQUE** : Les sélecteurs doivent correspondre au site réel.

```bash
# Méthode rapide:
1. Aller sur https://agenceemploijeunes.ci/site/offres-emplois
2. F12 → Inspecter une offre
3. Noter la classe CSS (ex: .job-card)
4. Dans n8n → Nœud "Extraire Offres HTML"
5. Modifier les sélecteurs
```

**Exemples de sélecteurs à essayer:**
```css
.job-card .card-title
.offre-titre
h3.title a
```

📖 **Guide détaillé:** [SELECTEURS-CSS-EXEMPLES.md](SELECTEURS-CSS-EXEMPLES.md)

### 5️⃣ Activer le Workflow (30 sec)

```bash
# En haut à droite:
Toggle "Active" → ON (vert)
```

✅ **Terminé !** Vous recevrez un email chaque jour à 8h si de nouvelles offres sont disponibles.

---

## 🧪 Test Immédiat

**Avant d'activer**, testez le workflow:

```bash
1. Cliquer sur "Execute Workflow" (en haut)
2. Vérifier que chaque nœud s'exécute ✅
3. Vérifier votre email
```

### ❌ Problèmes Fréquents

| Erreur | Solution Rapide |
|--------|----------------|
| **403 Forbidden** | Le site bloque les bots. Voir [GUIDE-CONFIGURATION.md](GUIDE-CONFIGURATION.md#problème-1-erreur-403) |
| **Aucune donnée** | Sélecteurs CSS incorrects. Lire [SELECTEURS-CSS-EXEMPLES.md](SELECTEURS-CSS-EXEMPLES.md) |
| **Email non reçu** | Vérifier Spam + credentials Gmail |

---

## 🎨 Personnalisation (Optionnel)

### Changer l'Heure d'Exécution

```bash
Nœud "Schedule Trigger" → Expression cron
```

| Quand | Expression Cron |
|-------|----------------|
| **9h tous les jours** | `0 9 * * *` |
| **2x par jour (8h et 18h)** | `0 8,18 * * *` |
| **Toutes les 6h** | `0 */6 * * *` |

### Ajouter des Destinataires

```bash
Nœud "Gmail" → Send To:
email1@example.com,email2@example.com
```

---

## 📚 Documentation Complète

- 📖 **README**: Vue d'ensemble du projet
- 🔧 **GUIDE-CONFIGURATION**: Configuration détaillée et dépannage
- 🎨 **SELECTEURS-CSS-EXEMPLES**: Guide des sélecteurs CSS

---

## 🆘 Aide

**Bloqué ?** → Lisez [GUIDE-CONFIGURATION.md](GUIDE-CONFIGURATION.md)

**Questions ?** → Forum n8n: https://community.n8n.io

---

**🚀 Bonne chance dans votre recherche d'emploi !**
