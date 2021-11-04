# Getting Started

Welcome to the **flacoco** wiki!

flacoco is a fault localization tool for Java based on [Jacoco](https://github.com/jacoco/jacoco) and [test-runner](https://github.com/STAMP-project/test-runner) that aims at encompassing several fault localization techniques.

## Installation

flacoco's releases are available on Maven Central:
```xml
<dependency>
  <groupId>com.github.spoonlabs</groupId>
  <artifactId>flacoco</artifactId>
  <version>1.0.0</version>
</dependency>
```

flacoco's snapshots are deployed on par with `master` on Sonatype:
```xml
<repositories>
  <repository>
    <id>sonatype</id>
    <url>https://oss.sonatype.org/content/repositories/snapshots</url>
    <snapshots />
  </repository>
</repositories>

<dependency>
  <groupId>com.github.spoonlabs</groupId>
  <artifactId>flacoco</artifactId>
  <version>1.0.1-SNAPSHOT</version>
</dependency>
```


## Usage

flacoco can currently be used through the API or the command line interface.

### Usage through the API

The following example illustrates a common usage of the flacoco API, where we run flacoco on a test project using spectrum-based fault localization with the Ochiai formula. As a result, we obtain a mapping between suspicious lines and suspiciousness scores.

Example usage:
```java
FlacocoConfig config = new FlacocoConfig();
config.setProjectPath("./examples/exampleFL1/FLtest1");
config.setClasspath(classpath);
config.setFamily(FlacocoConfig.FaultLocalizationFamily.SPECTRUM_BASED);
config.setSpectrumFormula(SpectrumFormula.OCHIAI);

Flacoco flacoco = new Flacoco(config);

FlacocoResult result = flacoco.run();

Set<TestMethod> failingTests = result.getFailingTests();
Map<Location, Suspiciousness> mapping = result.getDefaultSuspiciousnessMap();
```

Full reference can be found under [API](https://github.com/SpoonLabs/flacoco/wiki/API).

### Usage through the CLI

Currently, there are two ways of using the flacoco cli. The following examples illustrate the aforementioned example. Note that we omitted the family and spectrum formula options since they are the default.

```bash
java -cp 'target/flacoco-1.0.0-jar-with-dependencies.jar' fr.spoonlabs.flacoco.cli.FlacocoMain --projectpath examples/exampleFL1/FLtest1/
```
```bash
java -jar target/flacoco-1.0.0-jar-with-dependencies.jar --projectpath examples/exampleFL1/FLtest1/
```

Full reference can be found under [CLI](https://github.com/SpoonLabs/flacoco/wiki/CLI).