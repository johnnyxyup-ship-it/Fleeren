# Fleeren

Fleeren is configured as a Java 17 Maven project that builds a JAR.

## Project layout

Put Java source files under:

```
src/main/java/
```

Put resources under:

```
src/main/resources/
```

## Build locally

Install JDK 17 and Maven, then run:

```bash
mvn clean package
```

The JAR will be created at:

```
target/fleeren-1.0.0.jar
```

## Build on GitHub

Every push to `main` and every pull request runs the GitHub Actions build. The generated JAR is uploaded as a workflow artifact named **fleeren-jar**.

To download it, open the repository's **Actions** tab, select a successful **Build JAR** run, and download the artifact.

## Executable JAR

This configuration creates a standard JAR. To make it launchable with `java -jar`, add your application's main class and configure its fully qualified class name in the Maven JAR plugin manifest.
