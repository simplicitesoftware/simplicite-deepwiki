# Docx4j changement de librairie?

**URL:** https://community.simplicite.io/t/13780

## Question
### Request description

*Bonjour,*

Est ce qu'il y a eu un changement de librairie docx4j entre la version 6.3.22 et la version 6.3.23.

Lors de la génération d'un document, nous rencontrons maintenant l'erreur suivante :

```
Cannot invoke "com.openhtmltopdf.css.parser.PropertyValue.getCssText()" because "pageBreakAfter" is null
    java.lang.NullPointerException: Cannot invoke "com.openhtmltopdf.css.parser.PropertyValue.getCssText()" because "pageBreakAfter" is null
     at org.docx4j.convert.in.xhtml.XHTMLImporterImpl.addPageBreakBefore(XHTMLImporterImpl.java:1671)
     at org.docx4j.convert.in.xhtml.XHTMLImporterImpl.traverseBlockBox(XHTMLImporterImpl.java:1550)
     at org.docx4j.convert.in.xhtml.XHTMLImporterImpl.traverse(XHTMLImporterImpl.java:1004)
     at org.docx4j.convert.in.xhtml.XHTMLImporterImpl.traverse(XHTMLImporterImpl.java:995)
     at org.docx4j.convert.in.xhtml.XHTMLImporterImpl.convert(XHTMLImporterImpl.java:796)
```

Nous n'avons pas fait de modification dans notre code entre ces deux versions.

### Technical information

[details="Instance /health"]
```text
[Platform]
Status=OK
Version=6.3.23
Variant=full
BuiltOn=2026-11-30 12:58
Git=6.3/ad7bc2c5c97ab8623da4123546d3d1eb90f8b817
Encoding=UTF-8
EndpointIP=127.0.0.1
EndpointURL=https://XXXXXXXX.simplicite.io:20253
TimeZone=Europe/Paris
SystemDate=2026-12-11 15:13:58
```

[/details]

[details]

[/details]

## Answer
_No answer provided._
