# /vendre : Claude revend tes affaires sur Leboncoin et Vinted

Tu envoies les photos d'un objet, tu tapes `/vendre`, et Claude te donne :

- **le prix** : il cherche à combien le même objet se vend en ce moment, avec les liens
- **l'annonce** prête à copier : titre, catégorie, état, description
- **les réponses aux acheteurs** : tu colles leur message, il négocie sans jamais descendre sous ton prix minimum
- **une alerte** si le message ressemble à une arnaque (code par SMS, RIB, coursier)

Gratuit. Ça marche avec un compte Claude gratuit. Claude ne publie rien et n'envoie rien : c'est toi qui copies.

## Installer en 1 minute

1. Télécharge **[vendre.zip](https://github.com/Ange-IA/vendre-avec-claude/raw/main/vendre.zip)** (ne le décompresse pas).
2. Sur [claude.ai](https://claude.ai), va dans **Paramètres > Capacités** et active l'exécution de code et la création de fichiers.
3. Ouvre **Plugins** dans la barre de gauche, puis **Ajouter**, et importe `vendre.zip`.
   Si tu vois **Personnaliser** à la place : **Compétences > + > Créer une compétence > Télécharger une compétence**.
4. Ouvre une nouvelle discussion, ajoute tes photos et tape `/vendre`.

Active aussi la recherche web (bouton **+** sous la zone de texte) pour avoir de vrais prix.

## Installer dans Claude Code

Colle ça dans Claude Code :

```
https://github.com/Ange-IA/vendre-avec-claude
installe ce skill
```

Ou à la main : copie le dossier `vendre` dans `~/.claude/skills/`.

## Sans rien installer

Copie le contenu de [`vendre/SKILL.md`](vendre/SKILL.md) au début d'une discussion, dans Claude ou une autre IA, puis envoie tes photos.

## Qui fait ça ?

Ange, une astuce IA par jour en français : [@alexangeia sur TikTok](https://www.tiktok.com/@alexangeia).

Licence MIT.
