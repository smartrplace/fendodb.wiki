Using the OGEMA console scripting tool, it is possible to run Groovy and Javascript script from the Gogo shell.

## Groovy example
Copy the example below into a file 'test.groovy' in the OGEMA rundir, and type `ogs:run test.groovy` in the Gogo shell. 

```groovy
import java.nio.file.Paths;
import org.ogema.core.channelmanager.measurements.*;
import org.ogema.core.recordeddata.*;
import org.ogema.core.recordeddata.RecordedDataConfiguration.StorageType;
import org.smartrplace.logging.fendodb.*;

def example() {
    def ref = ctx.getServiceReference(org.smartrplace.logging.fendodb.FendoDbFactory.class)
    def factory = ctx.getService(ref)
    def db = factory.getInstance(Paths.get("fendodb0"))
    def conf = new RecordedDataConfiguration()
	conf.setStorageType(StorageType.ON_VALUE_UPDATE)
	def timeseries0 = db.createRecordedDataStorage("test0", conf)
    timeseries0.insertValue(new SampledValue(new FloatValue(32.1), 1523098543000, Quality.GOOD))
    timeseries0.getValues(Long.MIN_VALUE)
    db.close()
}

example()
```

## Javascript example
TODO

***
## Next
* Back to [Home](https://github.com/smartrplace/fendodb/wiki/Home)