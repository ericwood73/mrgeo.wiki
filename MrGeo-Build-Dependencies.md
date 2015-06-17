# Setting Up Dependencies

MrGeo uses Maven to download most dependencies from standard repositories.  There are some dependencies, however,  not available in the standard repositories, and some dependencies are not available in any repository.

The following steps make these dependencies available to Maven when building MrGeo.

1. Add the following repositories to your maven build environment.  They can be added to the system-wide settings.xml or your local settings:

    * OSGeo- used for geotools

    ```
      <repositories>
        <repository>
          <id>osgeo</id>
          <name>Open Source Geospatial Foundation Repository</name>
          <url>http://download.osgeo.org/webdav/geotools/</url>
        </repository>
      <repositories>
    ```

   * Cloudera - if using Cloudera Hadoop

    ```
    <repositories>
      <repository>
        <id>cloudera</id>
        <url>https://repository.cloudera.com/artifactory/cloudera-repos/</url>
      </repository>
    <repositories>
    ```

1. Download geotiff-jai.jar from http://sourceforge.net/projects/geotiff-jai/ and manually install it to your local repo as follows (making sure you are not in the MrGeo source directory):
    ```
     mvn install:install-file  -Dfile=<PATH-TO_GEOTIFF-JAI.JAR> -DgroupId=geotiff -DartifactId=geotiff-jai -Dversion=0.0 -Dpackaging=jar -DlocalRepositoryPath=<PATH-TO-SPECIFIC-LOCAL-REPO>
    ```


1. Install GDAL version 1.9.2 or later on your system including the Java bindings. Locate the gdal.jar file after the installation is done and add it to your local maven repo:
    ```
     mvn install:install-file  -Dfile=<PATH-TO_GDAL.JAR> -DgroupId=org.gdal -DartifactId=gdal -Dversion=<GDAL VERSION> -Dpackaging=jar -DlocalRepositoryPath=<PATH-TO-SPECIFIC-LOCAL-REPO>
    ```


1. There is also a custom Maven plugin, pomtools-maven-plugin, v. 0.1.2, the team built to make discovering jars easier.  Unpack the tar file and manually install it to your local repo as follows (making sure you are not in the MrGeo source directory):

    **Due to breaking API changes between maven 3.0.x and 3.1.x, there are two versions of this plugin.**

    If you are using Maven version 3.1.x and above, download the plugin from [our git wiki](pomtools-maven-plugin/pomtools-maven-plugin-0.1.2.tar.gz)

    ```
    mvn install:install-file  -Dfile=<PATH-to-pomtools-maven-plugin.jar> -DpomFile=<PATH-to-pom.xml> -DgroupId=org.mrgeo.plugins -DartifactId=pomtools-maven-plugin -Dversion=0.1.2 -Dpackaging=maven-plugin -DlocalRepositoryPath=<PATH-TO-SPECIFIC-LOCAL-REPO>
    ```

    If you are using Maven 3 prior to 3.1.x, download the [older version](pomtools-maven-plugin/pomtools-maven-plugin-0.1.1.tar.gz)
    ```
     mvn install:install-file  -Dfile=<PATH-to-pomtools-maven-plugin.jar> -DpomFile=<PATH-to-pom.xml> -DgroupId=org.mrgeo.plugins -DartifactId=pomtools-maven-plugin -Dversion=0.1.1 -Dpackaging=maven-plugin -DlocalRepositoryPath=<PATH-TO-SPECIFIC-LOCAL-REPO>
    ```
    You will also need to add ```-Dpomtools-maven.version=0.1.1``` to your build command

### Cloudera 5.3.x Versions

For some reason, Cloudera has left out the spark_yarn_2.10 jar from its CDH5.3.x maven repos. They _do_ exist in previous and more recent versions. To get around the problem, I had to download the spark release from Cloudera (located at http://archive.cloudera.com/cdh5/cdh/5/, specifically http://archive.cloudera.com/cdh5/cdh/5/spark-1.2.0-cdh5.3.2.tar.gz for CDH5.3.2). Unpacking the tar contains all the spark jars. Then take the spark_yarn_2.10 and load it into your local maven repo using a typical mvn install:install-file command.

See [#18](../issues/18)

### GeoWave

When building MrGeo with GeoWave data provider support included, you need to make sure the GeoWave artifacts and dependencies are available. As of this writing, GeoWave is not available in maven central, however it is expected to become available in maven central in the future.

If it is not in maven central when you build, then you will have to build and deploy GeoWave from source. Follow the build instructions at https://ngageoint.github.io/geowave/documentation.html#building-2 and install it into your local maven repository.

### Cost Distance

1. If you are building MrGeo with cost distance capability, it relies on Apache Giraph. This functionality does not work with Apache Hadoop 2.2+ or CDH5+, so there is no need to build and install Giraph in that case. However, if you are using an earlier version of Hadoop, do the following:

  1. Download Apache Giraph version 1.0.0 source code from apache mirror (see http://www.apache.org/dyn/closer.cgi/giraph/ for available mirrors)

  1. cd to the Giraph source directory and build it:

    ```
    mvn -Phadoop_cdh4.1.2 -fae -DskipTests clean install
    ```

  1. And then install Giraph to your local repo:
    Note that the result of the Giraph build is that it installs giraph-core-1.0.0.jar to your local .m2 repository in the org/apache/giraph/giraph-core/1.0.0 directory. In order for the MrGeo build to work, it expects to find the JAR file with its classifier. The following command re-installs this same JAR file to your local repo with the classifier name. The same needs to be done with the Giraph core tests JAR.

    ```
    mvn -Phadoop_cdh4.1.2 -fae -DskipTests -DgroupId=org.apache.giraph -DartifactId=giraph-core -Dpackaging=jar -Dversion=1.0.0 -Dclassifier=for-hadoop-2.0.0-cdh4.1.2 -Dfile=<PATH-TO-LOCAL-REPO>\org\apache\giraph\giraph-core\1.0.0\giraph-core-1.0.0.jar install:install-file

    mvn -Phadoop_cdh4.1.2 -fae -DskipTests -DgroupId=org.apache.giraph -DartifactId=giraph-core -Dpackaging=jar -Dversion=1.0.0 -Dclassifier=for-hadoop-2.0.0-cdh4.1.2-tests -Dfile=<PATH-TO-LOCAL-REPO>\org\apache\giraph\giraph-core\1.0.0\giraph-core-1.0.0-tests.jar install:install-file
    ```
