# 🎯 Workflow n8n - Surveillance Offres AEJ

[![n8n](https://img.shields.io/badge/n8n-workflow-red)](https://n8n.io)
[![Version](https://img.shields.io/badge/version-1.0-blue)](https://github.com)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

> Workflow automatisé pour surveiller quotidiennement les offres d'emploi sur le site de l'Agence Emploi Jeunes de Côte d'Ivoire.

---

## ✨ Fonctionnalités

- 🕐 **Exécution quotidienne automatique** (8h00 par défaut)
- 🌐 **Scraping intelligent** avec gestion des headers anti-bot
- 🔍 **Extraction structurée** : Titre, Lien, Date publication, Description, Date limite
- 📅 **Filtrage automatique** des offres expirées
- 🚫 **Déduplication** : ne signale que les nouvelles offres (mémoire persistante)
- 📧 **Email HTML élégant** avec design responsive
- ⚠️ **Alertes visuelles** pour les offres urgentes (deadline < 7 jours)
- 🛡️ **Gestion d'erreurs** : pas d'email si aucune nouvelle offre

---

## 🚀 Démarrage Rapide

### 1. Prérequis

- n8n installé (local ou cloud)
- Compte Gmail pour les notifications

### 2. Installation

```bash
# 1. Télécharger le workflow
git clone https://github.com/votre-repo/aej-job-scraper.git
cd aej-job-scraper

# 2. Importer dans n8n
# - Ouvrir n8n
# - Workflows → Import from File
# - Sélectionner: n8n-workflow-aej-job-scraper.json
```

### 3. Configuration Minimale

1. **Configurer Gmail** :
   - Credentials → Add Credential → Gmail OAuth2
   - Connecter votre compte Google

2. **Modifier l'email destinataire** :
   - Ouvrir le nœud "Envoyer Email Gmail"
   - Changer `sendTo` avec votre adresse

3. **Ajuster les sélecteurs CSS** :
   - Lire le [Guide de Configuration](GUIDE-CONFIGURATION.md) complet
   - Voir [Exemples de Sélecteurs CSS](SELECTEURS-CSS-EXEMPLES.md)

4. **Activer le workflow** :
   - Toggle "Active" → ON

✅ **C'est prêt !** Vous recevrez un email quotidien avec les nouvelles offres.

---

## 📁 Structure du Projet

```
├── n8n-workflow-aej-job-scraper.json    # Workflow principal (à importer dans n8n)
├── README.md                             # Ce fichier
├── GUIDE-CONFIGURATION.md                # Guide détaillé de configuration
└── SELECTEURS-CSS-EXEMPLES.md            # Exemples de sélecteurs CSS
```

---

## 🔧 Architecture du Workflow

```
┌─────────────────────┐
│  Schedule Trigger   │  ⏰ Exécution quotidienne à 8h
│    (Cron: 0 8 * * *)│
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│   HTTP Request      │  🌐 Récupère le HTML de la page
│  (avec headers)     │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│   HTML Extract      │  🔍 Extrait les données des offres
│  (CSS Selectors)    │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ Filtrer & Dédupliquer│ 🚫 Exclut offres expirées et doublons
│   (Code Node)       │     Utilise getWorkflowStaticData()
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Nouvelles Offres?  │  ❓ Vérifie s'il y a de nouvelles offres
│     (IF Node)       │
└────┬──────────┬─────┘
     │          │
     │ OUI      │ NON
     ▼          ▼
┌─────────┐  ┌──────────┐
│ Formater│  │ Aucune   │
│  Email  │  │ Nouvelle │
│  HTML   │  │  Offre   │
└────┬────┘  └──────────┘
     │
     ▼
┌─────────┐
│ Envoyer │
│  Email  │
│  Gmail  │
└────┬────┘
     │
     ▼
┌─────────┐
│ Mettre  │
│  à Jour │
│ Mémoire │
└─────────┘
```

---

## 📸 Aperçu de l'Email

L'email envoyé contient :

- **Header** avec gradient élégant
- **Résumé** : nombre de nouvelles offres
- **Cartes d'offres** avec :
  - Titre cliquable
  - Date de publication
  - Description (max 300 caractères)
  - Badge deadline (jaune si > 7 jours, rouge si urgent)
  - Bouton "Voir l'offre complète"
- **Footer** avec lien vers le site officiel

![Exemple Email](https://via.placeholder.com/600x400?text=Aperçu+Email+AEJ)

---

## ⚙️ Configuration Avancée

### Changer la Fréquence

Dans le nœud **Schedule Trigger**, modifiez le cron :

```cron
# Toutes les 6 heures
0 */6 * * *

# Deux fois par jour (9h et 18h)
0 9,18 * * *

# Tous les lundis à 8h
0 8 * * 1
```

### Filtrer par Mots-Clés

Dans le nœud **"Filtrer & Dédupliquer"**, ajoutez après la ligne 45 :

```javascript
const motsCles = ['développeur', 'data', 'marketing'];
if (!motsCles.some(mot => offre.titre.toLowerCase().includes(mot))) {
  continue; // Ignorer cette offre
}
```

### Ajouter des Destinataires

Dans le nœud **Gmail**, champ `sendTo` :

```
email1@example.com,email2@example.com,email3@example.com
```

### Sauvegarder dans une Base de Données

Ajoutez un nœud **Postgres**, **MySQL**, **Airtable**, ou **Google Sheets** après le formatage pour archiver toutes les offres.

---

## 🛠️ Dépannage Rapide

| Problème | Solution |
|----------|----------|
| ❌ Erreur 403 | Le site bloque les bots. Voir [Guide Configuration](GUIDE-CONFIGURATION.md#problème-1-erreur-403) |
| ❌ Aucune donnée extraite | Sélecteurs CSS invalides. Voir [Exemples Sélecteurs](SELECTEURS-CSS-EXEMPLES.md) |
| ❌ Toutes les offres filtrées | Vérifier le format des dates ou réinitialiser la mémoire |
| ❌ Email non reçu | Vérifier credentials Gmail et spam |
| ❌ Workflow ne se déclenche pas | Vérifier que le toggle "Active" est ON |

📖 **Guide complet** : [GUIDE-CONFIGURATION.md](GUIDE-CONFIGURATION.md)

---

## 🔒 Sécurité & Bonnes Pratiques

✅ **À FAIRE** :
- Utiliser OAuth2 pour Gmail (pas de mot de passe)
- Limiter à 1-2 exécutions par jour maximum
- Respecter le fichier robots.txt du site
- Demander l'autorisation pour usage commercial

❌ **À ÉVITER** :
- Partager le JSON avec vos credentials
- Surcharger le serveur avec trop de requêtes
- Utiliser pour du spam ou des fins malveillantes

---

## 📊 Données Stockées

### Mémoire Persistante (StaticData)

Le workflow stocke dans `getWorkflowStaticData('global')` :

```javascript
{
  offresSeen: [
    "https://agenceemploijeunes.ci/offre/123",
    "https://agenceemploijeunes.ci/offre/124",
    // ... (max 500 dernières offres)
  ]
}
```

Cette mémoire permet de ne notifier que les **nouvelles** offres.

### Réinitialiser la Mémoire

Si vous voulez tout re-recevoir, créez un nœud Code temporaire :

```javascript
const staticData = getWorkflowStaticData('global');
staticData.offresSeen = [];
return [{ json: { message: 'Mémoire effacée' } }];
```

---

## 🤝 Contribution

Les contributions sont les bienvenues !

1. Fork le projet
2. Créer une branche (`git checkout -b feature/amelioration`)
3. Commit (`git commit -m 'Ajout fonctionnalité X'`)
4. Push (`git push origin feature/amelioration`)
5. Ouvrir une Pull Request

---

## 📝 Changelog

### Version 1.0 (2025-12-07)

- ✨ Version initiale
- 🌐 Scraping avec HTTP Request + HTML Extract
- 🚫 Filtrage par date et déduplication
- 📧 Email HTML responsive
- ⚠️ Alertes urgentes pour deadlines < 7 jours
- 💾 Mémoire persistante avec StaticData

---

## 📞 Support

- 📖 **Documentation** : [GUIDE-CONFIGURATION.md](GUIDE-CONFIGURATION.md)
- 💬 **Forum n8n** : https://community.n8n.io
- 🐛 **Issues** : [GitHub Issues](https://github.com/votre-repo/issues)
- 🌐 **Site AEJ** : https://agenceemploijeunes.ci

---

## 📄 Licence

MIT License - Libre d'utilisation et de modification.

**Disclaimer** : Ce projet n'est pas affilié à l'Agence Emploi Jeunes. Utilisez-le de manière responsable et respectueuse.

---

## ⭐ Remerciements

- **n8n** pour leur plateforme d'automatisation géniale
- **Agence Emploi Jeunes** pour leur travail en faveur de l'emploi des jeunes
- Tous les contributeurs et utilisateurs

---

**Fait avec ❤️ pour la communauté ivoirienne**

**Bonne chance dans votre recherche d'emploi ! 🚀**
