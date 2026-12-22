# Alerte de Mention : surcharge du contenu par objet

**URL:** https://community.simplicite.io/t/12974

## Question
**Request description**

Bonjour,

Nous avons un besoin précis autour des notifications de mention, auquel le standard (module Social) répond déjà en grande partie. Les mentions passent par l’alerte **`SocialPostMention`**, à laquelle on ne peut associer qu’**un seul contenu, commun à tous les objets** : c’est précisément ce point qui motive nos questions ci-dessous. Nous utilisons cette alerte avec un objet *Contenu* (`MailContent`) et les placeholders `[AUTHOR]`, `[OBJECT]`, `[MESSAGE]`, `[DIRECTURL]`.

Nous sommes sur Simplicité **6.3**. Nos trois questions :

**1. Lier une alerte et son contenu à un objet**
Aujourd’hui la mention est globale à tous les objets via `SocialPostMention`. Est-il possible de **lier une alerte de mention et son contenu à un objet précis** ?

**2. Surcharger la notification par objet**
Peut-on **surcharger le contenu (et le sujet) de la notification de mention objet par objet** ? Est-ce prévu nativement (config) mais non documenté ? ou bien envisageable par la suite ?

**3. Contenu dynamique lié au record**
Peut-on injecter dans le contenu une valeur **dynamique issue du record source** (équivalent `getFieldValue` ou expression type `[record.champ]`) ? Si oui, quelle syntaxe ?

Enfin, existe-t-il une **documentation listant l’ensemble des mots-clés / placeholders / expressions** utilisables dans les contenus de notification ? Nous cherchons la liste exhaustive.

Un grand merci d’avance pour votre aide !

Bien cordialement,

**Technical information**

[details="Instance /health"]
```
---[Platform]
Status=OK
Version=6.3.9
Encoding=UTF-8
TimeZone=Europe/Paris
SystemDate=2026-08-21 16:15:54

[Application]
ApplicationVersion=1.0.0
ContextPath=
ContextURL=https://ldm-app.ext.gke2.dev.gcp.renault.com
ActiveSessions=0
LastLoginDate=2026-08-21 11:56:31

[Server]
ServerActiveSessions=1
ServerSessionTimeout=30
CronStarted=true

[JavaVM]
HeapFree=201548
HeapSize=321536
HeapMaxSize=1656832
TotalFreeSize=1536844

[Cache]
ObjectCache=39
ObjectCacheMax=10000
ObjectCacheRatio=0
ProcessCache=0
ProcessCacheMax=10000
ProcessCacheRatio=0
APIGrantCache=0
APIGrantCacheMax=1000
APIGrantRatio=0

[Healthcheck]
Date=2026-08-21 16:15:54
ElapsedTime=8
---

```

[/details]

## Answer
_No answer provided._
