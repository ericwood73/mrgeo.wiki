# MrGeo Unit Testing
Unit testing is critical to ensuring the stability of any code base and proper functioning of the units that comprise that code base.  In a system like MrGeo that relies on external services, such as the Hadoop ecosystem, to provide critical capbilities creation verifying proper behavior of the units is complicated by the dependency on external services.  Ideally unit testing should be able to be performed with only the units under test; no external dependcies should be required.  This is not to be confused with integration tests which are intended to verify dependencies, as well as proper configuration and operation with integrated services.  The typical strategy for isolating the units under tests is to stub out or *mock* the external dependencies and services.  This can be done by creating explcit Mock Objects that behave like the external service.  However, this can be tedious and may not be faeasible for 3rd Party services.  A more common approach is to mock only the *behavior* of the external systems when the unit under test is interfacing with them.  Enabling this for Java are unit testing frameworks that support mocking such behaviors.  MrGeo already makes use of one such framework called [Mockito](mockito.org).  We will discuss Mockito based approaches to Unit Testing as well as another framework called [Spock](http://spockframework.github.io/spock/docs/1.0/index.html).

### Mockito
Mockito is a framework that works with JUnit to provide mocking capabilities to JUnit tests.  Mockito is a powerful mocking framework that can provide full and partial mocking of objects.  Although Mockito is powerful, it has limitations.  Mockito can only mock public methods.  In practice this means that we will need to test a given unit entirely through it's public interface.  This is actually a good practice because it verifies the unit's behavior without requiring any knowledge of the implementation and can therefore detect changes to that behavior caused by code changes (one of the primary purposes of unit tests).  Mockito can mock method on the subject under test (called Spying), but it cannot mock a constructor.  Therefore, we will need to create the test subject via it's real constructors.  This becomes complicated in the case where a constructor takes object parameters because we will need to mock out enough of the passed in instances to allow the construction to complete without error.  It is always a good idea to provide a default no argument constructor, even if we make it package visible so it can only be used by test fixtures.  Testing via the public interface also means that the only way we have of verifying the behavior is through public methods for accessing the state.  This means that we need to mock out enough of the objects passed in to the test subject to achieve all of the states that we want to verify.  

By way of a very simple example to introduce the constructs we'll be using, here is a couple lines of code that mock 
```sh
TiledInputSplit mockSplit = mock(TiledInputSplit.class);
when(mockSplit.getStartTileId()).thenReturn(1L);
```

Consider the class [HdfsMrsPyramidRecordReader](https://github.com/ngageoint/mrgeo/tree/master/mrgeo-core/src/main/java/org/mrgeo/hdfs/input/image/HdfsMrsPyramidRecordReader.java).  This class has a few public methods (getProgress, initialize, and nextKeyValue) that should be tested.  All of these methods depend on a SequenceFile.Reader which is created in initialize.  The initialize method presents the greatest challenges to mock.  These lines involve calls to multiple objects that return other objects, all of which need to be mocked.
```sh
FileSplit fileSplit = (FileSplit)((TiledInputSplit)split).getWrappedSplit();
Configuration conf = context.getConfiguration();
Path path = fileSplit.getPath();
FileSystem fs = path.getFileSystem(conf);
```
The code to mock these objects and dependecies could quicly get ugly.  Enter the Builder pattern.  In this pattern, we construct a class that can collect all of the things needed to build and object (i.e. associations) and then build the object in one call.  Builder patterns work well with mock objects becasue the creation of the mock can be decoupled from the definition of the mocks behavior.  For example, here is a builder for the TaskAttemptContext.
```sh
public class TaskAttemptContextBuilder {

    private TaskAttemptContext taskAttemptContext;
    private Configuration configuration;

    public TaskAttemptContextBuilder() {
        taskAttemptContext = mock(org.apache.hadoop.mapreduce.TaskAttemptContext.class);
    }

    public TaskAttemptContextBuilder configuration(Configuration configuration) {
        this.configuration = configuration;

        return this;
    }

    public TaskAttemptContext build() {
        when(taskAttemptContext.getConfiguration()).thenReturn(configuration);

        return taskAttemptContext;
    }
}
```
This builder allows us to specify a configuration to be returned by the mock which itself could be a mock returned by another builder.  For example:
```sh
mockTiledInputSplit = new TiledInputSplitBuilder().wrappedSplit(
        new FileSplitBuilder().path(
                new PathBuilder().fileSystem(
                        new FileSystemBuilder().build()).build()
        ).build()
).build();
```
This is pretty simple because of the single relationship that we care about with the Configuration instance.  But this pattern is powerful and can be used to prescribe values to be returned as well as relationships to other objects.
```sh
private TileIdWritable[] tileIds = {new TileIdWritable(1L), new TileIdWritable(2L), new TileIdWritable(3L)};
    private RasterWritable[] rasters = {new RasterWritable("0x01,0x02".getBytes()),
                                        new RasterWritable("0x03,0x04".getBytes()),
                                        new RasterWritable("0x05,0x06".getBytes())};

mockReader = new SequenceFileReaderBuilder()
    .keyClass(TileIdWritable.class)
    .valueClass(RasterWritable.class)
    .keys(tileIds)
    .values(rasters)
.build();
```

The next challenge is in the construction of the sequence file reader.  
```sh 
this.reader = new SequenceFile.Reader(fs, path, conf);
```
It arises from the fact that the readers constructor is invoked in the initialize method, which does not give us an opportunity to intercept this creation and inject our mock.  There are a few different ways to deal with this.

The first is to delegate the creation to a method
```sh
this.reader = makeReader(fs, path, conf);
...
private SequenceFile.Reader makeReader(FileSystem fs, Path path, Configuration config) throws IOException {
    return new SequenceFile.Reader(fs, path, config);
}
```
and then use Mockito's spy functionality to mock the makeReader method only on the class under test
``` sh
// Instance under test
HdfsMrsPyramidRecordReader subject = new HdfsMrsPyramidRecordReader();
HdfsMrsPyramidRecordReader spySubject = spy(subject);
doReturn(mockReader).when(spySubject).makeReader(fs, path, config);
```
When using a spy, it is important to note that the return value is eagerly evaluated.  That is to say that the actual return value will be determined at the time the statement is executed, as opposed to when it is called.  As a result, while a mock instance may be returned, that mock instance must be complete before the doReturn.  In practice this is often achieved simply by completing the creation of your mocks (including the mock behavior) prior to creating a spy which will return those mocks.

Another option is to delegate creation to a Factory instance and then inject the factory instance via a package visible constructor used for testing.  We create a default factory instance in our original constructor.
```sh
public HdfsMrsPyramidRecordReader() {
    this.readerFactory = new ReaderFactory();
}

public HdfsMrsPyramidRecordReader(ReaderFactory readerFactory) {
    this.readerFactory = readerFactory;
}
...
this.reader = readerFactory.createReader(fs, path, config);
```

Modifying code in this way to support testing might seem like a bad idea, but the prevailing thought is that design for testing is often good design for the code.  For example, injecting instances as opposed to creating them directly can be useful if we want to manage creation of those instances externally (i.e. pooling, singleton) or if we want to extend the class to add behavior or instrumentation. 

The next challenge arises from the API for the SequenceFile.Reader class.  This class has a next(key, value) method that writes the next key and value found in the file to the key and value.  Providing side effects such as this is not possible by simply specifying the return value.  Fortunately Mockito allows us to implement complex behavior on method invocation through it's Answer class.  Mockito allows the developer to provide a custom implementation of the Answer class that is created when the mock behavior is defined.  The same instance of this class will then be used for all subsequent invocations on that mock instance.  In our mock implementation, we would like to be able to specify an array of keys and values as shown in our Builder example above and have the reader iterate over them with each call to next.  The following code snippet shows how this might be accomplished.
```sh
public SequenceFile.Reader build() throws IOException {
    when(sequenceFileReader.getKeyClass()).thenReturn(keyClass);
    when(sequenceFileReader.getValueClass()).thenReturn(valueClass);

    when(sequenceFileReader.next(any(Writable.class), any(Writable.class))).thenAnswer(new Answer<Boolean>() {
        private int index = 0;
        @Override
        public Boolean answer(InvocationOnMock invocationOnMock) throws Throwable {
            if (index >= keys.length) return false;

            // Get the key and value
            Object[] args = invocationOnMock.getArguments();
            Writable key = (Writable)args[0];
            Writable value = (Writable)args[1];
            copyData(keys[index], key);
            copyData(values[index], value);
            logger.info("Read: key: " + keys[index] + " value: " + values[index] + " Wrote: key: " + key + " value: " + value);
            ++index;
            return true;
        }

        private void copyData(Writable src, Writable tgt) throws IOException {
            PipedInputStream in = new PipedInputStream();
            PipedOutputStream out = new PipedOutputStream(in);
            DataOutputStream dos = new DataOutputStream(out);
            DataInputStream din = new DataInputStream(in);
            src.write(dos);
            tgt.readFields(din);
        }
    });

    return sequenceFileReader;
}
```
By utilizing the Answer capability, we are able to keep and increment an index into the arrays of keys and values.  We are also able to write the data from the array elements to the arguments passed in to the call to next.

When we think of testing a unit, we often think of exercising the functions of the unit by passing in known test values and verifying the result is as expected.  However, there are times where we need to verify the behavior of the unit by observing it's interactions with external units.  We have already shown how to mock external units to achieve reliable behavior, but confirming the data passed to external units is consistent with our expectations based on our input and mock behavior can be another tool in verifying the proper behavior of the unit under test.  This is especially true when verifying functions that do not return a value.  Mockito provides a method verify() that can be used on a mock or a spy to confirm that the method was called or not called with specific parameters.  As an example, consider the following method:
```sh
public void write(WritableComparable<?> key, Writable value)
        throws IOException
    {
      // there may ba a case or two where an extended TileIdWritable is written as the key
      // (buildpyramid does it).  So we strip out any of that information when we write the
      // actual key.
      if (key instanceof TileIdWritable)
      {
        tileid.set(((TileIdWritable)key).get());
        out.append(tileid, value);
      }
      else
      {
        out.append(key, value);
      }
    }
```
In this case, we identify two branches that should be verified.  The first is where key is an instance of TileIdWritable, and the second where it is not.  Let's look at the second branch first. We simply need to verify that the output writer's append() function is called with the same key and value passed in to the method.  The following code accomplishes this.
```sh
WritableComparable testKey =  mock(WritableComparable.class);
Writable testValue = mock(Writable.class);
writer.write(testKey, testValue);
verify(mockWriter, atLeastOnce()).append(testKey, testValue);
```
In this case, the writer object is an instance of the class under test.  This mocks a WriteableComparable key and Writable value to easily create concrete instances of these interfaces that we can use to verify that the same instance is passed to the output writer.  The first branch is a little more complicated.  What we really want to do is verify that the tileId value is copied to a new TileIdWritable instance.  The best way to do this is through a verify with argument capture.
```sh
TileIdWritable tileId = new TileIdWritable(1L);
RasterWritable raster = new RasterWritable();
ArgumentCaptor keyParamCaptor = ArgumentCaptor.forClass(TileIdWritable.class);
ArgumentCaptor valueParamCaptor = ArgumentCaptor.forClass(RasterWritable.class);
writer.write(tileId, raster);
verify(mockWriter, atLeastOnce()).append((TileIdWritable) keyParamCaptor.capture(),
                                         (RasterWritable)valueParamCaptor.capture());
Assert.assertEquals(tileId.get(), ((TileIdWritable)keyParamCaptor.getValue()).get());
```
Using argument capture, we can capture the actual arguments in the invocation and then test the values of those arguments for any condition needed to verify the behavior of the unit under test, including it's interactions with external units.