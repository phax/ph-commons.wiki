A special JAXB helper project. It supports both the JDK included JAXB as well as an external JAXB that is used via a separate Maven artefact.

## Maven usage
Add the following to your pom.xml to use this artifact:

```xml
<dependency>
  <groupId>com.helger.commons</groupId>
  <artifactId>ph-jaxb</artifactId>
  <version>x.y.z</version>
</dependency>
```

Note: the Maven groupId changed in v10 from `com.helger` to `com.helger.commons`

## Contents

  * `com.helger.jaxb` - JAXB context cache, abstract reader, writer and validator interfaces.
  * `com.helger.jaxb.builder` - Abstract builder for JAXB based readers, writers and validators. 
  * `com.helger.jaxb.utils` - abstract JAXB marshaller for easy reading and writing from and to different sources and targets.
  * `com.helger.jaxb.validation` - validation event handler (factories) for JAXB marshalling/unmarshalling.
