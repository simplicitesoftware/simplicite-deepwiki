# Recommandation pour comparer le contenu textuel entre deux versions

**URL:** https://community.simplicite.io/t/13647

## Question
### Request description

Bonjour,

Dans notre application, un objet `LbcContent` porte le même document sous plusieurs formats : PDF, DOCX et Markdown.

Nous avons un cas d’usage où nous voulons comparer une version en cours avec la version précédente, afin de montrer à l’utilisateur ce qui a changé. Nous avons pensé au Markdown, car c’est un format texte qui se prête à une comparaison lisible. Nous avons repéré `Tool.unifiedDiff` pour produire une diff et `MarkdownTool` pour convertir du Markdown en HTML.

Pour le moment, notre prototype affiche uniquement les lignes modifiées (`+` / `−`) et leur contexte, il ne montre pas le texte complet des deux versions.

Quelle approche recommandez-vous pour ce cas d’usage ? Existe-t-il un mécanisme Simplicité standard permettant d’afficher les différences tout en donnant accès au contenu complet des versions ? Le Markdown est-il un bon format de comparaison, ou conseillez-vous une autre méthode ou un autre format ? (docx et pdf disponible)

Merci pour vos conseils.

### Steps to reproduce



### Technical information

[details="Instance /health"]
```text
---paste the content of your-instance.com/health---
```
[/details]

[details="Simplicité logs"]
```text
---paste the content of the **relevant** server-side logs---
```
[/details]

[details="Browser logs"]
```text
---paste content of the **relevant** browser-side logs---
```
[/details]

[details="Other relevant information"]
*----E.g. type of deployment, browser vendor and version, etc.----*
[/details]

## Answer
_No answer provided._
