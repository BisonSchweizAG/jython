# 2.7.21-SNAPSHOT

## Changes (in no particular order)

- Improve coverage of version comparisons between gradle and ant
- Switch to a new tag naming scheme `release/2.7.x`
- Use a more modern jarjar implementation


## Dependency Updates

| Artifact       | Initial Version | Current Version |
| ---------------- | --------------  | --------------- |
| ant              | 1.10.18         |                 |
| asm              | 9.11.1          |                 |
| assertj          |                 | 3.27.7          |
| bouncycastle     | 1.87            |                 |
| commons-compress | 1.28.0          |                 |
| commons-io       | 2.22.0          |                 |
| gradle           | 9.9.3           | 9.9.4           |
| guava            | 33.8.0-jre      |                 |
| icu4j            | 79.1            |                 |
| informix jdbc    | 15.0.1.4        |                 |
| jarjar           | 1.7.2           | 1.18.1          |
| jffi             | 1.4.7           |                 |
| jline            | 4.7.1           |                 |
| jnr-constants    | 0.11.4          |                 |
| jnr-ffi          | 2.3.7           |                 |
| jnr-posix        | 3.2.9           |                 |
| junit            | 6.1.3           |                 |
| netty            | 4.2.21.Final    | 4.2.22.Final    |
| ojdbc8           | 23.26.4.0.0     |                 |


# 2.7.20

## Changes (in no particular order)

- added new Gradle task to publish snapshots and releases to Artifactory


## Dependency Updates

| Artifact         | Initial Version | Current Version |
| ---------------- | --------------  | --------------- |
| ant              | 1.10.18         |                 |
| asm              | 9.11.1          |                 |
| bouncycastle     | 1.87            |                 |
| commons-compress | 1.28.0          |                 |
| commons-io       | 2.22.0          |                 |
| gradle           | 9.9.2           | 9.9.3           |
| guava            | 33.8.0-jre      |                 |
| icu4j            | 79.1            |                 |
| informix jdbc    | 15.0.1.4        |                 |
| jffi             | 1.4.7           |                 |
| jline            | 4.7.1           |                 |
| jnr-constants    | 0.11.4          |                 |
| jnr-ffi          | 2.3.7           |                 |
| jnr-posix        | 3.2.9           |                 |
| junit            | 6.1.3          |                 |
| netty            | 4.2.21.Final    |                 |
| ojdbc8           | 23.26.4.0.0     |                 |


# Release 2.7.19

## Changes (in no particular order)

- Enable more ant targets
- Enable snapshot publication
- Optionally rank matches in overloaded varargs resolution
- Implement safe default configuration for XML parser
- Initial support for JDK 25
- Update Windows launcher
- Improve backward compatibility of oversized function handling
- Reduce contention around `JyAttribute.getAttr` to improve performance
- Adapt tests to run behind a proxy
- Switch to `jakarta.servlet-api` (from `jakartaee-api`)
- Use property `stdout.encoding` in place of `sun.stdout.encoding` where available
- Enable `codespell`
- CI pipelines on latest ubuntu, mac and windows
- Include the installer in the gradle build (without publishing)
- Replace ant taskdefs in `build.gradle`
- Replace a dozen native `jffi` stub jars with a single jar (`jffi-1.4.7-native.jar`)
- Upgrade to junit 5 (Jupiter)

Contains all changes from the upstream 2.7.5 Release.


## Dependency Updates

| Artifact         | Initial Version | Current Version |
| ---------------- | --------------  | -------------- |
| ant              | 1.10.15         | 1.10.18        |
| asm              | 9.9             | 9.11.1         |
| bouncycastle     | 1.82            | 1.87           |
| commons-compress | 1.27.1          | 1.28.0         |
| commons-io       | 2.20.0          | 2.22.0         |
| gradle           | 8.14.3          | 9.9.2          |
| guava            | 33.5.0-jre      | 33.8.0-jre     |
| icu4j            | 77.1            | 79.1           |
| informix jdbc    | 15.0.0.2        | 15.0.1.4       |
| jffi             | 1.3.14          | 1.4.7          |
| jline            | 2.14.6          | 4.7.1          |
| jnr-constants    | 0.10.4          | 0.11.4         |
| jnr-ffi          | 2.2.18          | 2.3.7          |
| jnr-posix        | 3.1.21          | 3.2.9          |
| junit            | 4.13.2          | 6.1.3         |
| netty            | 4.2.7.Final     | 4.2.21.Final   |
| ojdbc8           | 23.26.0.0.0     | 23.26.4.0.0    |
