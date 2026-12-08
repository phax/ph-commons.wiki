A multi-source configuration manager, that can use system properties, environment variables, resources and application specific values to work with.
See `ConfigFactory.getDefaultConfig ()` for the starting point. By default the following configurations sources are scanned in this order:
1. System properties - priority 400
1. Environment variables - priority 300
1. if the system property `config.resource` or the environment variable `CONFIG_RESOURCE` is present, and it points to an existing classpath resource, **the first** one matching is used - priority 200 or determined by the system property `config.resource.priority` or the environment variable `CONFIG_RESOURCE_PRIORITY`. Note: the file type is determined by the extension and defaults to "properties".
1. if the system property `config.resources` (note the trailing "s") or the environment variable `CONFIG_RESOURCES` is present, and it points to an existing classpath resource, **all matching** ones are used - priority 200 or determined by the system property `config.resources.priority` (also note the trailing "s") or the environment variable `CONFIG_RESOURCES_PRIORITY`. Note: the file type is determined by the extension and defaults to "properties".
1. if the system property `config.file` or the environment variable `CONFIG_FILE` is present, and it points to an existing file, it is used - priority 200 or determined by the system property `config.file.priority` or the environment variable `CONFIG_FILE_PRIORITY`. Note: the file type is determined by the extension and defaults to "properties".
1. if the system property `config.url` or the environment variable `CONFIG_URL` is present, and it points to an existing URL, it is used - priority 200 or determined by the system property `config.url.priority` or the environment variable `CONFIG_URL_PRIORITY`. Note: the file type is determined by the extension and defaults to "properties".
1. all JSON files called `private-application.json` on classpath and file system - priority 195. **Requires `ph-config-json` module** (since v12.0.0).
1. all properties files called `private-application.properties` on classpath and file system - this is mainly to have an easy way to override settings - priority 190.
1. all JSON files called `application.json` on classpath and file system - priority 185. **Requires `ph-config-json` module** (since v12.0.0).
1. all properties files called `application.properties` on classpath and file system - priority 180.
1. all properties files called `reference.properties` on classpath and file system - priority 1.

* Note: the default configuration does NOT contain any custom configuration files. It is solely based on system properties and environment variables.
* Note: The usage of variables (as in `${xyz}`) to reference to other properties is available since v10.2.0 (see below)
* Note: The usage of variable default values (as in `${xyz:default}`) is available since v11.1.11 (See below)
* Note: The JSON configuration sources (priorities 195 and 185) are only available if the `ph-config-json` module is on the classpath. Without it, the default configuration only loads `.properties` files.

## Configuration key names

Since ph-config 12.9.2 configuration keys are checked against a strict naming rule. The same rule is used for the per-user settings of ph-oton (since 10.10.0), so that both stay consistent.

A valid configuration key
* consists of dot separated parts made of lower case ASCII letters (`a`-`z`), digits (`0`-`9`), `_` and `-`
* starts with a letter
* has no dot at the start or at the end and contains no `..`
* is at most 255 characters long (`ConfigKeyHelper.KEY_MAX_LENGTH`)

This is the regular expression `[a-z][a-z0-9_-]*(\.[a-z0-9_-]+)*` (`ConfigKeyHelper.KEY_REGEX`).

Examples of valid keys: `ui.help.extended`, `datatables.page-size`, `smp.backend`, `x_int`.
Examples of invalid keys: `UI.Help` (upper case), `0abc` (starts with a digit), `a..b`, `a.`, `a b`.

The unified form of a key is the key trimmed and lower cased with `Locale.ROOT`. A key is only valid as it is, if it is already in its unified form.

### Current behaviour: warn only

In v12.x invalid keys only lead to a warning. The behaviour is otherwise unchanged: keys are neither trimmed nor lower cased, lookups stay case sensitive and nothing is rejected.

A warning is logged
* for every key looked up via `Config`, `ConfigWithFallback`, `ConfigSubset` and `ConfigSubsetWithFallback` (`getConfiguredValue`, `containsConfiguredValue` and all methods based on them, including variables like `${name}`). For a `ConfigSubset` the key including the prefix is checked.
* for every key read from a properties file (`ConfigurationSourceProperties`) or a JSON file (`ConfigurationSourceJson`), when the file is loaded and when it is reloaded. For the `$count` keys that the JSON source creates for arrays, only the array key itself is checked.

