## Content

* [Introduction](#introduction)
* [Standard OGEMA properties](#standard-ogema-properties)
* [Adding properties](#adding-properties)
* [Search for timeseries](#search-for-timeseries)

## Introduction
FendoDB allows timeseries to be tagged, i.e. to assign labels to them. These labels are key=value pairs, where multiple values may be assigned to a single key. Both keys and values can be chosen freely, but it is recommended to agree on conventions for specific application domains (see for instance the [Standard OGEMA properties](#standard-ogema-properties) below). As an example, consider the tags for the timeseries below (Gogo shell output):

```
g! getpropertiesbyid data/slotsdb Building/electricityConnectionBox/connection/powerSensor/reading
deviceTypeGeneric   [Sensor]
applicationDomain   [Electricity]
deviceTypeSpecific  [ElectricPowerSensor, PowerSensor, GenericFloatSensor, ElectricityConnectionBox, GenericConnectionBox, BuildingPropertyUnit]
dataType            [measurement]
```

Here the timeseries has four tags (*deviceTypeGeneric*, *applicationDomain*, *deviceTypeSpecific*, *dataType*), of which only *deviceTypeSpecific* has multiple values. We use the convention to denote the keys as *tags*, and the key=value pairs as *properties*.

## Standard OGEMA properties
If FendoDB is used as data logger for OGEMA and the `fendodb-ogema-tagging` is started, it will apply standard properties to the time series that result from logging OGEMA resources. The properties are determined among others by the resource type of the logged resource and its parents.

| Property key | Property values |
|--------------|-----------------|
| deviceTypeGeneric | * Sensor<br> * Actor |
| deviceTypeSpecific | Resource type extending org.ogema.model.prototypes.PhysicalElement (simple name) |
| dataType | * measurement<br> * setpoint |
| applicationDomain | * Energy<br> * Heating<br> * Electricity<br> * Security<br> * ... |
| roomPath | Resource path of the room the device is located in |
| roomName | Human readable name of the room the device is located in |
| roomType | Room type of the room the device is located in (integer, see org.ogema.model.locations.Room#type()) |
| buildingPath | Resource path of the building the device is located in |
| buildingName | Human readable name of the building the device is located in |

## Adding properties
Properties can be added to a timeseries via the [Java API](https://github.com/smartrplace/fendodb/wiki/Java-API#edit-propertiestags), the [REST API](https://github.com/smartrplace/fendodb/wiki/REST-API), or the [Gogo shell](https://github.com/smartrplace/fendodb/wiki/Shell-commands).

### Java example
```java
try (final CloseableDataRecorder slots = factory.getInstance(Paths.get("fendodb0"))) {
    final RecordedDataConfiguration cfg = new RecordedDataConfiguration();
    cfg.setStorageType(StorageType.ON_VALUE_UPDATE);
    final FendoTimeSeries ts = slots.createRecordedDataStorage("test0", cfg);
    ts.setProperty("applicationDomain", "Heating");
    ts.addProperty("applicationDomain", "Electricity");
    ts.addProperty("data", "measurement");
    System.out.println(" All properties: " + ts.getProperties());
    ts.removeProperty("applicationDomain", "Electricity");
    ts.removeProperty("data"); // remove all values for the key
    System.out.println(" All properties 2: " + ts.getProperties());
}
```

### REST example
```bash
curl -k -i -X PUT "https://localhost:8443/rest/fendodb?db=fendodb0&target=properties&id=test0&properties=applicationDomain=Heating&user=rest&pw=rest"
curl -k -i -X GET "https://localhost:8443/rest/fendodb?db=fendodb0&target=tags&id=test0&user=rest&pw=rest"
```

### Gogo shell example
```
addproperty fendodb0 test0 applicationDomain Heating
getpropertiesbyid fendodb0 test0
getallproperties fendodb0
```
where the syntax is:
```
addproperty <database id> <timeseries id> <property key> <property value>
getpropertiesbyid <database id> <timeseries id>
getallproperties <database id>
```

## Search for timeseries
It is possible to search for timeseries based on properties.
### Java example
```java
try (final CloseableDataRecorder slots = factory.getInstance(Paths.get("fendodb0"))) {
    final TimeSeriesMatcher matcher = SearchFilterBuilder.getInstance()
            .filterByProperty("applicationDomain", "Heating", false)
            .build();
    final List<FendoTimeSeries> matches = slots.findTimeSeries(matcher);
    System.out.println("All time series matching our filter: " + matches);
}
```

### REST example
```bash
curl -k -i -X GET "https://localhost:8443/rest/fendodb?db=fendodb0&target=find&properties=applicationDomain=Heating&user=rest&pw=rest"
```

### Gogo shell example
```
findtimeseries fendodb0 -p applicationDomain=Heating
```

***
## Next
* Proceed to [Data exports](https://github.com/smartrplace/fendodb/wiki/Data-exports)
* Back to [Home](https://github.com/smartrplace/fendodb/wiki/Home)