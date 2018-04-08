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
Working with the Javascript library *Nashorn* is less straight-forward in an OSGi context where we do not control the ScriptEngine initialization than for Groovy, since its classloading strategy cannot be modified any more after initialization of the script engine. There are two possible workarounds; one relies heavily on implementation details of the Nashorn engine and modifies its internally used class loader through reflective access, the other uses a reflective programming approach.

To initialize the Javascript engine, call
```
ogs:init javascript
```
in the Gogo shell once. To get back to Groovy later, execute `ogs:init groovy`. Execute a script via `ogs:run test.js`

### Workaround 1: use reflections to set Nashorn classloader
```javascript
var bundles = ctx.getBundles();
var fendoCore = null;
for each (var bundle in bundles) {
	if (bundle.getSymbolicName() === "org.smartrplace.logging.fendodb-core") {
		fendoCore = bundle;
		break;
	}
}
if (!fendoCore) {
	print("Fendo core bundle not found");
	exit;
}
// we need to set the class loader of the Nashorn engine to be able to access the FendoDB classes
// hacky... relies on implementation details of the Nashorn engine!
var context = Java.type("jdk.nashorn.internal.runtime.Context").getContext();
var field = context.getClass().getDeclaredField("appLoader");
field.setAccessible(true);
var BundleWiringClass = ctx.getBundle(0).loadClass("org.osgi.framework.wiring.BundleWiring");
var initialClassloader = field.get(context);
field.set(context, fendoCore.adapt(BundleWiringClass).getClassLoader());
//
try {
	// instead of loading the class explicitly, we use the JavaImporter for collective imports
//	var FendoDbFactory = Java.type("org.smartrplace.logging.fendodb.FendoDbFactory");
	var imports = new JavaImporter(org.smartrplace.logging.fendodb, org.ogema.core.recordeddata, org.ogema.core.channelmanager.measurements, java.nio.file);
	with (imports) {
		var factory = ctx.getService(ctx.getServiceReference(FendoDbFactory.class));
		var db = factory.getInstance(Paths.get("fendodb0"));
		var cfg = new RecordedDataConfiguration();
		cfg.setStorageType(RecordedDataConfiguration.StorageType.ON_VALUE_UPDATE);
		var timeseries0 = db.createRecordedDataStorage("test0", cfg);
		timeseries0.insertValue(new SampledValue(new FloatValue(321.2), 152309854300, Quality.GOOD));
		print(timeseries0.getValues(Java.type("java.lang.Long").MIN_VALUE));
		db.close();
	}
} catch (e) {
	field.set(context, initialClassloader);
	print(e);
	throw e;
}
field.set(context, initialClassloader);
```
### Workaround 2: access FendoDB classes reflectively
```javascript
var bundles = ctx.getBundles();
var fendoCore = null;
for each (var bundle in bundles) {
	if (bundle.getSymbolicName() === "org.smartrplace.logging.fendodb-core") {
		fendoCore = bundle;
		break;
	}
}
if (!fendoCore) {
	print("Fendo core bundle not found");
	exit;
}
var fendoFactoryClass = fendoCore.loadClass("org.smartrplace.logging.fendodb.FendoDbFactory");
var sref = ctx.getServiceReference(fendoFactoryClass);
var factory = ctx.getService(sref);
var Paths = Java.type("java.nio.file.Paths");
var db = factory.getInstance(Paths.get("fendodb0"));
var RecordedDataConfiguration = fendoCore.loadClass("org.ogema.core.recordeddata.RecordedDataConfiguration");
var cfg = RecordedDataConfiguration.getConstructor().newInstance();
var StorageType = fendoCore.loadClass("org.ogema.core.recordeddata.RecordedDataConfiguration$StorageType");
var onValueUpdate = null;
for each (enumField in StorageType.getDeclaredFields()) {
	if (enumField.getName() === "ON_VALUE_UPDATE") {
		onValueUpdate = enumField.get(StorageType);
		break;
	}
}
cfg.setStorageType(onValueUpdate);
var timeseries0 = db.createRecordedDataStorage("teest0", cfg);
var SampledValueClass = fendoCore.loadClass("org.ogema.core.channelmanager.measurements.SampledValue");
var FloatValueClass = fendoCore.loadClass("org.ogema.core.channelmanager.measurements.FloatValue");
var QualityClass = fendoCore.loadClass("org.ogema.core.channelmanager.measurements.Quality");
var good = null;
for each (enumField in QualityClass.getDeclaredFields()) {
	if (enumField.getName() === "GOOD") {
		good = enumField.get(QualityClass);
		break;
	}
}
var floatVal = FloatValueClass.getConstructor(Java.type("java.lang.Float").TYPE).newInstance(23.1.floatValue());
var sampledValue = SampledValueClass.getConstructor(fendoCore.loadClass("org.ogema.core.channelmanager.measurements.Value"), Java.type("java.lang.Long").TYPE, QualityClass)
	.newInstance(floatVal, 152309854300.0.longValue(), good);
timeseries0.insertValue(sampledValue);
print(timeseries0.getValues(Java.type("java.lang.Long").MIN_VALUE));
```

***
## Next
* Back to [Home](https://github.com/smartrplace/fendodb/wiki/Home)