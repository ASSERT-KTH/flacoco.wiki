The two main classes of the flacoco API are [`Flacoco`](https://github.com/SpoonLabs/flacoco/blob/master/src/main/java/fr/spoonlabs/flacoco/api/Flacoco.java) and [`FlacocoConfig`](https://github.com/SpoonLabs/flacoco/blob/master/src/main/java/fr/spoonlabs/flacoco/core/config/FlacocoConfig.java).

## [`Flacoco`](https://github.com/SpoonLabs/flacoco/blob/master/src/main/java/fr/spoonlabs/flacoco/api/Flacoco.java)

This class serves as the main entry point of flacoco. It takes as a single parameter a [`FlacocoConfig`](https://github.com/SpoonLabs/flacoco/blob/master/src/main/java/fr/spoonlabs/flacoco/core/config/FlacocoConfig.java) object, which contains all the information flacoco requires, and is executable through the method `run()` which returns a [`FlacocoResult`](https://github.com/SpoonLabs/flacoco/blob/master/src/main/java/fr/spoonlabs/flacoco/api/result/FlacocoResult.java) containing the execution results.

### Default mode

By default, the returned [`FlacocoResult`](https://github.com/SpoonLabs/flacoco/blob/master/src/main/java/fr/spoonlabs/flacoco/api/result/FlacocoResult.java) will be populated with a mapping between [`Location`](https://github.com/SpoonLabs/flacoco/blob/master/src/main/java/fr/spoonlabs/flacoco/api/result/Location.java) keys and [`Suspiciousness`](https://github.com/SpoonLabs/flacoco/blob/master/src/main/java/fr/spoonlabs/flacoco/api/result/Suspiciousness.java) values, as well as a set of failing [`TestMethod`](https://github.com/SpoonLabs/flacoco/blob/master/src/main/java/fr/spoonlabs/flacoco/core/test/method/TestMethod.java)s. 

The mapping implementation relies on a [`LinkedHashMap`](https://docs.oracle.com/javase/8/docs/api/java/util/LinkedHashMap.html), meaning iteration over it is predictable and follows the defined descending order according to suspiciousness.

These default results are obtainable through `getDefaultSuspiciousnessMap()` and `getFailingTests()` respectively.


```java
FlacocoConfig config = new FlacocoConfig();
// set config options

Flacoco flacoco = new Flacoco(flacocoConfig);
FlacocoResult result = flacoco.run();

Map<Location, CtStatement> mapping = result.getLocationStatementMap();
Set<TestMethod> failingTestMethods = result.getFailingTests();
```

### [Spoon](https://github.com/INRIA/spoon) mode

If the option `computeSpoonResults` is set in the config, the returned `FlacocoResult` will also be populated with a mapping between [`CtStatement`](https://spoon.gforge.inria.fr/mvnsites/spoon-core/apidocs/spoon/reflect/code/CtStatement.html) key and [`Suspiciousness`](https://github.com/SpoonLabs/flacoco/blob/master/src/main/java/fr/spoonlabs/flacoco/api/result/Suspiciousness.java) values.

The mapping implementation relies on a [`LinkedHashMap`](https://docs.oracle.com/javase/8/docs/api/java/util/LinkedHashMap.html), meaning iteration over it is predictable and follows the defined descending order according to suspiciousness.

More information on how source code locations are mapped to `CtStatement`s can be found under [SpoonConverter](https://github.com/SpoonLabs/flacoco/wiki/SpoonConverter).

```java
FlacocoConfig config = new FlacocoConfig();
config.setComputeSpoonResults(true);
// set config options

Flacoco flacoco = new Flacoco(flacocoConfig);
FlacocoResult result = flacoco.run();

Map<CtStatement, Suspiciousness> mappingSpoon = result.getSpoonSuspiciousnessMap();
```

## [`FlacocoConfig`](https://github.com/SpoonLabs/flacoco/blob/master/src/main/java/fr/spoonlabs/flacoco/core/config/FlacocoConfig.java)

This class serves as the configuration manager of flacoco. 

Through it, you can set all the options that will be used during the execution of flacoco. A comprehensive list of options will be provided soon in this page. In the meanwhile, the automatically generated usage message under [`CLI`](https://github.com/SpoonLabs/flacoco/wiki/CLI) contains information about what options are available.