Keys of system properties, environment variables and `ConfigurationSourceFunction` are only checked when they are looked up.

The warning is logged only once per key (for the whole JVM), so the log is not flooded. It distinguishes between keys that are only not in their unified form (e.g. `Ui.Help`) and keys that are invalid even after trimming and lower casing.

### Next major version: reject

In the next major version invalid keys will be rejected with an `IllegalArgumentException`, and lookups will be trimmed and case insensitive.
Note: two keys that only differ in case (e.g. `a.b` and `A.B`) will then collide. Use the warnings to rename such keys in time.

### Maximum value length

Since ph-config 12.9.2 configuration values may be at most 4,194,304 (4 Mi) characters long (`ConfigKeyHelper.VALUE_MAX_LENGTH`).
This is the same limit as for the ph-oton user settings, so that a configuration value can always be stored as a user setting and the other way round.
In UTF-8 such a value takes at most 12 MiB, so it fits e.g. into a DB2 `CLOB(16M)` column.

In v12.x a value that is longer only leads to a warning, once per key. The value itself is not logged. It is checked
* when it is looked up via `Config` (and all classes based on it) - before variables are replaced
* when a properties or JSON file is loaded or reloaded

In the next major version such values will be ignored with an error log.

### Reusable helper

The class `com.helger.config.ConfigKeyHelper` offers the check for other code:

```java
// Checks the key as it is - no trimming, no lower casing
boolean bValid = ConfigKeyHelper.isValidKey ("ui.help.extended");
// Trims and lower cases the key - null if the result is invalid
String sUnified = ConfigKeyHelper.getUnifiedKey ("  UI.Help.Extended ");
// Same, but throws an IllegalArgumentException if the result is invalid
String sUnified2 = ConfigKeyHelper.getUnifiedKeyOrThrow (sKey);
// Logs a warning once per key if the key is invalid; returns true if a warning was logged
ConfigKeyHelper.warnOnceOnInvalidKey (sKey, "read from my source");
// Checks the maximum value length
boolean bValidLength = ConfigKeyHelper.isValidValueLength (sValue);
// Logs a warning once per key if the value is too long; returns true if a warning was logged
ConfigKeyHelper.warnOnceOnTooLongValue (sKey, sValue, "read from my source");
```

## Environment Variables

The name of the respective environment variables are created using `EnvVarHelper.getUnifiedSysEnvName` - they are basically mapped onto the regular expression `[A-Z_]+[A-Z0-9_]*` - each unsupported character is replaced with an underscore character (`_`).

Note: Environment variables names MUST be provided all uppercase.

## Configuration Variables

Since ph-config 10.2.0 the usage of variables in configuration properties can be enabled (but was disabled by default). Since ph-config 11.0.2 the usage of variables is enabled by default. To disable usage of variables, call `setReplaceVariables (false)` on your existing `Config` project.

Variables are represents in the form `${name}` where `name` is the name variable.
During the resolution of configuration values, `${name}` is replaced with the configuration item with the key `name`.
A configuration value can contain zero, one or more variables.
Configuration values with variables can reference other configuration values that also contain variables. Cyclic references between variables (e.g. `key1` references `key2` references `key3` references `key1` again) is detected and will lead to a non-resolution of variables in that particular value. Additionally a log message is emitted.

Example:
```ini
key1: value
key2: Also a ${key1}
key3: ${key2} but more ${key1}
```

Resolving `key2` will lead to the string `Also a value`.
Resolving `key3` will lead to the string `Also a value but more value`.

