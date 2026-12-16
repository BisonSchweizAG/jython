# Setup Eclipse Workspace
- set JDK 21 as default
- import existing eclipse project
- switch Text File Encoding to UTF-8
- run the `antlr-gen` (Ant) launch configuration
- Java -> Compiler -> Errors/Warnings -> Incomplete 'switch' cases on enum: Warning (instead of Error)
- (overridden by Oomph settings in a bison eclipse): Java -> Code Style -> Formatter: import `bison/formatting/Jython-like.xml`
- (overridden by Oomph settings in a bison eclipse): Java -> Editor -> Save Actions: format edited lines


# Hint how to run unit tests from within Eclipse
- add `exposed-2.7.x.jar` topmost to the run configuration of those unit tests which need initialization
- at the moment this is the full `jython-2.7.x.jar`

# Differences to upstream
- `jakarta` migration
- improvement of `string.py` for `java.lang.String` arguments
- consistent calling/overwriting of protected final superclass methods
- build with JDK 21 - source and target compatibility are `JavaVersion.VERSION_21`
- artifact name is `jython` (instead of `jython.slim`)
- add an automatic module name `org.python.jython.bison`
- newer external libraries
- remove jline import from Py.java (to allow jline being excluded from ear)
- replace `AccessControlException`
- remove `getSecurityManager()`
- PyString now can contain 8 bit Unicode characters (in both conversion directions)
- fix (or mute) some regression tests
- prevent System.exit(n) and sys.exit() from being called (the latter only in embedded mode)
- a bit different github workflows
- the ant build fails if build.xml has different versions than build.gradle
- use the latest gradle wrapper
- use a recent version of jline
- use a more modern jarjar implementation

# Pull Requests
Renovations triggered by dependabot result in a new dependabot branch with pull request.
Only changes regarding the gradle build are part of the pull request.
Changes to the corresponding Ant build have to be applied accordingly.

- local checkout of the pull request branch
- run gradle build locally with `./gradlew build`
- download the new lib versions (e.g. from mvnrepository.com) and copy locally into `extlibs` folder
- search and replace lib version references (build.xml, extlibs.xml, .classpath, tests/modjy/build.xml, gradle/wrapper/gradle-wrapper.properties, etc.) with new versions
- delete old libs from `extlibs`
- check (update) ant version in `.github/workflows/ant-regrtest.yml`
- `ant clean`
- `ant -noinput -buildfile build.xml regrtest-ci`

**When manually creating a pull request:**

Please make sure to adjust the target repository (`BisonSchweizAG/jython`) and the target branch (`2.7.bison`). Otherwise a pull request to the upstream repository (`jython/jython`) will be created.

# Running regrtest
Run either the following commands:
- `ant clean`
- `ant -noinput -buildfile build.xml regrtest-ci`

or:
- `ant clean`
- `ant`
- `./dist/bin/jython -m test.regrtest -e`
- on Windows: `dist\bin\jython.exe`

The former being executed on the github pipeline, configured with more resources enabled `network, subprocess`.

## Running a single regrtest
To execute - for example - `test_string.py`, the command line is as follows:
- `./dist/bin/jython -m test.test_string`
- on Windows: `dist\bin\jython.exe`

# Sanity Check
- `ant clean`
- `ant full-build`
- `cd dist`
- `java -jar jython-standalone.jar`
  - check the console behaviour
- `java -jar jython-installer.jar`
  - finish the installer wizard
  - `cd` to the `bin` directory of the newly created folder
  - `./jython` (or `jython.exe`)  
    - check the console behaviour

# Artifactory Configuration & Credentials
Authentication and repository endpoints can be configured using Gradle project properties (e.g. in `~/.gradle/gradle.properties` or via command-line `-P` flags):
- Credentials:
  - Gradle properties: 
    - `artifactoryUser`
    - `artifactoryPassword` (or `artifactoryToken`)
- Custom Repository URLs (optional, actually used url calculated/defaulted if not provided):
  - Gradle properties: `artifactoryUrl`, `artifactoryReleaseUrl`, `artifactorySnapshotUrl`
  - Defaults:
    - Release versions: `https://repo.bison-group.com:443/artifactory/ext-libs-local-modified/`
    - Snapshot versions: `https://repo.bison-group.com:443/artifactory/libs-snapshot-local/`

# Artifactory publishing of a SNAPSHOT
- configure Artifactory credentials via `~/.gradle/gradle.properties` (or `-P` flags)
- make sure that `-Xlint:unchecked` only spits out warnings in `PythonParser.java` (-> build.gradle)
- `./gradlew clean publishToArtifactory`
  - This automatically packages and uploads all snapshot artifacts (`.jar`, `-sources.jar`, `-javadoc.jar`, and `.pom`) with calculated snapshot timestamps directly to the snapshot repository.

# Artifactory publishing of a final version
- configure Artifactory credentials via `~/.gradle/gradle.properties` (or `-P` flags)
- make sure that `-Xlint:unchecked` only spits out warnings in `PythonParser.java`
- make sure your local copy is clean (`git status` should display `nothing to commit, working tree clean`)
- `git tag -a release/2.7.x -m "Jython version 2.7.x"`
- `git push origin release/2.7.x`
- `./gradlew clean publishToArtifactory`
  - This automatically packages and uploads all four release artifacts (`jython-2.7.x.jar`, `jython-2.7.x-sources.jar`, `jython-2.7.x-javadoc.jar`, and `jython-2.7.x.pom`) directly to Artifactory.
- prepare for the next version by increasing the `baseVersion` in `build.gradle` and by starting the next section in `releaseNotes.md`

# TODO
- replace `finalize()`
