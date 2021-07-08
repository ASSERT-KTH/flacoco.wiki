The two main classes of the flacoco API are `Flacoco` and `FlacocoAPI`.

## [`Flacoco`](https://github.com/SpoonLabs/flacoco/blob/master/src/main/java/fr/spoonlabs/flacoco/api/Flacoco.java)

This class serves as the main entry point of flacoco. Currently, it supports two output formats:

### Default mode

The default mode returns a mapping between a string representation of a source code line (e.g. `fr/spoonlabs/FLtest1/Calculator@-@14`, where `fr.spoonlabs.FLtest1.Calculator` is the fully-qualified class name and `14` is the line number), and a [`Suspiciousness`](https://github.com/SpoonLabs/flacoco/blob/master/src/main/java/fr/spoonlabs/flacoco/api/Suspiciousness.java) object that contains all the relevant information regarding the suspiciousness of a line.

```java
Flacoco flacoco = new Flacoco();
Map<String, Suspiciousness> resultDefault = flacoco.runDefault();
```

### Spoon mode

The [Spoon](https://github.com/INRIA/spoon) mode returns the same mapping but from a [`CtStatement`](https://spoon.gforge.inria.fr/mvnsites/spoon-core/apidocs/spoon/reflect/code/CtStatement.html). More information on how source code lines are mapped to `CtStatement`s can be found under [SpoonConverter](https://github.com/SpoonLabs/flacoco/wiki/SpoonConverter).

```java
Flacoco flacoco = new Flacoco();
Map<CtStatement, Suspiciousness> resultSpoon = flacoco.runSpoon();
```

## [`FlacocoConfig`](https://github.com/SpoonLabs/flacoco/blob/master/src/main/java/fr/spoonlabs/flacoco/core/config/FlacocoConfig.java)

This class serves as the configuration manager of the flacoco API. Through it, you can set all the options that will be used during the execution of flacoco. A comprehensive list of options will be provided soon in this page.
