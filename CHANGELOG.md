# BNV Journal de Trading — historique des versions

## Version 2026.2.4 — 2 décembre 2026

- Rangement : le calcul du capital (capital + dépôts − retraits, capital opérationnel) existe maintenant en un seul endroit au lieu de 6 copies. Aucun changement visible.

## Version 2026.2.3 — 2 décembre 2026

- « En savoir plus » : nouvelle partie « Comment sont faits les calculs » (capital opérationnel, R1, PR2 en deux journées, R réalisé, taux de réussite, limites) et numéro de version.
- Aide « Comment exporter » : mentionne la Sauvegarde complète (trades, notes, réglages) en plus du CSV.

## Version 2026.2.2 — 2 décembre 2026

- Réglages : une valeur hors limites (ex. Phase 1 au-dessus de 99 %, capital négatif) ou incohérente (limite du jour au-dessus de celle de la semaine, semaine au-dessus du mois) est refusée avec un message clair ; la valeur précédente est remise.

## Version 2026.2.1 — 2 décembre 2026

- Capital par défaut identique partout (10 000 $ si le champ Capital est vide) pour le R réalisé des anciens trades.
- Calcul interne des phases : nombre impair de trades réparti comme à l'écran (9 → 5 + 4), sans changement visible.

## Version 2026.2 — 2 décembre 2026

### Fiabilité
- Chaque enregistrement est d'abord gardé sur l'appareil, puis envoyé en ligne. En cas de coupure Internet, il est renvoyé automatiquement (indicateur « en attente d'envoi » en bas à droite, alerte si on ferme la page avant l'envoi).
- Deux onglets ou deux appareils ouverts : la liste des trades se met à jour toute seule quand l'autre la modifie (plus d'écrasement).

### Sécurité
- Les textes saisis (actif, signal, titre de note, prix…) s'affichent toujours comme du texte, jamais comme du code.

### Paramètres de Risque 2 (PR2) en deux journées
- Jour 1 = Phase 1, Jour 2 = Phase 2, puis le cycle recommence. Seuls les jours avec au moins un trade clôturé comptent (hors Backtest).
- LP2 « Pertes Max » et « Trades max » = budget du cycle de 2 jours.
- Le cycle Jour 1 / Jour 2 est géré automatiquement, sans ligne en plus à l'écran (affichage sobre).
- Jauge « Perte journalière », limites et R1 utilisent la limite du jour en cours.
- Nombre impair de trades : le Jour 1 reçoit la moitié arrondie au-dessus (ex. 9 → 5 + 4).
- R réalisé des anciens trades sans risque enregistré : même règle que partout (profil actif).

## Version 2026.1.1 — 2 décembre 2026

- Journal neutre, pour tout utilisateur : aucun courtier pré-rempli (champ « Courtier » vide au départ, chacun saisit le sien).
- Calculateur de position : la liste des symboles CFD ne cite plus de courtier ; le calculateur reste Futures et CFD.

## Version 2026.1 — 21 novembre 2026 (version définitive 2026)

### Calculs (vérifiés à la main sur des trades d'essai et sur les 100 trades d'exemple)
- Espérance = P&L total ÷ nombre de trades (un trade à 0 $ compte 0).
- Drawdown et séries gagnantes / perdantes dans l'ordre réel des clôtures.
- R1 du profil actif partout : PR1 (capital opérationnel × risque %) ou PR2 (phase 1 puis phase 2 selon les pertes du jour).
- Les trades de Backtest ne consomment plus les limites de perte du compte.
- Taux de réussite = gagnants ÷ (gagnants + perdants) : les trades à 0 $ sont exclus, sur tous les écrans.
- Jours comptés à la date de clôture partout (Dashboard, mois, année, jours, semaines, liste).
- Consistance du mois = 100 % − (meilleur jour gagnant ÷ profit total du mois).
- Durée de détention au-delà d'un an affichée en années et mois.

### Dashboard et Calculateur
- Sélecteur « Compte affiché » : Réel + Démo (par défaut), Réel, Démo, Backtest, Tous.
- Calculateur de position toujours synchronisé avec le Dashboard (capital, profil LP1 / LP2, risque %) ; saisies manuelles conservées.
- Correctif : une erreur quand le mois en cours n'a aucun trade bloquait le Calculateur et la Mesure du processus.

### Page d'accueil
- Vraie page d'accueil : barre du haut, présentation, chiffres, fonctionnalités, gestion du risque, étapes, pied de page avec avertissement sur les risques.
- Image de fond animée (graphique de bougies, globe, bandeau des marchés), dessinée pour BNV.
- « Connexion » et « Créer un compte » seulement en haut à droite ; chacun ouvre sa propre fenêtre, toujours entièrement visible.
- Bouton pour afficher / masquer le mot de passe.
- Icône d'onglet, description et aperçu de partage (réseaux sociaux, moteurs de recherche).
