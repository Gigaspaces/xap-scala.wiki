# XAP scala - Reference documentation

## Table of contents

1. [Requirements](#requirements)

2. [Configuration](#configuration)

## <a name="requirements"/>Requirements

XAP integrates with scala 2.11.x, current version of scala is 2.11.6. All versions from 2.11.0 up to 2.11.6 are supported by XAP. Scala basic JARs (e.g. scala-library.jar, scala-compiler.jar) that are installed along with Scala have to be located by XAP. This can be achieved in two ways: either copy the scala JARs to the `$GS_HOME/libs/platform/scala/lib` directory or set `$SCALA_JARS` variable in `$GS_HOME/bin/setenv.sh` (or `setenv.bat`) to point to directory with mentioned scala JARs.

XAP-scala runs on JDK 1.6, 1.7 and 1.8.

## <a name="configuration"/>Configuration

