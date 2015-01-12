# Building MrGeo

There are linux-based scripts for building MrGeo, running unit tests, running integration tests, and generating Eclipse projects in the top-level MrGeo directory. There are "build", "test", "verify", and "eclipse" respectively. These scripts ultimately construct and execute a "mvn" command line based on options you specify.

Run the build script as follows from the top-level directory of MrGeo. Note that the cdh470 argument can be replaced based on the version of hadoop you run against. Available options are cdh450, cdh460, cdh470, cdh510 and cdh520. The arguments for skipping the dataprovider tests bypass the testing of the Accumulo data provider. The -jv argument tells the script to use Java 7.

    ./build cdh470 -jv 1.7 -Dskip.mrgeo.dataprovider.integration.tests=true -Dskip.mrgeo.dataprovider.tests=true

If you are using YARN, then include an additional argument to the above command, "--yarn".

At the very beginning of the output when running this script, you can see the actual "mvn" command being executed.

The "test", "verify" and "eclipse" scripts all take the same set of arguments as the "build" script. When using these scripts, they all will check for the existence of the MRGEO_BUILD_OPTIONS environment variable for obtaining the arguments to use. This enables you to run "build", "test", "verify" and "eclipse" without re-typing all of the arguments each time.

    export MRGEO_BUILD_OPTIONS="cdh470 -jv 1.7 -Dskip.mrgeo.dataprovider.integration.tests=true -Dskip.mrgeo.dataprovider.tests=true"