# XAP Scala - Reference documentation

## Table of contents

1. [Requirements](#requirements)

2. [Features] (#features)

3. [Constructor based properties] (#constructor_based_properties)

## <a name="requirements"/>Requirements

XAP integrates with scala 2.11.x, current version of scala is 2.11.6. All versions from 2.11.0 up to 2.11.6 are supported by XAP. Scala basic JARs (e.g. scala-library.jar, scala-compiler.jar) that are installed along with Scala have to be located by XAP. This can be achieved in two ways: either copy the scala JARs to the `$GS_HOME/libs/platform/scala/lib` directory or set `$SCALA_JARS` variable in `$GS_HOME/bin/setenv.sh` (or `setenv.bat`) to point to directory with mentioned scala JARs.

XAP-scala runs on JDK 1.6, 1.7 and 1.8.

## <a name="features"/>Features

XAP-scala introduces the following features:
* constructor based properties - annotations that enable defining immutable properties of space objects.
* enhanced Scala REPL - extension of Scala REPL,
* predicate based queries - more natural way of writing queries to the space,
* scripting executor - feature allowing to run Scala code,
* Scala task execution - simplified method of defining tasks and distributed tasks.

All of them will be described in more detail in the next paragraphs.

## <a name="constructor_based_properties"/>Constructor Based Properties