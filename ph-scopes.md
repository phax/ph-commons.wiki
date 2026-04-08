Scope management library providing global, request and session scopes, plus scoped singleton base classes.

Highlights:
* `ScopeManager` - central scope lifecycle management
* `GlobalScope` / `RequestScope` / `SessionScope` - scope implementations with attribute storage
* `AbstractGlobalSingleton` / `AbstractRequestSingleton` / `AbstractSessionSingleton` - base classes for scoped singletons
* `ScopeTestRule` - JUnit 4 rule for scope-aware testing

## Maven usage

Add the following to your pom.xml to use this artifact:

```xml
<dependency>
  <groupId>com.helger.commons</groupId>
  <artifactId>ph-scopes</artifactId>
  <version>x.y.z</version>
</dependency>
```

Note: the Maven groupId changed in v10 from `com.helger` to `com.helger.commons`
