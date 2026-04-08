JAXB type adapters for Java date/time types. Use these in JAXB bindings files to map `xs:date`, `xs:dateTime` and `xs:time` to `java.time` types instead of `XMLGregorianCalendar`.

Available adapters:
* `AdapterLocalDate` / `AdapterLocalDateTime` / `AdapterLocalTime`
* `AdapterOffsetDateTime` / `AdapterOffsetTime` / `AdapterOffsetDate`
* `AdapterZonedDateTime` / `AdapterDuration`
* `AdapterXMLOffsetDate` / `AdapterXMLOffsetDateTime` / `AdapterXMLOffsetTime`

## Maven usage

Add the following to your pom.xml to use this artifact:

```xml
<dependency>
  <groupId>com.helger.commons</groupId>
  <artifactId>ph-jaxb-adapter</artifactId>
  <version>x.y.z</version>
</dependency>
```

Note: the Maven groupId changed in v10 from `com.helger` to `com.helger.commons`
