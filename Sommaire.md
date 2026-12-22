# Horizon Italiano

**Horizon Italiano** est une application web dédiée à l'apprentissage de l'italien (grammaire, conjugaison, écriture, expression orale et prononciation des voyelles/consonnes), conçue comme une application autonome (HTML/CSS/JS) pensée pour un usage fluide sur navigateur et mobile.

## Résumé du projet
- **Objectif** : proposer un parcours d'apprentissage progressif et interactif de l'italien, accompagné d'un assistant pédagogique (**Prof. Mathéo**).
- **Expérience & UI** : palette pastel inspirée du drapeau italien (vert, blanc, rouge), bascule thème sombre/clair (lune/soleil), animations de célébration et sauvegarde automatique locale.
- **Déploiement** : hébergement web léger (ex. Mimo) avec une structure simple à maintenir et à faire évoluer.

<div style="border: 2px solid #E6CFA0; background-color: rgba(230, 207, 160, 0.08); border-radius: 10px; padding: 14px 18px; margin: 12px 0;">

## Sommaire
1. [Présentation générale](#présentation-générale)
2. [Fonctionnalités clés](#fonctionnalités-clés)
3. [Architecture & technique](#architecture--technique)
4. [Design & identité visuelle](#design--identité-visuelle)
5. [État d'avancement & feuille de route](#état-davancement--feuille-de-route)

</div>

## Présentation générale
Décris ici le contexte du projet, le public visé (débutants, révisions rapides, pratique quotidienne) et ce qui le distingue d'une fiche de cours classique.

## Fonctionnalités clés
- **Assistant IA (Prof. Mathéo)** : explications, corrections et mises en pratique.
- **Fondamentaux linguistiques** : conjugaison, règles grammaticales, rédaction et phonétique.
- **Persistance locale** : conservation de la progression et des préférences directement dans le navigateur.

## Architecture & technique
- Stack : application web monopage / standalone (HTML, CSS, JavaScript).
- Stockage : sauvegarde locale côté client (pas de base de données lourde requise pour démarrer).

## Design & identité visuelle
- Thème clair/sombre avec icône lune/soleil.
- Ambiance pastel vert/blanc/rouge et retours visuels (dont effets festifs lors de jalons).

## État d'avancement & feuille de route

### Terminé
- [x] Base de l'application monopage (HTML/CSS/JS) et identité visuelle pastel (vert, blanc, rouge)
- [x] Mode sombre/clair avec bascule lune/soleil et sauvegarde automatique locale
- [x] Intégration initiale de l'assistant pédagogique (Prof. Mathéo) et animations de célébration

### En cours / Court terme
- [ ] Enrichissement des exercices de prononciation (voyelles, consonnes, paires minimales et audio)
- [ ] Amélioration des fiches de conjugaison et des tableaux d'exceptions grammaticales
- [ ] Correction des retours d'usage mobile (ergonomie, espacements, accessibilité clavier)

### Moyen terme
- [ ] Suivi détaillé des séries (streaks), objectifs quotidiens et badges de réussite
- [ ] Quiz thématiques (grammaire, compréhension écrite, traduction contextualisée)
- [ ] Mode révision ciblée sur les erreurs fréquentes enregistrées localement

### Long terme / Idées
- [ ] Export / import de la progression (sauvegarde JSON manuelle)
- [ ] Parcours structurés par niveau (A1 → B1) et dialogues interactifs
- [ ] Intégration optionnelle dans l'écosystème plus large (liens, préférences partagées)
