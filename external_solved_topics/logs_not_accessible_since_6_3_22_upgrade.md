# Logs not accessible since 6.3.22 upgrade

**URL:** https://community.simplicite.io/t/13649

## Question
### **Request description**

Since upgrading to 6.3.22, logs are no longer accessible on both our prod and dev instances. This message is displayed:

> This feature is not available when the platform is not in development mode

Is this a new restriction? How can we re-enable log access for administrators?

**Steps to reproduce**

1. Log in as administrator on a 6.3.22 instance
2. Open the logs
3. The message above is displayed

### Technical information

[details="Instance /health"]
```text
---paste the content of your-instance.com/health--
[Platform]
Status=OK
Version=6.3.22
Encoding=UTF-8
TimeZone=Europe/Paris
SystemDate=2026-11-23 14:24:46

[Application]
ApplicationVersion=1.0.0
ContextPath=
ContextURL=https://simplicite.siparex.com
ActiveSessions=14
LastLoginDate=2026-11-23 14:18:27

[Server]
ServerActiveSessions=53
ServerSessionTimeout=30
CronStarted=true

[JavaVM]
HeapFree=314403
HeapSize=748276
HeapMaxSize=2027264
TotalFreeSize=1593391

[Cache]
ObjectCache=635
ObjectCacheMax=10000
ObjectCacheRatio=6
ProcessCache=5
ProcessCacheMax=10000
ProcessCacheRatio=0
APIGrantCache=0
APIGrantCacheMax=1000
APIGrantRatio=0

[Healthcheck]
Date=2026-11-23 14:24:46
ElapsedTime=5
```

[/details]

[details="Simplicité logs"]
```text
---paste the content of the **relevant** server-side logs---
Not accessible from the UI (see issue above)
```

[/details]

[details="Browser logs"]
```text
---paste content of the **relevant** browser-side logs---
Failed to load resource: the server responded with a status of 403 ()
```

[/details]

[details="Other relevant information"]
*----E.g. type of deployment, browser vendor and version, etc.----*

Issue appeared right after the 6.3.22 upgrade. Same behavior on prod and dev.

[/details]

## Answer
_No answer provided._
