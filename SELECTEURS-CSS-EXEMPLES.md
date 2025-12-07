# 🎨 Guide des Sélecteurs CSS - AEJ Job Scraper

## 📘 Introduction

Ce document vous guide pour identifier et configurer les **sélecteurs CSS** qui permettent d'extraire les données des offres d'emploi.

---

## 🔍 Méthode Rapide (5 minutes)

### Étape 1: Ouvrir les DevTools

1. Allez sur https://agenceemploijeunes.ci/site/offres-emplois
2. **Appuyez sur F12** (ou Clic droit → Inspecter)
3. Cliquez sur l'icône **"Sélectionner un élément"** (flèche en haut à gauche)

### Étape 2: Identifier une Offre

1. **Cliquez sur une offre d'emploi** sur la page
2. Le HTML correspondant s'affiche dans les DevTools
3. Cherchez le **conteneur parent** (souvent une `<div>` avec une classe comme `job-card`, `offre`, `card`, etc.)

### Étape 3: Noter les Classes

Pour chaque élément, notez la **classe CSS** ou le **chemin CSS**:

| Élément | Comment le Trouver |
|---------|-------------------|
| **Titre** | Balise `<h3>`, `<h4>`, ou `<a>` contenant le titre du poste |
| **Lien** | Balise `<a>` avec attribut `href` pointant vers les détails |
| **Description** | Paragraphe `<p>` ou `<div>` avec le texte descriptif |
| **Date Publication** | Texte contenant "Publié", "Date de publication", ou une date |
| **Date Limite** | Texte contenant "Date limite", "Deadline", "Expire le", etc. |

---

## 📝 Exemples de Structures HTML Typiques

### Structure Type 1: Bootstrap Cards

```html
<div class="col-md-6">
  <div class="card job-card">
    <div class="card-body">
      <h3 class="card-title">
        <a href="/offre/123">Développeur Full Stack</a>
      </h3>
      <p class="card-text">
        Nous recherchons un développeur expérimenté...
      </p>
      <div class="card-meta">
        <span class="text-muted">Publié le: 05/12/2024</span>
        <span class="badge badge-warning">Date limite: 31/12/2024</span>
      </div>
    </div>
  </div>
</div>
```

**Sélecteurs pour cette structure:**

```css
Titre:          .job-card .card-title a, .card-title
Lien:           .job-card .card-title a
Description:    .job-card .card-text
Date Pub:       .card-meta .text-muted
Date Limite:    .card-meta .badge
```

---

### Structure Type 2: Divs avec Classes Personnalisées

```html
<div class="offre-item">
  <h4 class="offre-titre">
    <a href="/emploi/456">Chef de Projet Digital</a>
  </h4>
  <div class="offre-description">
    Le candidat idéal aura au moins 3 ans d'expérience...
  </div>
  <div class="offre-meta">
    <div class="date-publication">05 décembre 2024</div>
    <div class="date-limite">Candidatures jusqu'au 20 décembre 2024</div>
  </div>
</div>
```

**Sélecteurs pour cette structure:**

```css
Titre:          .offre-titre a, .offre-titre
Lien:           .offre-item a, .offre-titre a
Description:    .offre-description
Date Pub:       .date-publication
Date Limite:    .date-limite
```

---

### Structure Type 3: Liste d'Articles

```html
<article class="job-listing">
  <header>
    <h2 class="job-title">
      <a href="/jobs/789">Ingénieur DevOps</a>
    </h2>
  </header>
  <section class="job-content">
    <p class="job-summary">
      Rejoignez notre équipe pour moderniser notre infrastructure...
    </p>
  </section>
  <footer class="job-footer">
    <time class="published" datetime="2024-12-05">5 décembre 2024</time>
    <time class="deadline" datetime="2024-12-25">Date limite: 25 déc. 2024</time>
  </footer>
</article>
```

**Sélecteurs pour cette structure:**

```css
Titre:          .job-listing .job-title a, .job-title
Lien:           .job-listing a
Description:    .job-summary, .job-content p
Date Pub:       .job-footer .published, time.published
Date Limite:    .job-footer .deadline, time.deadline
```

---

## 🛠️ Configuration dans n8n

### Localiser le Nœud HTML Extract

1. Ouvrez le workflow dans n8n
2. Cliquez sur le nœud **"Extraire Offres HTML"**
3. Dans le panneau de droite, trouvez **"Extraction Values"**

### Configuration pour Chaque Champ

#### 1. Titre

```javascript
Key: titre
CSS Selector: .job-card .card-title, .offre-titre, .job-title h2, h3.title
Return Value: text
```

