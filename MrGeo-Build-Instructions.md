# Setting Up Dependencies

Some of the dependencies required by MrGeo are not available in the standard Maven repositories, and some dependencies are not available in any repository. The following steps make these dependencies available to Maven when building MrGeo.

1. Add the following repositories to your maven build environment:

    The osgeo repo is used for geotools dependencies, and the cloudera repo is used for hadoop dependencies.

    ```
        <repository>
            <id>osgeo</id>
            <name>Open Source Geospatial Foundation Repository</name>
            <url>http://download.osgeo.org/webdav/geotools/</url>
        </repository>
        <repository>
            <id>cloudera</id>
            <url>https://repository.cloudera.com/artifactory/cloudera-repos/</url>
        </repository>`
    ```

1. Download cpsuite.jar from http://www.johanneslink.net/projects/cpsuite.jsp and manually install it to your local maven repository using the following command (making sure you are not in the MrGeo source directory):
    ```
    mvn install:install-file  -Dfile=path-to-cpsuite.jar -DgroupId=cpsuite -DartifactId=cpsuite -Dversion=1.2.6 -Dpackaging=jar -DlocalRepositoryPath=path-to-specific-local-repo
    ```

1. Download geotiff-jai.jar from http://sourceforge.net/projects/geotiff-jai/ and manually install it to your local repo as follows (making sure you are not in the MrGeo source directory):
    ```
     mvn install:install-file  -Dfile=path-to-geotiff-jai.jar -DgroupId=geotiff -DartifactId=geotiff-jai -Dversion=0.0 -Dpackaging=jar -DlocalRepositoryPath=path-to-specific-local-repo
    ```


The MrGeo cost distance capability relies on Apache Giraph. This functionality does not work with CDH5.x, so there is no need to build and install Giraph in that case. However, if you are using CDH4.x, do the following:

1. Download Apache Giraph version 1.0.0 source code from apache mirror (see http://www.apache.org/dyn/closer.cgi/giraph/ for available mirrors)

1. cd to the Giraph source directory and build it:

    ```
    mvn -Phadoop_cdh4.1.2 -fae -DskipTests clean install
    ```

1. And then install Giraph to your local repo:
    Note that the result of the Giraph build is that it installs giraph-core-1.0.0.jar to your local .m2 repository in the org/apache/giraph/giraph-core/1.0.0 directory. In order for the MrGeo build to work, it expects to find the JAR file with its classifier. The following command re-installs this same JAR file to your local repo with the classifier name. The same needs to be done with the Giraph core tests JAR.

    ```
    mvn -Phadoop_cdh4.1.2 -fae -DskipTests -DgroupId=org.apache.giraph -DartifactId=giraph-core -Dpackaging=jar -Dversion=1.0.0 -Dclassifier=for-hadoop-2.0.0-cdh4.1.2 -Dfile=<path to local repo>\org\apache\giraph\giraph-core\1.0.0\giraph-core-1.0.0.jar install:install-file

    mvn -Phadoop_cdh4.1.2 -fae -DskipTests -DgroupId=org.apache.giraph -DartifactId=giraph-core -Dpackaging=jar -Dversion=1.0.0 -Dclassifier=for-hadoop-2.0.0-cdh4.1.2-tests -Dfile=<path to local repo>\org\apache\giraph\giraph-core\1.0.0\giraph-core-1.0.0-tests.jar install:install-file
    ```

# Building MrGeo

There are linux-based scripts for building MrGeo, running unit tests, running integration tests, and generating Eclipse projects in the top-level MrGeo directory. There are "build", "test", "verify", and "eclipse" respectively. These scripts ultimately construct and execute a "mvn" command line based on options you specify.

Run the build script as follows from the top-level directory of MrGeo. Note that the cdh470 argument can be replaced based on the version of hadoop you run against. Available options are cdh450, cdh460, cdh470, cdh510 and cdh520. The arguments for skipping the dataprovider tests bypass the testing of the Accumulo data provider. The -jv argument tells the script to use Java 7.

    ```
    ./build cdh470 -jv 1.7 -Dskip.mrgeo.dataprovider.integration.tests=true -Dskip.mrgeo.dataprovider.tests=true
    ```

If you are using YARN, then include an additional argument to the above command, "--yarn".

At the very beginning of the output when running this script, you can see the actual "mvn" command being executed.

The "test", "verify" and "eclipse" scripts all take the same set of arguments as the "build" script. When using these scripts, they all will check for the existence of the MRGEO_BUILD_OPTIONS environment variable for obtaining the arguments to use. This enables you to run "build", "test", "verify" and "eclipse" without re-typing all of the arguments each time.

    ```
    export MRGEO_BUILD_OPTIONS="cdh470 -jv 1.7 -Dskip.mrgeo.dataprovider.integration.tests=true -Dskip.mrgeo.dataprovider.tests=true"
    ```
