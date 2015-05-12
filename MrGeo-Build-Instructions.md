# Building MrGeo

Before attempting to build MrGeo, please be sure you have set up its dependencies as described in [[Dependencies|MrGeo-Build-Dependencies]].

MrGeo uses Maven as its build system.  The Maven POMs are fairly complex and need many different arguments.  To make building simpler, there is a build script, `scripts/mvn-build`, to make development easier.

Here is the result of `scripts/mvn-build --help`:

```
Usage: scripts/mvn-build [module] [build type] [phase] <args>
-----------------------------
module:
  all          - all modules
  core         - mrgeo-core
  vector       - mrgeo-core/mrgeo-vector
  mapalgebra   - mrgeo-core/mrgeo-vector/mrgeo-mapalgebra
  cmd          - mrgeo-core/mrgeo-vector/mrgeo-cmd
  dataprovider - mrgeo-core/mrgeo-dataprovider
  pig          - mrgeo-core/mrgeo-vector/mrgeo-pig
  services     - mrgeo-core/mrgeo-vector/mrgeo-pig/mrgeo-legion/mrgeo-services
build type:
  apache    - apache hadoop
  apache204 - Apache hadoop, version 0.20.204.0
  apache103 - Apache hadoop, version 1.0.3
  apache104 - Apache hadoop, version 1.0.4
  apache112 - Apache hadoop, version 1.1.2
  apache220 - Apache hadoop, version 2.2.0
  apache230 - Apache hadoop, version 2.3.0
  apache240 - Apache hadoop, version 2.4.0
  apache241 - Apache hadoop, version 2.4.1
  apache250 - Apache hadoop, version 2.5.0
  apache251 - Apache hadoop, version 2.5.1
  apache252 - Apache hadoop, version 2.5.2
  apache260 - Apache hadoop, version 2.6.0
  cdh3u1    - Cloudera hadoop 3 update 1
  cdh3u4    - Cloudera hadoop 3 update 4
  cdh3u5    - Cloudera hadoop 3 update 5
  cdh3u6    - Cloudera hadoop 3 update 6
  cdh450    - Cloudera hadoop 4.5.0
  cdh460    - Cloudera hadoop 4.6.0
  cdh470    - Cloudera hadoop 4.7.0
  cdh510    - Cloudera hadoop 5.1.0
  cdh513    - Cloudera hadoop 5.1.3
  cdh520    - Cloudera hadoop 5.2.0
  cdh521    - Cloudera hadoop 5.2.1
  cdh530    - Cloudera hadoop 5.3.0
  cdh531    - Cloudera hadoop 5.3.1
  cdh532    - Cloudera hadoop 5.3.2
  cdh533    - Cloudera hadoop 5.3.3
  cdh540    - Cloudera hadoop 5.4.0
  mapr      - mapr hadoop
phase:
  build     - build a deployable version
  test      - build, then run unit tests
  verify    - run integration tests
  deploy    - build and deploy
  clean     - clean the build
  version   - change the version within all poms
  eclipse   - build eclipse files for the project
args:
  -c  --conf <path>         - location of hadoop conf files (/usr/local/hadoop/conf)
  -f  --failfast            - fail fast tests (immediately stop on test failure)
  -j  --javadocs            - include javadocs of dependencies (if available)
  -jv  --javaversion <version>   - java version to use (1.7)
  -p  --profile             - turn on leak detection profiling
  -s  --source              - include source jars of dependencies (if available)
  -v  --version <version>   - hadoop version to use (0.20.2)
  -y  --yarn                - use hadoop YARN (for hadoop 2+, instead of mr1)
  -sh --shade               - generate the shaded (jar with dependencies) jars
  -g  --geowave             - build the GeoWave data provider

  all other args will be passed to maven directly
```

_**NOTE:**  The Hadoop versions supported expands all the time.  Run with the `--help` option to see the complete, up-to-date versions_

_**NOTE:** The `mvn-build` script prints the  Maven command it is executing so you can reference what is actually happening in the build system._

Of course, even running that script can be a pain, so there are convenience scripts at the top-level for building MrGeo, running unit tests, running integration tests, generating Eclipse projects, etc. in the top-level MrGeo directory. There are "build", "test", "verify", and "eclipse" respectively.

Run the build script as follows from the top-level directory of MrGeo. Note that the cdh470 argument can be replaced based on the version of hadoop you run against. Available options are cdh450, cdh460, cdh470, cdh510 and cdh520. The arguments for skipping the dataprovider tests bypass the testing of the Accumulo data provider. The -jv argument tells the script to use Java 7.

    ./build cdh470

If you are using YARN, then include an additional argument to the above command, "--yarn".

The "test", "verify" and "eclipse" scripts all take the same set of arguments as the "build" script.

For even more convenience, the `mvn-build` script checks for the existence of a `MRGEO_BUILD_OPTIONS` environment variable for obtaining the arguments to use. This enables running the scripts without re-typing all of the arguments each time.

    export MRGEO_BUILD_OPTIONS="cdh470 -jv 1.7 -Dskip.mrgeo.dataprovider.integration.tests=true -Dskip.mrgeo.dataprovider.tests=true"


##build

`build` builds the specified MrGeo modules (defaults to `all`).  This command only builds, no tests are run.

####examples

`build apache220`

Builds for Apache Hadoop 2.2.0, uses defaults for all other options.  Note: uses MapReduce v1, not MapReduce v2 (YARN)

`build cdh520 --yarn`

Builds for Cloudera Hadoop 5.2.0, using YARN.

`build apache220 --yarn --jv 1.7 --shade`

Builds for Apache Hadoop 2.2.0, using YARN, forcing Java 7, and creating shaded (jar with dependencies) jars as well

##clean

`clean` removes all existing build artifacts

#### examples

`clean`

Removes all build artifacts

##deploy
`deploy` runs the Maven deploy phase, which build and deploys MrGeo to a Maven Repository.  This can be used to release MrGeo into internal artifactory repositories

#### examples

##eclipse

`eclipse` generated the necessary .project and .classpath files for eclipse

#### examples

##integration

`integration` builds and runs the MrGeo integration tests

##rebuild

`rebuild` combines the `clean` and `build` commands

##release

`release` does what?

##shade

##test

`test` builds and runs unit tests only

##verify

`verify` builds and runs unit and integration tests

##version
