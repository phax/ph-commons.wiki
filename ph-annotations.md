Custom Java annotations used throughout the ph-* projects for nullness, thread safety, code style and documentation purposes.

Key annotations include:
* Thread safety: `@ThreadSafe`, `@NotThreadSafe`, `@Immutable` (runtime retention since v12.9.5), `@GuardedBy`
* Code style: `@PresentForCodeCoverage`, `@VisibleForTesting`, `@UsedViaReflection`, `@OverrideOnDemand`
* Return types: `@ReturnsMutableCopy`, `@ReturnsMutableObject`, `@ReturnsImmutableObject`
* Constraints: `@Nonempty`, `@Nonnegative`
* Lifecycle: `@Since`, `@Until`, `@WorkInProgress`, `@DevelopersNote`

## Maven usage

Add the following to your pom.xml to use this artifact:

```xml
<dependency>
  <groupId>com.helger.commons</groupId>
  <artifactId>ph-annotations</artifactId>
  <version>x.y.z</version>
</dependency>
```
