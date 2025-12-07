# 📘 Guide de Configuration - Workflow AEJ Job Scraper

## 🎯 Vue d'ensemble

Ce workflow n8n surveille quotidiennement les offres d'emploi sur https://agenceemploijeunes.ci/site/offres-emplois et envoie par email uniquement les nouvelles offres non expirées.

---

## 📋 Table des Matières

1. [Prérequis](#prérequis)
2. [Installation](#installation)
3. [Configuration des Sélecteurs CSS](#configuration-des-sélecteurs-css)
4. [Configuration Email](#configuration-email)
5. [Test et Déploiement](#test-et-déploiement)
6. [Dépannage](#dépannage)

---

## 🔧 Prérequis

### Logiciels Requis
- **n8n** installé (version 1.0+)
  - Installation locale: `npm install -g n8n`
  - Ou utiliser n8n Cloud: https://n8n.io
- **Compte Gmail** (pour les notifications)

### Compétences Requises
- Connaissance basique de n8n
- Capacité à inspecter le HTML d'une page web (DevTools)
- Optionnel: Connaissance des sélecteurs CSS

---

## 📥 Installation

### Étape 1: Importer le Workflow

1. Ouvrez n8n dans votre navigateur
2. Cliquez sur **"Workflows"** → **"Add Workflow"**
3. Cliquez sur les **3 points** (menu) → **"Import from File"**
4. Sélectionnez le fichier `n8n-workflow-aej-job-scraper.json`
5. Le workflow s'affiche avec tous ses nœuds

### Étape 2: Vue d'ensemble des Nœuds

Le workflow contient **9 nœuds** :

| Nœud | Type | Fonction |
|------|------|----------|
| Schedule Trigger | Trigger | Déclenche le workflow chaque jour à 8h |
| Récupérer Page Offres | HTTP Request | Télécharge le HTML de la page |
| Extraire Offres HTML | HTML Extract | Extrait les données des offres |
| Filtrer & Dédupliquer | Code | Filtre les doublons et offres expirées |
| Nouvelles Offres ? | IF | Vérifie s'il y a de nouvelles offres |
| Formater Email HTML | Code | Crée l'email HTML formaté |
| Envoyer Email Gmail | Gmail | Envoie la notification |
| Mettre à Jour Mémoire | Code | Sauvegarde les IDs des offres vues |
| Aucune Nouvelle Offre | NoOp | Fin si aucune offre |

---

## 🎨 Configuration des Sélecteurs CSS

### ⚠️ IMPORTANT: Identifier les Bons Sélecteurs

Les sélecteurs CSS fournis dans le workflow sont **des exemples génériques**. Vous **DEVEZ** les adapter à la structure réelle du site.

### 🔍 Méthode pour Identifier les Sélecteurs

#### 1. Ouvrir les DevTools

1. Visitez https://agenceemploijeunes.ci/site/offres-emplois dans **Chrome** ou **Firefox**
2. Appuyez sur **F12** ou **Clic droit** → **"Inspecter"**
3. Naviguez vers l'onglet **"Elements"** (Chrome) ou **"Inspector"** (Firefox)

#### 2. Localiser une Carte d'Offre

1. Utilisez l'outil **"Sélectionner un élément"** (icône flèche en haut à gauche des DevTools)
2. Cliquez sur une **offre d'emploi** sur la page
3. Le HTML de cette offre sera surligné dans les DevTools

#### 3. Identifier la Structure

Cherchez un pattern comme ceci (exemple générique):

```html
<!-- Exemple de structure possible -->
<div class="job-card">
  <h3 class="job-title">
    <a href="/offre/123">Développeur Web Full Stack</a>
  </h3>
  <p class="job-description">
    Nous recherchons un développeur...
  </p>
  <div class="job-meta">
    <span class="date-publication">Publié le: 05/12/2024</span>
    <span class="date-limite">Date limite: 31/12/2024</span>
  </div>
</div>
```

#### 4. Noter les Classes et IDs

Notez les **classes CSS** ou **IDs** pour chaque élément:

| Donnée | Exemple de Sélecteur | Que Chercher |
|--------|---------------------|--------------|
| **Titre** | `.job-card .job-title` | Balise `<h3>`, `<h4>`, `<a>` avec le titre |
| **Lien** | `.job-card a` | Première balise `<a>` dans la carte |
| **Description** | `.job-description` | Texte de description (paragraphe, div) |
| **Date Publication** | `.date-publication` | Texte contenant "Publié" ou date |
| **Date Limite** | `.date-limite` | Texte contenant "Date limite" ou "Deadline" |

### 📝 Mettre à Jour les Sélecteurs dans n8n

1. Dans n8n, cliquez sur le nœud **"Extraire Offres HTML"**
2. Dans le panneau de droite, trouvez **"Extraction Values"**
3. Pour chaque champ, mettez à jour le **"CSS Selector"** :

```javascript
// Exemple de configuration dans n8n:

titre:
  CSS Selector: .job-card .job-title, .titre-offre h3
  Return Value: text

lien:
  CSS Selector: .job-card a, .offre-link
  Return Value: attribute
  Attribute: href

datePublication:
  CSS Selector: .date-pub, .meta .date
  Return Value: text

description:
  CSS Selector: .job-description, .offre-desc p
  Return Value: text

dateLimite:
  CSS Selector: .deadline, .date-limite
  Return Value: text
```

### 💡 Conseils pour les Sélecteurs

#### Sélecteurs Multiples (Fallback)
Utilisez des **virgules** pour essayer plusieurs sélecteurs:
```css
.job-title, .titre-offre, h3.title
```
n8n utilisera le premier qui fonctionne.

#### Sélecteurs Spécifiques vs Génériques

**Trop spécifique** (fragile):
```css
div.container > div.row > div.col-md-6 > div.card > h3
```

**Équilibré** (recommandé):
```css
.job-card .job-title
```

**Trop générique** (capture trop):
```css
h3
```

#### Test des Sélecteurs dans le Navigateur

Dans la **Console DevTools** (F12 → onglet Console):

```javascript
// Tester un sélecteur
document.querySelectorAll('.job-card .job-title')

// Si ça retourne des éléments, le sélecteur fonctionne !
```

---

## 📧 Configuration Email

### Option 1: Gmail (Recommandé)

#### 1. Configurer OAuth2 Gmail

1. Dans n8n, allez dans **"Credentials"** (menu gauche)
2. Cliquez **"Add Credential"**
3. Cherchez **"Gmail OAuth2"**
4. Suivez les instructions pour connecter votre compte Google
5. Autorisez n8n à envoyer des emails

#### 2. Configurer le Nœud Gmail

1. Cliquez sur le nœud **"Envoyer Email Gmail"**
2. Dans **"Credential to connect with"**, sélectionnez votre compte Gmail configuré
3. Dans **"Send To"**, remplacez `votre-email@exemple.com` par **votre adresse email**
4. Les champs **Subject** et **Message** sont déjà configurés dynamiquement

### Option 2: Email Standard (SMTP)

Si vous n'utilisez pas Gmail:

1. **Supprimez** le nœud "Envoyer Email Gmail"
2. Ajoutez un nœud **"Send Email"** (SMTP)
3. Configurez vos paramètres SMTP:
   - Host: `smtp.votre-provider.com`
   - Port: `587` (TLS) ou `465` (SSL)
   - Username: votre email
   - Password: votre mot de passe
4. Connectez-le après le nœud "Formater Email HTML"

---

## ⚡ Test et Déploiement

### Phase 1: Test Initial

#### 1. Test du Scraping

1. **Désactivez temporairement** le nœud Gmail (clic droit → Disable)
2. Cliquez sur le nœud **"Récupérer Page Offres"**
3. Cliquez sur **"Execute Node"** (ou **"Test Step"**)
4. Vérifiez que le HTML est bien récupéré

Si vous obtenez une **erreur 403**:

```javascript
// Le site bloque les requêtes automatisées
// Solutions possibles:

1. Ajouter plus de headers (déjà inclus dans le workflow)
2. Utiliser un proxy
3. Ajouter un délai avec un nœud "Wait"
4. Contacter l'administrateur du site pour autorisation
```

#### 2. Test de l'Extraction

1. Cliquez sur le nœud **"Extraire Offres HTML"**
2. Cliquez **"Execute Node"**
3. Vérifiez les données extraites dans le panneau de sortie
4. **Si les données sont vides ou incorrectes** → Ajustez les sélecteurs CSS (voir section précédente)

#### 3. Test du Filtrage

1. Cliquez sur **"Filtrer & Dédupliquer"**
2. Exécutez le nœud
3. Vérifiez que:
   - Les offres expirées sont exclues
   - La console montre le nombre d'offres filtrées

#### 4. Test de l'Email

1. **Réactivez** le nœud Gmail
2. Cliquez sur **"Formater Email HTML"** → Execute
3. Vérifiez que le HTML est bien formaté
4. Exécutez le nœud Gmail
5. **Vérifiez votre boîte de réception** !

### Phase 2: Test Complet (Workflow Entier)

1. En haut à droite, cliquez sur **"Execute Workflow"**
2. Le workflow complet s'exécute
3. Vérifiez chaque étape dans le panneau d'exécution
4. Confirmez la réception de l'email

### Phase 3: Activation du Workflow

1. En haut à droite, **activez le toggle** "Active"
2. Le workflow s'exécutera automatiquement **chaque jour à 8h00**
3. Vous recevrez un email **seulement s'il y a de nouvelles offres**

---

## 🛠️ Dépannage

### Problème 1: Erreur 403 (Accès Refusé)

**Symptôme**: Le nœud HTTP Request échoue avec "403 Forbidden"

**Solutions**:

1. **Vérifier les Headers**:
   - Le workflow inclut déjà des headers réalistes
   - Vous pouvez ajouter d'autres headers dans le nœud HTTP Request

2. **Ajouter un Délai**:
   - Insérez un nœud **"Wait"** avant le HTTP Request
   - Délai: 2-5 secondes
   - Simule un comportement humain

3. **Utiliser un Navigateur Headless**:
   - Remplacez le nœud HTTP Request par un nœud **"HTTP Request (Browser)"** si disponible
   - Ou utilisez Puppeteer/Playwright via un nœud Code

4. **Contacter le Site**:
   - Demandez l'autorisation d'utiliser leur API ou de scraper
   - Ils ont peut-être une API officielle

### Problème 2: Aucune Donnée Extraite

**Symptôme**: Le nœud HTML Extract ne retourne rien ou des valeurs vides

**Solution**:

1. **Vérifiez la structure HTML**:
   ```javascript
   // Dans le nœud Code, ajoutez temporairement:
   const html = $input.first().json.body;
   console.log(html.substring(0, 5000)); // Affiche les premiers 5000 caractères
   ```

2. **Testez les sélecteurs dans le navigateur** (voir section CSS)

3. **Le site charge peut-être le contenu en JavaScript**:
   - Si c'est le cas, HTTP Request simple ne suffira pas
   - Utilisez un navigateur headless (Puppeteer)

### Problème 3: Toutes les Offres Sont Filtrées

**Symptôme**: Le nœud "Filtrer & Dédupliquer" retourne 0 résultat

**Solutions**:

1. **Vérifier le format de date**:
   - Le code essaie de parser les dates françaises
   - Si le format est différent, adaptez la fonction `parseDate()`

2. **Désactiver temporairement le filtre de date**:
   ```javascript
   // Dans le nœud "Filtrer & Dédupliquer", commentez:
   // if (deadline && deadline < now) {
   //   continue;
   // }
   ```

3. **Réinitialiser la mémoire**:
   ```javascript
   // Dans un nœud Code temporaire:
   const staticData = getWorkflowStaticData('global');
   staticData.offresSeen = [];
   console.log('Mémoire réinitialisée');
   ```

### Problème 4: Email Non Reçu

**Symptôme**: Le workflow s'exécute mais aucun email n'arrive

**Solutions**:

1. **Vérifier les logs d'exécution**:
   - Dans n8n, allez dans **"Executions"**
   - Vérifiez si le nœud Gmail a réussi

2. **Vérifier les Spams**:
   - L'email peut être dans les courriers indésirables

3. **Vérifier l'adresse email**:
   - Dans le nœud Gmail, assurez-vous que `sendTo` est correct

4. **Vérifier les credentials Gmail**:
   - Reconnectez votre compte OAuth2

### Problème 5: Workflow Ne Se Déclenche Pas Automatiquement

**Symptôme**: Le workflow n'exécute pas à 8h

**Solutions**:

1. **Vérifier que le workflow est activé**:
   - Toggle "Active" en haut à droite doit être ON (vert)

2. **Vérifier le cron**:
   - Dans le nœud Schedule Trigger
   - Expression: `0 8 * * *` (8h00 tous les jours)

3. **Vérifier le fuseau horaire**:
   - n8n utilise le fuseau horaire du serveur
   - Ajustez l'heure si nécessaire (ex: `0 7 * * *` pour 7h)

---

## 🎓 Exemples de Personnalisation

### Changer la Fréquence d'Exécution

#### Toutes les 6 heures:
```cron
0 */6 * * *
```

#### Tous les lundis à 9h:
```cron
0 9 * * 1
```

#### Deux fois par jour (8h et 18h):
```cron
0 8,18 * * *
```

### Ajouter Plusieurs Destinataires

Dans le nœud Gmail, **"Send To"**:
```
email1@example.com,email2@example.com,email3@example.com
```

### Filtrer par Mots-Clés

Dans le nœud **"Filtrer & Dédupliquer"**, ajoutez:

```javascript
// Après la vérification de date, ajoutez:
const motsCles = ['développeur', 'ingénieur', 'data'];
const titre = offre.titre.toLowerCase();

const contientMotCle = motsCles.some(mot => titre.includes(mot));
if (!contientMotCle) {
  continue; // Ignorer si ne contient aucun mot-clé
}
```

### Envoyer vers une Base de Données

Ajoutez un nœud **"Postgres"**, **"MySQL"**, ou **"Airtable"** après le nœud "Mettre à Jour Mémoire" pour sauvegarder toutes les offres.

---

## 📊 Monitoring et Logs

### Vérifier les Exécutions

1. Dans n8n, cliquez sur **"Executions"** (menu gauche)
2. Vous verrez l'historique de toutes les exécutions
3. Cliquez sur une exécution pour voir le détail

### Logs Console

Les nœuds Code incluent des `console.log()` pour le debugging:

```javascript
console.log(`Offres trouvées: ${items.length}`);
console.log(`Nouvelles offres: ${newOffers.length}`);
```

Ces logs apparaissent dans:
- L'onglet **"Browser Console"** (F12) si vous testez manuellement
- Les **logs du serveur n8n** si exécution automatique

---

## 🔐 Sécurité et Bonnes Pratiques

### Protection des Credentials

- ✅ **Ne partagez JAMAIS** le fichier JSON avec vos credentials
- ✅ **Utilisez OAuth2** plutôt que mot de passe en clair
- ✅ **Limitez les permissions** du compte Gmail (seulement envoi)

### Respect du Site Web

- ✅ **Respectez le robots.txt** du site
- ✅ **Ne surchargez pas** le serveur (1 requête/jour est raisonnable)
- ✅ **Contactez l'AEJ** si vous utilisez commercialement
- ✅ **Ajoutez un User-Agent** informatif (déjà inclus)

### Optimisation

- ✅ **Limitez la mémoire** (workflow garde seulement 500 dernières offres)
- ✅ **Nettoyez les anciennes exécutions** régulièrement
- ✅ **Surveillez les erreurs** via les notifications n8n

---

## 📞 Support

### Ressources

- **Documentation n8n**: https://docs.n8n.io
- **Forum n8n**: https://community.n8n.io
- **Site AEJ**: https://agenceemploijeunes.ci

### Contact Développeur

Pour toute question sur ce workflow:
- Créez une issue sur le repository GitHub
- Ou contactez le développeur

---

## 📄 Licence

Ce workflow est fourni "tel quel" sans garantie. Utilisez-le à vos propres risques.

---

**Dernière mise à jour**: 7 décembre 2025
**Version du workflow**: 1.0
**Compatibilité n8n**: 1.0+
