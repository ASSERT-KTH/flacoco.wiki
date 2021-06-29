The two main classes of the flacoco API are `Flacoco` and `FlacocoAPI`.

## `Flacoco`

This class serves as the main entry point of flacoco. Currently, it supports two output formats:

### Default mode

The default mode returns a mapping between a string representation of a source code line (e.g. `fr/spoonlabs/FLtest1/Calculator@-@14`, where `fr.spoonlabs.FLtest1.Calculator` is the fully-qualified class name and `14` is the line number), and a suspiciousness score.

```java
Flacoco flacoco = new Flacoco();
Map<String, Double> resultDefault = flacoco.runDefault();
```

### Spoon mode

The [Spoon](https://github.com/INRIA/spoon) mode returns a mapping between a [`CtStatement`](https://spoon.gforge.inria.fr/mvnsites/spoon-core/apidocs/spoon/reflect/code/CtStatement.html). More information on how source code lines are mapped to `CtStatement`s can be found under [SpoonConverter](https://github.com/SpoonLabs/flacoco/wiki/SpoonConverter).

```java
Flacoco flacoco = new Flacoco();
Map<CtStatement, Double> resultSpoon = flacoco.runSpoon();
```