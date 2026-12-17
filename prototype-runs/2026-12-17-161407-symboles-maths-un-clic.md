# OUI (tour 1 sur 3)

## Demande

Les symboles de maths à un clic pendant que j'écris

J'enseigne les maths et j'écris des formules sur mon tableau Excalidraw, en direct, devant ma classe.

Le problème : les symboles dont j'ai besoin en permanence ne sont pas sur mon clavier : ε, δ, λ, σ, √, ∞, ≥, ∑. Aujourd'hui je les dessine à la main, ou je les copie-colle depuis une autre page en plein cours.

Ce dont j'ai besoin : ces symboles à un clic pendant que j'écris, pour pouvoir écrire une ligne comme « ∑ x ≥ √2 » sans m'arrêter.

<details open>
<summary><strong>Tour 1 : OUI</strong></summary>

<details>
<summary>🟦 🔧 <strong>Prototype builder</strong> : Construit : oui</summary>

Construit : oui

**Ce que vous pouvez faire maintenant :** dès que vous écrivez un texte sur le tableau, une barre de symboles s'affiche en haut au centre, sous la barre d'outils : ε δ λ σ √ ∞ ≥ ≤ ∑ ≠ π ±. Un clic sur un symbole l'insère à l'endroit du curseur, et vous continuez à taper sans vous arrêter. Vous pouvez donc écrire « ∑ x ≥ √2 » d'une traite. La barre disparaît quand vous quittez le texte. J'ai ajouté ≤, ≠, π et ± aux huit symboles que vous avez demandés.

**Comment l'essayer :**
1. Ouvrez http://localhost:3001/. L'app tournait déjà, je ne l'ai pas relancée, et Vite a pris le changement tout seul.
2. Prenez l'outil Texte (touche T) et cliquez sur le tableau, ou double-cliquez sur un texte existant.
3. Tapez « x » au clavier, puis cliquez sur ∑, ≥ ou √ dans la barre en haut : le symbole arrive au curseur et vous pouvez continuer à taper.
4. Cliquez en dehors du texte : il est validé et la barre disparaît.

**Fichier modifié :**
- /home/user/fork-excalidraw/packages/excalidraw/wysiwyg/textWysiwyg.tsx : il n'y a que des ajouts (+63 lignes). La barre est créée en même temps que l'éditeur de texte et supprimée avec lui. Un clic sur un bouton laisse le curseur dans le texte et insère le symbole comme s'il avait été tapé.

**Vérifications :** `pnpm test:typecheck` passe. La page répond 200 avec le titre « Excalidraw Whiteboard », et Vite sert le fichier avec le changement dedans. Je ne l'ai pas essayé dans un navigateur.

</details>

<details>
<summary>🟩 👩‍🏫 <strong>Persona tester</strong> : OUI</summary>

OUI
Mon travail : pendant que j'écris une formule en direct, je veux mettre ∑, ≥, √, ε ou δ là où se trouve mon curseur, sans aller chercher le symbole ailleurs et sans perdre ma classe.
Quand j'écris du texte, la barre de symboles s'affiche en haut du tableau. Je n'ai ouvert aucun menu ni aucun panneau. J'ai écrit « ∑ x ≥ √2 » d'un trait : un clic sur le symbole, je continue au clavier. Ça marche aussi pour « ε > 0, δ » avec le mode Zen activé (Alt+Z), et quand je reprends un texte existant, le symbole arrive bien au curseur. Je clique à côté ou j'appuie sur Échap : le texte est validé et la barre disparaît.
Vidéo : /home/user/fork-excalidraw/.playwright-mcp/videos/page@4db097145b86d03a2c95a5598faa28d5.webm

<video src="../.playwright-mcp/videos/page@4db097145b86d03a2c95a5598faa28d5.webm" controls width="640"><a href="../.playwright-mcp/videos/page@4db097145b86d03a2c95a5598faa28d5.webm">Vidéo du test</a></video>

[Vidéo du test](../.playwright-mcp/videos/page@4db097145b86d03a2c95a5598faa28d5.webm)

</details>

</details>