**💡 Conseil**: Utilisez plusieurs sélecteurs séparés par des virgules (fallback)

#### 2. Lien

```javascript
Key: lien
CSS Selector: .job-card a, .offre-item a, article.job a
Return Value: attribute
Attribute: href
```

**⚠️ Important**:
- `Return Value` doit être **"attribute"**
- `Attribute` doit être **"href"**

#### 3. Date de Publication

```javascript
Key: datePublication
CSS Selector: .date-pub, .published, .meta .date, time.published
Return Value: text
```

**💡 Formats acceptés**:
- `05/12/2024`
- `5 décembre 2024`
- `2024-12-05`
- `Publié le: 05/12/2024`

#### 4. Description

```javascript
Key: description
CSS Selector: .job-description, .card-text, .offre-desc, .job-summary p
Return Value: text
```

**💡 Conseil**: Ciblez le paragraphe le plus proche du titre

#### 5. Date Limite

```javascript
Key: dateLimite
CSS Selector: .deadline, .date-limite, .expiry-date, time.deadline, .badge-warning
Return Value: text
```

**💡 Formats acceptés**:
- `31/12/2024`
- `31 décembre 2024`
- `Date limite: 31/12/2024`
- `Candidatures jusqu'au 31 décembre 2024`

---

## 🧪 Tester les Sélecteurs dans le Navigateur

### Console JavaScript (Recommandé)

Ouvrez la **Console DevTools** (F12 → Console) et testez:

```javascript
// Test 1: Trouver toutes les cartes d'offres
document.querySelectorAll('.job-card')
// ✅ Si ça retourne des éléments, le sélecteur fonctionne

// Test 2: Extraire tous les titres
document.querySelectorAll('.job-card .card-title')
Array.from(document.querySelectorAll('.job-card .card-title')).map(el => el.textContent.trim())

// Test 3: Extraire tous les liens
document.querySelectorAll('.job-card a[href]')
Array.from(document.querySelectorAll('.job-card a')).map(el => el.href)

// Test 4: Extraire les descriptions
document.querySelectorAll('.job-card .card-text')
Array.from(document.querySelectorAll('.card-text')).map(el => el.textContent.trim())
```

### Test Visuel avec CSS

Ajoutez temporairement du CSS dans la console pour **surligner** les éléments:

```javascript
// Surligner tous les titres en jaune
document.querySelectorAll('.job-title').forEach(el => {
  el.style.backgroundColor = 'yellow';
});

// Surligner tous les liens en vert
document.querySelectorAll('.job-card a').forEach(el => {
  el.style.border = '2px solid green';
});
```

---

## 🎯 Stratégies de Sélection

### ✅ Bonne Stratégie (Recommandé)

```css
/* Spécifique mais pas fragile */
.job-card .card-title
.offre-item h3
article.job .title
```

**Avantages**:
- Assez spécifique pour éviter les faux positifs
- Pas trop dépendant de la structure profonde
- Facile à maintenir

### ⚠️ Stratégie Risquée (Éviter)

```css
/* Trop générique */
h3
a
div p

/* Trop spécifique (fragile) */
body > div.container > div.row > div.col-md-6 > div.card > div.card-body > h3
```

**Problèmes**:
- Trop générique = capture des éléments non désirés
- Trop spécifique = casse si la structure change légèrement

### 🌟 Stratégie Idéale (Fallback Multiples)

```css
/* Essaie plusieurs sélecteurs jusqu'à ce qu'un fonctionne */
.job-card .card-title, .offre-titre, h3.title, .job-listing h2
```

**Avantages**:
- Robuste aux changements
- Fonctionne même si le site change légèrement
- Recommandé pour les sites qui évoluent

---

## 🔧 Cas Particuliers

### Cas 1: Contenu Chargé en JavaScript

**Symptôme**: Le sélecteur fonctionne dans le navigateur mais pas dans n8n

**Cause**: Le site charge les offres via JavaScript (AJAX/React/Vue)

**Solution**:

```javascript
// Le nœud HTTP Request ne voit que le HTML initial
// Options:

1. Utiliser un navigateur headless (Puppeteer/Playwright)
2. Trouver l'API JSON utilisée par le site (Network Tab)
3. Utiliser le nœud "HTTP Request with Browser" si disponible
```

**Comment détecter**:
1. DevTools → Network Tab
2. Rafraîchir la page
3. Chercher des requêtes vers `/api/offres` ou similaire
4. Si vous trouvez une API JSON, utilisez-la directement !

### Cas 2: Pagination

**Symptôme**: Seulement les 10 premières offres sont extraites

**Solution**:

```javascript
// Ajouter une boucle pour parcourir les pages

// Dans le nœud Code, avant l'extraction:
const pages = [1, 2, 3]; // Ou détectez dynamiquement
const allOffers = [];

for (const page of pages) {
  const response = await httpRequest({
    url: `https://agenceemploijeunes.ci/site/offres-emplois?page=${page}`
  });
  // Extraire les offres de cette page
  // allOffers.push(...offres)
}
```

### Cas 3: Dates en Format Inhabituel

**Symptôme**: Les dates ne sont pas parsées correctement

**Solution**: Adapter la fonction `parseDate()` dans le nœud "Filtrer & Dédupliquer"

```javascript
function parseDate(dateStr) {
  if (!dateStr) return null;

  dateStr = dateStr.trim().toLowerCase();

  // Enlever les mots inutiles
  dateStr = dateStr
    .replace(/date limite:?/i, '')
    .replace(/expire le:?/i, '')
    .replace(/jusqu'au:?/i, '')
    .trim();

  // Formats personnalisés
  if (dateStr.includes('janvier')) {
    // Logique spécifique
  }

  // Fallback: tentative de parsing standard
  const date = new Date(dateStr);
  return isNaN(date) ? null : date;
}
```

---

## 📋 Checklist de Validation

Avant de finaliser vos sélecteurs:

- [ ] **Testé dans la console du navigateur** (toutes les offres sont capturées)
- [ ] **Au moins 2 sélecteurs de fallback** pour chaque champ
- [ ] **Aucun sélecteur trop générique** (comme `div`, `a`, `p`)
- [ ] **Test avec plusieurs pages** du site (vérifier la cohérence)
- [ ] **Extrait au moins 5+ offres** lors du test dans n8n
- [ ] **Les dates sont correctement parsées** (pas de `null`)
- [ ] **Les liens sont absolus** (commencent par `http`)

---

## 🆘 Débogage Avancé

### Afficher le HTML Brut

Ajoutez un nœud Code temporaire après "Récupérer Page Offres":

```javascript
const html = $input.first().json.body;

// Sauvegarder dans un fichier pour analyse
console.log(html);

// Ou chercher une structure spécifique
const match = html.match(/<div class="([^"]*job[^"]*)">/gi);
console.log('Classes contenant "job":', match);

return $input.all();
```

### Compter les Éléments Extraits

Après le nœud "HTML Extract":

```javascript
const items = $input.all();
console.log(`Total d'éléments extraits: ${items.length}`);

items.forEach((item, index) => {
  console.log(`Offre ${index + 1}:`, JSON.stringify(item.json, null, 2));
});

return items;
```

---

## 🎓 Ressources Supplémentaires

### Apprendre les Sélecteurs CSS

- **MDN Web Docs**: https://developer.mozilla.org/fr/docs/Web/CSS/CSS_Selectors
- **CSS Diner** (jeu interactif): https://flukeout.github.io
- **W3Schools CSS Selector**: https://www.w3schools.com/cssref/css_selectors.php

### Outils en Ligne

- **CSS Selector Tester**: https://try.jsoup.org
- **Selector Gadget** (Extension Chrome): https://selectorgadget.com
- **DevTools Selector Playground** (intégré au navigateur)

### Communauté n8n

- **Forum**: https://community.n8n.io
- **Documentation HTML Extract**: https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.htmlextract/

---

## ✅ Modèle de Configuration Finale

Copiez-collez ce modèle dans n8n (nœud HTML Extract):

```json
{
  "extractionValues": {
    "values": [
      {
        "key": "titre",
        "cssSelector": ".job-card .card-title, .offre-titre, h3.title, .job-listing h2",
        "returnValue": "text"
      },
      {
        "key": "lien",
        "cssSelector": ".job-card a, .offre-item a, article.job a",
        "returnValue": "attribute",
        "attribute": "href"
      },
      {
        "key": "datePublication",
        "cssSelector": ".date-pub, .published, .card-meta .text-muted, time.published",
        "returnValue": "text"
      },
      {
        "key": "description",
        "cssSelector": ".job-description, .card-text, .offre-desc p, .job-summary",
        "returnValue": "text"
      },
      {
        "key": "dateLimite",
        "cssSelector": ".deadline, .date-limite, .expiry-date, time.deadline, .badge-warning",
        "returnValue": "text"
      }
    ]
  }
}
```

---

## 📞 Besoin d'Aide ?

Si vous bloquez sur les sélecteurs:

1. **Faites une capture d'écran** du HTML (DevTools)
2. **Copiez le HTML** d'une offre (Clic droit → Copy → Copy outerHTML)
3. **Partagez sur le forum n8n** ou créez une issue GitHub

---

**Bonne extraction ! 🚀**