Note: To represent the dollar sign (`$`) in a configuration value mask it with a backslash (`\`) as in `\$`. Also characters `{` and `}` can be masked with the backslash.

Note: In case a variable is referenced, a default value can be configured (see below for the details).
  In case a variable is referenced and not default value is provided, the handling can be customized via `setUnresolvedVariableProvider (...)` on the `Config` object. By default, unresolved variables are replaced with `unresolved-var(name)`.

### Variable default values

Starting from ph-config 11.1.11 the usage of default values in configuration variables is supported.

The general format is to use `${configurationProperty:defaultValue}`.
This may be helpful to provide default values for a development environment.
The syntax is aligned with the default value provision of Spring and Spring Boot.

Example:
```ini
key2: Example ${key1:default}
```

Resolving `key2` with the existence of `key1` with a value of `test` will lead to the value `Example test`.
Resolving `key2` without the existence of `key1` will lead to the value `Example default`.

It is possible to provide multiple nested variables for resolution as in the following example:

```ini
key2: Example ${key1:${key3:default}}
```

First the property `key1` is resolved. If it is not found, `key3` is resolved and only if this one is not found either, the value `default` is returned.

## Profile-specific properties

Since ph-config 12.1.5, Spring-like profile-specific configuration files are supported via `ConfigFactory.addProfilePropertiesSources (...)`. For each profile name, the file `application-<profile>.properties` is searched on the classpath and file system.

Profile-specific properties use priority 185, which means they override `application.properties` (priority 180) but not `private-application.properties` (priority 190).

Example usage:
```java
MultiConfigurationValueProvider aMCSVP = ConfigFactory.createDefaultValueProvider ();
ConfigFactory.addProfilePropertiesSources (aMCSVP, "dev", "prod");
IConfig aConfig = Config.create (aMCSVP);
```

Note: Profile sources are NOT included in `ConfigFactory.getDefaultConfig ()` - they must be added explicitly.

## Fallback / deprecated key migration

Since ph-config 10.2.0, `ConfigWithFallback` supports resolving configuration values from a primary key with fallback to one or more alternative (old/deprecated) keys. When a fallback key is used, a deprecation warning is logged by default.

Example usage:
```java
ConfigWithFallback aConfig = new ConfigWithFallback (ConfigFactory.createDefaultValueProvider ());
// Try "new.key" first, then "old.key", then "legacy.key"
String sValue = aConfig.getAsStringOrFallback ("new.key", "old.key", "legacy.key");
```

Fallback methods are available for `String`, `char[]`, `BigDecimal`, `int`, and `long` types.

The deprecation notification can be customized:
```java
aConfig.setOutdatedNotifier ((sOld, sNew) -> LOGGER.warn ("Please rename '" + sOld + "' to '" + sNew + "'"));
```

## Duration values

Since ph-config 12.2.5, configuration values can be parsed directly into a `java.time.Duration` via two default methods on `IConfig`:

```java
@Nullable Duration getAsConfigDuration (@Nullable String sKey);
@Nullable Duration getAsConfigDuration (@Nullable String sKey, @Nullable Consumer<String> aParseErrorHdl);
```

The optional `aParseErrorHdl` is invoked once with a descriptive message if the configured value is present but cannot be parsed (so it can e.g. be logged). It is **not** invoked when the key is missing or the value is blank — those cases simply return `null`. Variable replacement is applied before parsing.

Example:
```java
IConfig aConfig = ConfigFactory.getDefaultConfig ();
Duration aTimeout = aConfig.getAsConfigDuration ("http.timeout",
                                                 sErr -> LOGGER.warn ("Invalid http.timeout: " + sErr));
```

### Format

The string format is:
* One or more `[sign]<number><unit>` segments, summed together.
* Each segment may carry an optional sign (`+` or `-`) that applies only to that segment.
* Whitespace between segments, between sign and number, and between number and unit is permitted but not required.
* Unit suffixes are matched case-insensitively.
* The same unit may appear more than once (the values are added with their respective signs).
* Decimal values are **not** accepted — write `1h 30m` instead of `1.5h`.
* The input is capped at `ConfigDurationParser.MAX_VALUE_LENGTH` (100) characters. Longer inputs are rejected without further processing — the cap is in place to bound the parser's work and to mitigate denial-of-service / overflow attacks via overly long configuration values. A legitimate duration string covering every supported unit at the maximum `long` magnitude fits comfortably below the limit.

Supported units:

| Suffix | Meaning |
|--------|---------|
| `ns`   | nanoseconds |
| `us`   | microseconds |
| `ms`   | milliseconds |
| `s`    | seconds |
| `m`    | minutes |
| `h`    | hours |
| `d`    | days |

Examples:

| Input            | Result |
|------------------|--------|
| `5ms`            | 5 milliseconds |
| `2d5m23ms`       | 2 days + 5 minutes + 23 milliseconds |
| `3d 4h 22m 5s`   | 3 days + 4 hours + 22 minutes + 5 seconds |
| `5h -10m`        | 5 hours − 10 minutes (= 4h 50m) |
| `-5m -10s`       | minus (5 minutes + 10 seconds) |

### Reusable parser

The underlying parser, `com.helger.config.value.parser.ConfigDurationParser`, is also exposed as a static utility for use outside of `IConfig`:

```java
Duration aDur = ConfigDurationParser.parseDuration ("3d 4h");
Duration aDur2 = ConfigDurationParser.parseDuration (sValue,
                                                     sErr -> LOGGER.warn ("Bad duration: " + sErr));
```

A `null` or blank input returns `null` without invoking the error handler. Any other parse failure invokes the error handler (if non-`null`) with a descriptive message and also returns `null` — the parser never throws.

## Byte size values

Since ph-config 12.9.1, configuration values can be parsed directly into a number of bytes (as `Long`) via two default methods on `IConfig`:

```java
@Nullable Long getAsConfigByteSize (@Nullable String sKey);
@Nullable Long getAsConfigByteSize (@Nullable String sKey, @Nullable Consumer<String> aParseErrorHdl);
```

The error handler and variable replacement behave exactly as for the duration values above.

Example:
```java
IConfig aConfig = ConfigFactory.getDefaultConfig ();
Long aMaxSize = aConfig.getAsConfigByteSize ("upload.maxsize",
                                             sErr -> LOGGER.warn ("Invalid upload.maxsize: " + sErr));
```

### Format

The string format is:
* One or more `[+]<number><unit>` segments, summed together.
* Each segment may carry an optional plus sign (`+`). Negative values are not supported, so a minus sign (`-`) is rejected.
* Whitespace between segments, between sign and number, and between number and unit is permitted but not required.
* Unit suffixes are matched **case-sensitively**: an upper case `B` means bytes, a lower case `b` means bits.
* The number may contain a decimal part (`1.5GB`). At least one digit is required on each side of the decimal point.
* A value consisting of a single number without a unit (`1024`) is interpreted as bytes. Within a value with more than one segment, every segment needs a unit.
* The same unit may appear more than once (the values are added).
* The sum of all segments is calculated exactly and is then rounded down to whole bytes. It must fit into a `long`.
* The input is capped at `ConfigByteSizeParser.MAX_VALUE_LENGTH` (100) characters. Longer inputs are rejected without further processing.

Supported units:

| Suffix | Meaning | Bytes |
|--------|---------|-------|
| `B` | byte | 1 |
| `kB`, `MB`, `GB`, `TB`, `PB` | kilobyte, megabyte, gigabyte, terabyte, petabyte (decimal, SI); `KB` is an alias for `kB` | 10^3, 10^6, 10^9, 10^12, 10^15 |
| `KiB`, `MiB`, `GiB`, `TiB`, `PiB` | kibibyte, mebibyte, gibibyte, tebibyte, pebibyte (binary, IEC) | 2^10, 2^20, 2^30, 2^40, 2^50 |
| `b` | bit | 1/8 |
| `kb`, `Mb`, `Gb`, `Tb`, `Pb` | kilobit, megabit, gigabit, terabit, petabit (decimal, SI) | 10^3/8, 10^6/8, 10^9/8, 10^12/8, 10^15/8 |
| `Kib`, `Mib`, `Gib`, `Tib`, `Pib` | kibibit, mebibit, gibibit, tebibit, pebibit (binary, IEC) | 2^10/8, 2^20/8, 2^30/8, 2^40/8, 2^50/8 |

Any other spelling (e.g. `Kb`, `mb`, `gb`, `MIB`) is rejected.

Examples:

| Input         | Result |
|---------------|--------|
| `1024`        | 1,024 bytes |
| `512MB`       | 512,000,000 bytes |
| `512MiB`      | 536,870,912 bytes |
| `1.5GiB`      | 1,610,612,736 bytes |
| `1GiB 512MiB` | 1,610,612,736 bytes |
| `100Mb`       | 12,500,000 bytes |
| `1GB + 1B`    | 1,000,000,001 bytes |

### Reusable parser

The underlying parser, `com.helger.config.value.parser.ConfigByteSizeParser`, is also exposed as a static utility for use outside of `IConfig`:

```java
Long aSize = ConfigByteSizeParser.parseByteSize ("1GiB 512MiB");
Long aSize2 = ConfigByteSizeParser.parseByteSize (sValue,
                                                  sErr -> LOGGER.warn ("Bad byte size: " + sErr));
```

A `null` or blank input returns `null` without invoking the error handler. Any other parse failure invokes the error handler (if non-`null`) with a descriptive message and also returns `null` — the parser never throws.

## Callbacks

The `Config` class supports optional callbacks for monitoring configuration access (since v9.4.5):

* `setFoundKeyConsumer (BiConsumer<String, ConfiguredValue>)` - invoked when a configuration value is successfully resolved. Parameters are the key and the resolved `ConfiguredValue`.
* `setKeyNotFoundConsumer (Consumer<String>)` - invoked when a configuration key cannot be resolved. Parameter is the requested key.

Example:
```java
Config aConfig = Config.create (ConfigFactory.createDefaultValueProvider ());
aConfig.setKeyNotFoundConsumer (sKey -> LOGGER.warn ("Missing configuration key: " + sKey));
```

## Reloading

File-based configuration sources (those implementing `IConfigurationSourceResource`) can be reloaded at runtime:
```java
IConfig aConfig = ConfigFactory.getDefaultConfig ();
ESuccess eSuccess = aConfig.reloadAllResourceBasedConfigurationValues ();
```

This reloads all resource-based sources (e.g. `application.properties`, `private-application.properties`) from disk without restarting the application.

## Custom configuration sources

### Application-defined sources

Use `ConfigurationSourceFunction` to add custom key-value sources:
```java
MultiConfigurationValueProvider aMCSVP = ConfigFactory.createDefaultValueProvider ();
aMCSVP.addConfigurationSource (new ConfigurationSourceFunction (sKey -> myLookup (sKey)));
IConfig aConfig = Config.create (aMCSVP);
```

The default priority for application sources is 100 (`EConfigSourceType.APPLICATION`).

### SPI for custom file formats

Additional file formats (beyond `.properties`) can be registered via the SPI interface `IConfigurationSourceResourceTypeRegistrarSPI`. Implementations are discovered via Java's `ServiceLoader`.

Example: The `ph-config-json` module uses this mechanism to register `.json` support.

To register a custom file type:
1. Implement `IConfigurationSourceResourceTypeRegistrarSPI`
2. Register the file extension with a factory function in the provided `ConfigurationSourceResourceTypeRegistry`
3. Add the SPI declaration in `META-INF/services/com.helger.config.source.resource.type.IConfigurationSourceResourceTypeRegistrarSPI`

## Properties format

The Properties configuration file is ready according to the default Java [`Properties`](https://docs.oracle.com/javase/8/docs/api/java/util/Properties.html#load-java.io.Reader-) format.

Note: the `#` can be used to provide comments, but only if it is on the beginning of the line. In the form `x=y # really` the value of `x` is `y # really`!

Note: multiline values are possible when the first line ends with a backslash (`\`)

Note: Properties files must be encoded in UTF-8

## JSON format

**Requires the `ph-config-json` module** (since v12.0.0).

The JSON configuration file must be a single large object so it must start with "{" and end with "}".
The JSON syntax is a bit relaxed and allows for unquoted names (as in `key: "value"`) but other than that it is regular JSON.

Note: JSON files must be encoded in UTF-8

## Configuration property resolution

Each configuration property is trying to be resolved in all configured sources.
Each configured source is iterated in descending priority.
In the default setup stated above system properties would be searched first,
  then environment variables and then the optionally available configuration files.

## Maven usage

Add the following to your pom.xml to use this artifact:

```xml
<dependency>
  <groupId>com.helger.commons</groupId>
  <artifactId>ph-config</artifactId>
  <version>x.y.z</version>
</dependency>
```

For JSON configuration file support, also add:

```xml
<dependency>
  <groupId>com.helger.commons</groupId>
  <artifactId>ph-config-json</artifactId>
  <version>x.y.z</version>
</dependency>
```

Note: the Maven groupId changed in v10 from `com.helger` to `com.helger.commons`
