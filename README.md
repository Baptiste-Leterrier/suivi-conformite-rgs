# RGS Tracker

Suivi de conformité exhaustif aux exigences RGS (Référentiel Général de Sécurité).

## 🎯 À propos

Fichier HTML unique, autonome (110 Ko, aucune dépendance hors la police Inter via Google Fonts) couvrant **149 exigences réelles** extraites des 10 PDF RGS :
- Corps du texte
- Annexes A2/A3/A3-errata/A4/A5
- Annexes B2/B3
- Annexe C
- Guide ANSSI des mécanismes cryptographiques (annexe B1)

⚠️ **Qualité des données** : Tous les identifiants (§, chapitres, RègleXxx) sont **conformes aux PDF source**, aucun n'est inventé.

## 🚀 Accès au service

[**Ouvrir RGS Tracker**](https://baptiste-leterrier.github.io/suivi-conformite-rgs/)

Ou télécharger le fichier HTML et double-cliquer pour l'ouvrir localement.

## 📊 Navigation et vues

### Tableau de bord
- 5 KPI synthétiques
- Donut de répartition par statut
- Barres d'avancement par section
- Top 10 des exigences prioritaires

### Exigences
- Groupement par section/sous-section
- Recherche plein texte
- Filtres par statut et par section

### Journal d'audit
- Historique horodaté de chaque modification
- Valeurs avant/après pour chaque champ
- Traçabilité complète des changements

### Paramètres
- Export/import des données
- Informations sur le référentiel chargé

## 📋 Suivi par exigence

Pour chaque item, suivre :
- **Statut** : Non commencé / En cours / Conforme / Non applicable
- **Responsable** : Attribution du suivi
- **Date cible** : Échéance souhaitée
- **Preuves** : Texte libre, liens, références
- **Commentaires** : Notes additionnelles

Toute modification crée automatiquement une entrée datée dans le journal d'audit local.

## 🔐 Persistance et sécurité

### Sauvegarde locale
- Stockage automatique dans `localStorage` (clé `rgs-tracker-v1`)
- Les données ne quittent jamais votre navigateur

### Export/Import chiffré
Chiffrement AES-GCM 256 bits avec :
- Dérivation de clé PBKDF2-SHA-256 (250 000 itérations)
- Sel aléatoire 16 o
- IV aléatoire 12 o
- Via Web Crypto API native

**Le mot de passe n'est jamais stocké.** La dérivation se fait à chaque import.

Validation round-trip complète, rejet correct des mauvais mots de passe.

## 📄 Export PDF

Bouton "Exporter PDF" qui :
1. Force l'affichage complet de toutes les sections
2. Déclenche `window.print()` avec feuille de style `@media print` dédiée
3. En-tête de rapport automatique
4. Suppression de la sidebar et topbar à l'impression
5. Évitement des coupures entre sections

**À l'impression**, choisir "Enregistrer au format PDF".

## 💻 Installation et utilisation

### Rapide (aucune dépendance)
1. Double-cliquer sur le fichier HTML pour l'ouvrir dans votre navigateur
2. Aucune installation requise
3. Tout reste local sur votre poste

### Déploiement
Le fichier est hébergé sur GitHub Pages pour accès web : https://baptiste-leterrier.github.io/suivi-conformite-rgs/

## 📦 Caractéristiques techniques

- **Format** : HTML 5 autonome
- **Taille** : 110 Ko
- **Dépendances externes** : Police Inter (Google Fonts)
- **Stockage** : localStorage (navigateur)
- **Chiffrement** : Web Crypto API (AES-GCM-256)
- **Compatibilité** : Tous les navigateurs modernes
- **Données** : 100% locale, aucun serveur, aucun suivi

## 📚 Références

- [Référentiel Général de Sécurité (RGS)](https://www.ssi.gouv.fr/)
- [Guide ANSSI des mécanismes cryptographiques](https://www.anssi.gouv.fr/)

---

**RGS Tracker** © 2026 | Suivi de conformité léger et sécurisé
