# Tekken Tag Rollback · Problèmes connus de la version 0.1.0-beta.1

Teste un combat hors ligne avant de [jouer en ligne](ONLINE.md). Garde l’ISO en place.
Ferme le jeu et copie le dossier `save/` en lieu sûr avant de remplacer la bêta.

## Matchs en ligne

- Chaque PC attend les commandes des deux joueurs. Un paquet en retard peut bloquer brièvement l’action.
  Le rollback reste en développement. Commence avec **Paramètres → Input delay en ligne → Auto**.
- La synchronisation entre tous les processeurs x64 reste à vérifier. Comparez la version et l’ID de compilation.
  Arrêtez la série si les écrans divergent, si une désynchronisation met fin au match ou si les résultats diffèrent.
- Il faut un lobby actif. Le classement, les tournois et les fonctions de spectateur dépendent du serveur et du jeu.
  Si la liaison directe échoue, un relais peut manquer.
- Les menus de préparation défilent automatiquement. Attends le début de la manche avant de jouer.
  Le chargement peut prendre une demi-minute ; laisse la fenêtre ouverte.
  Start et Select ne mettent pas le jeu en pause. Fermer la fenêtre en plein match compte comme un abandon.
  Les sessions en ligne utilisent une carte mémoire distincte.

## Ce qui reste à tester

En ligne, deux joueurs contrôlent chacun deux combattants. Il est impossible de jouer à quatre dans un même combat.
Unknown ne peut pas être choisi en ligne. Panda, Alex, Tetsujin, Tiger Jackson et Angel ont leur propre case,
mais partagent dans le jeu la place de Kuma, Roger, Mokujin, Eddy et Devil : ces deux-là ne peuvent pas former
une équipe.
Vérifie le premier combattant et fais entrer son partenaire. En cas d’erreur, note les quatre choix dans l’ordre,
les costumes, le terrain et ce qui est apparu à l’écran. Les parties complètes hors ligne, le déblocage
de contenu et les vidéos restent à vérifier.

Aucune configuration minimale n’a été confirmée pour des combats fluides. Si le jeu ralentit hors ligne,
essaie la résolution native dans **Paramètres**.

**16:9** étire l’image 4:3. Cette bêta n’a pas encore de vrai format large.

## En cas de problème

Avant le match suivant, utilisez **Jouer hors ligne → Signaler un problème...** sur les deux PC.
Indiquez les versions, ID de compilation, processeurs, combattants, terrain, manche et dernière action observée
en précisant si l’erreur suit un changement de combattant ou une revanche.
Relisez les rapports avant de les partager. Gardez privés l’ISO, les fichiers du jeu, les copies de mémoire
et les sauvegardes. [Dépannage](TROUBLESHOOTING.md).
