# Comprendre la mécanique des skills

Un skill **pédagogique** pour Claude : il explique, en vulgarisation et avec des
schémas, comment fonctionnent les *skills* de Claude et sa *fenêtre de contexte*
— structure d'un skill, déclenchement, chaîne de tokens, architecture du
contexte, ordres de grandeur, débordement, et hygiène du contexte.

## Compatibilité

Ce skill est conçu pour **Claude** (claude.ai, Claude Desktop, Claude Code) et
**Cowork**. Il n'est pas prévu pour d'autres assistants (ChatGPT, Gemini…) : il
peut s'y installer, mais les illustrations ne s'y affichent pas, car elles
reposent sur l'outil de rendu visuel de Claude.

## ⬇️ Télécharger le skill

1. Sur la page d'accueil de ce dépôt GitHub, cliquez sur le bouton vert **`<> Code`**.
2. Cliquez sur **`Download ZIP`**.

*(Note : Le fichier `.zip` ainsi téléchargé sert directement de package pour le skill. N'extrayez pas son contenu).*

## Contenu du dépôt

- `SKILL.md` — le tuteur (rôle, méthode, message d'accueil, carte des modules).
- `references/` — le contenu pédagogique détaillé (modules 0 à 7 + encart),
  le catalogue d'illustrations, et l'annexe installation/partage.
- `assets/` — 10 illustrations SVG autonomes.

## Installation

### Dans l'app Claude (claude.ai), Claude Desktop et Cowork
1. Téléchargez le fichier ZIP du dépôt (voir **Télécharger le skill** ci-dessus).
2. Dans Claude, allez dans **Customize** (Personnaliser) → **Skills** (Compétences) → **« + »** → **« + Create skill »** (Créer une compétence) → **« Upload a skill »** (Importer une compétence).
3. Téléversez le fichier `.zip` téléchargé.
4. Activez le skill (toggle sur **ON**).
5. **Claude Desktop :** Si vous utilisez l'application de bureau, il peut être nécessaire de **quitter complètement et relancer Claude Desktop** pour que le nouveau skill soit visible et actif.

> Prérequis : l'**exécution de code** doit être activée dans vos préférences (Settings → Capabilities).

### Dans Claude Code
```bash
git clone https://github.com/lecinquiemejour-code/mecanique-des-skills.git ~/.claude/skills/mecanique-des-skills
```

## Affichage des illustrations

Les schémas sont des fichiers SVG autonomes dans `assets/`. Le tuteur les affiche
au moment opportun via un outil de rendu visuel ; le catalogue et les
déclencheurs sont décrits dans `references/illustrations.md`.

## Sécurité

Un skill peut, en principe, faire exécuter du code par Claude. **Relisez toujours
le contenu d'un skill avant de l'activer.** Celui-ci ne contient que du Markdown
et des SVG — aucun script, aucune dépendance.

## Auteur & licence

Créé par [Jean Noël Lefebvre (L5J)](https://cv-jean-noel.netlify.app/). Distribué sous licence **GNU GPL v3.0** (voir `LICENSE`).

## À propos de l'auteur

<!-- Tableau HTML : GitHub ignore le CSS dans les README, le tableau est le seul moyen de placer la photo à côté du texte. -->
<table>
  <tr>
    <td width="170" align="center" valign="top">
      <img src="https://raw.githubusercontent.com/lecinquiemejour-code/lecinquiemejour-code/main/assets/jean-noel-lefebvre-rond.png" width="130" alt="Portrait de Jean-Noël Lefebvre"><br>
      <sub>Lyon · France</sub>
    </td>
    <td valign="top">
      <h3><a href="https://cv-jean-noel.netlify.app/">Jean-Noël Lefebvre</a></h3>
      <p><strong>Développeur &amp; formateur en IA générative</strong></p>
      <p>De l'électronique embarquée aux agents IA, mon fil conducteur reste le même : comprendre un besoin, concevoir un outil utile et rendre la technologie accessible.</p>
      <p>Mon parcours associe plus de 35 ans de R&amp;D, d'innovation et de transmission. Aujourd'hui, j'exerce en freelance sous le nom <strong>Le Cinquième Jour</strong>, avec deux activités : je développe des solutions agentiques (agents, RAG…), et je forme à l'IA générative et au développement assisté par IA.</p>
      <p><code>Électronique &amp; logiciel embarqué</code> <code>Agents IA &amp; RAG</code> <code>Formation &amp; pédagogie</code></p>
      <p><a href="https://cv-jean-noel.netlify.app/"><strong>Découvrir mon CV interactif</strong></a> &nbsp;·&nbsp; <a href="https://www.linkedin.com/in/jnlootsidebox/">Me retrouver sur LinkedIn</a></p>
    </td>
  </tr>
</table>
