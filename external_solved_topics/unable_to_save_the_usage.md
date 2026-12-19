# Unable to save the usage

**URL:** https://community.simplicite.io/t/13675

## Question
### Request description

On remarque une erreur sur une de nos instances en 6.3.22

```
Evénement: Unable to save the usage of Group:73
    com.simplicite.util.exceptions.ValidateException: {"code":"ERR_REQUIRED","field":"obu_write","level":"ERROR","text":"Accès en écriture"}
     at com.simplicite.util.BusinessObject.validate(BusinessObject.java:1499)
```

A quoi cette erreur fait référence ?

### Technical information

[details="Instance /health"]
```text
[Platform]
Status=OK
Version=6.3.22
Variant=full
BuiltOn=2026-11-19 18:44
Git=6.3/9d31adb86c256ed0a695194597ad0d7a032238ab
Encoding=UTF-8
EndpointIP=127.0.0.1
EndpointURL=https://XXXXXXXX.simplicite.io:20273
TimeZone=Europe/Paris
SystemDate=2026-11-26 10:19:56

[Application]
ApplicationVersion=1.0.0
ContextPath=
ContextURL=https://AAAAAAAA.XXXXXXXX.simplicite.io
ActiveSessions=4
TotalUsers=14
EnabledUsers=10
LastLoginDate=2026-11-26 10:19:21

[Server]
ServerInfo=Apache Tomcat/9.0.124
ServerType=WEB
ServerDevMode=true
ServerCompiler=true
ServerActiveSessions=4
ServerSessionTimeout=30
CronStarted=true

[OS]
Name=Linux
Architecture=amd64
Version=5.14.0-741.27.1.el9_9.x86_64
SystemEncoding=UTF-8

[Disk]
DiskFree=42522
DiskUsable=42522
DiskTotal=101109

[JavaVM]
Version=21.0.13.1
Vendor=Red Hat, Inc.
VMName=OpenJDK 64-Bit Server VM
VMVersion=21.0.13.1+2-LTS
ScriptEngine=rhino
ScriptEngineVersion=Rhino 1.7.13 2020 09 02
HeapFree=141441
HeapSize=524288
HeapMaxSize=524288
TotalFreeSize=141441

[Cache]
ObjectCache=1078
ObjectCacheMax=10000
ObjectCacheRatio=10
ProcessCache=17
ProcessCacheMax=10000
ProcessCacheRatio=0
APIGrantCache=0
APIGrantCacheMax=1000
APIGrantRatio=0

[Database]
Vendor=3
VendorName=postgresql
ProductName=PostgreSQL
ProductVersion=13.23
DriverName=PostgreSQL JDBC Driver
DriverVersion=42.7.14
DBDate=2026-11-26 10:19:56
DBDateOffset=0
DBPatchLevel=6;P03;fec579ebe2980af97f23d54b7a021e65;22
UsingBLOBs=true

[Healthcheck]
Date=2026-11-26 10:19:56
ElapsedTime=6

```

[/details]

[details="Simplicité logs"]
```text
2026-11-26 09:14:28,548|SIMPLICITE|WARN||https://partenor2.simplicite.io:20273||WARN|designer|com.simplicite.util.ObjectUsage|use||Evénement: Unable to save the usage of Group:73
com.simplicite.util.exceptions.ValidateException: {"code":"ERR_REQUIRED","field":"obu_write","level":"ERROR","text":"Accès en écriture"}
	at com.simplicite.util.BusinessObject.validate(BusinessObject.java:1499)
	at com.simplicite.util.BusinessObject.validateAndSave(BusinessObject.java:1637)
	at com.simplicite.util.BusinessObject.validateAndSave(BusinessObject.java:1619)
	at com.simplicite.util.ObjectUsage.use(ObjectUsage.java:170)
	at com.simplicite.util.ObjectUsage.keepAlive(ObjectUsage.java:341)
	at com.simplicite.webapp.tools.JSONServletTool.applicationService(JSONServletTool.java:124)
	at com.simplicite.webapp.servlets.AbstractJSONServlet.process(AbstractJSONServlet.java:158)
	at com.simplicite.webapp.servlets.AbstractJSONServlet.service(AbstractJSONServlet.java:129)
	at javax.servlet.http.HttpServlet.service(HttpServlet.java:651)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:201)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:146)
	at org.apache.tomcat.websocket.server.WsFilter.doFilter(WsFilter.java:57)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:170)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:146)
	at com.simplicite.webapp.filters.RewriteFilter.doFilter(RewriteFilter.java:72)
	at com.simplicite.webapp.filters.AbstractFilter.doFilter(AbstractFilter.java:49)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:170)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:146)
	at com.simplicite.webapp.filters.HTTPHeadersFilter.doFilter(HTTPHeadersFilter.java:39)
	at com.simplicite.webapp.filters.AbstractFilter.doFilter(AbstractFilter.java:49)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:170)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:146)
	at com.simplicite.webapp.filters.AuthMethodFilter.doFilter(AuthMethodFilter.java:221)
	at com.simplicite.webapp.filters.AbstractFilter.doFilter(AbstractFilter.java:49)
	at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:170)
	at org.apache.catalina.core.ApplicationFilterChain.doFilter(ApplicationFilterChain.java:146)
	at org.apache.catalina.core.StandardWrapperValve.invoke(StandardWrapperValve.java:153)
	at org.apache.catalina.core.StandardContextValve.invoke(StandardContextValve.java:88)
	at org.apache.catalina.authenticator.AuthenticatorBase.invoke(AuthenticatorBase.java:542)
	at org.apache.catalina.valves.ErrorReportValve.invoke(ErrorReportValve.java:86)
	at org.apache.catalina.valves.RemoteIpValve.invoke(RemoteIpValve.java:820)
	at org.apache.catalina.core.StandardHostValve.invoke(StandardHostValve.java:129)
	at org.apache.catalina.valves.ErrorReportValve.invoke(ErrorReportValve.java:86)
	at org.apache.catalina.valves.RemoteIpValve.invoke(RemoteIpValve.java:820)
	at org.apache.catalina.valves.AbstractAccessLogValve.invoke(AbstractAccessLogValve.java:764)
	at org.apache.catalina.core.StandardEngineValve.invoke(StandardEngineValve.java:71)
	at org.apache.catalina.connector.CoyoteAdapter.service(CoyoteAdapter.java:351)
	at org.apache.coyote.http11.Http11Processor.service(Http11Processor.java:414)
	at org.apache.coyote.AbstractProcessorLight.process(AbstractProcessorLight.java:71)
	at org.apache.coyote.AbstractProtocol$ConnectionHandler.process(AbstractProtocol.java:1358)
	at org.apache.tomcat.util.net.NioEndpoint$SocketProcessor.doRun(NioEndpoint.java:2256)
	at org.apache.tomcat.util.net.SocketProcessorBase.run(SocketProcessorBase.java:74)
	at org.apache.tomcat.util.threads.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1022)
	at org.apache.tomcat.util.threads.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:492)
	at org.apache.tomcat.util.threads.TaskThread$WrappingRunnable.run(TaskThread.java:80)
	at java.base/java.lang.Thread.run(Thread.java:1583)
```

[/details]

[details]

[/details]

## Answer
_No answer provided._
