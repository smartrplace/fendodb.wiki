## Content
* [Configuration options](#configuration-options)
* [Configuration updates](#configuration-updates)
* [OGEMA datalogging settings](#ogema-datalogging-settings)

## Configuration options
When opening a new database instance via the `FendoDbFactory`, you can pass a configuration object, as in the following example:
```java
final FendoDbConfiguration config = FendoDbConfigurationBuilder.getInstance()
        .setTemporalUnit(ChronoUnit.MONTHS)
        .setDataLifetimeInDays(400)
        .setFlushPeriod(10000)
        .setMaxDatabaseSize(1024)
        .setMaxOpenFolders(512)
        .setDataExpirationCheckInterval(86400000)
        .setReadOnlyMode(false)
        .build();
try (final CloseableDataRecorder instance = factory.getInstance(Paths.get("fendodb"), config)) {
    // ...
}
```
The following options are available:
* `setTemporalUnit`: In the default setting, FendoDB creates one folder per day to store its data in. Using this method, you can configure a different time interval, for instance HOURS, WEEKS, MONTHS, YEARS. 
* `setDataLifetimeInDays`: tell FendoDB to delete data older than the specified number of days. If this is 0, data will be kept forever. Default is 0, or the value of the system or framework property `org.smartrplace.logging.fendo.limit_days`.
* `setDataExpirationCheckInterval`: interval in ms to check for outdated data; only relevant in conjunction with a positive value for `setDataLifetimeInDays` or `setMaxDatabaseSize`. Default is one day, or the value of the system or framework property `org.smartrplace.logging.fendo.scanning_interval`.
* `setFlushPeriod`: If this is positive, then FendoDB will not write data immediately to disk, but rather flush the data periodically. In ms. Set to 0 to write immediately. Default is 10000, or the value of the system or framework property `org.smartrplace.logging.fendo.flushperiod_ms`.
* `setMaxDatabaseSize`: Set the maximum size in MB. When the database size exceeds the threshold, old data will be deleted. If this is 0 then the size is unrestricted. Default is 0, or the value of the system or framework property `org.smartrplace.logging.fendo.limit_size`.
* `setMaxOpenFolders`: restrict the maximum number of files kept open by the database. Default is 512, or the value of the system (or framework) property `org.smartrplace.logging.fendo.max_open_folders`.
* `setReadOnlyMode`: database will not be writable.

Furthermore, two somewhat special options:
* `setParseFoldersOnInit`: set this to true if you have an existing database instance which lacks the *slotsDbStorageIDs.ser* file. This file is used internally by FendoDB to store the ids of all timeseries. If it is missing, the ids can still be determined from the data files, although this may take a little for large databases.
* `setUseCompatibilityMode`: compatibility mode only supports the time unit *DAYS*, and labels the data folders in the format 'yyyy-MM-dd', instead of using millisecond since epoch. Compatibility refers to OGEMA's *recordeddata-slotsdb* bundle, which uses this format. Note that existing database instances which have been created by SlotsDB, are automatically detected by FendoDB, hence it is not required to set this flag for them.

## Configuration updates
Note that most of the configuration options can only be set at the database creation time; passing a different flush interval when accessing an existing database has no effect, for instance. The Java API does allow for changing the settings of an existing database, however, using the `updateConfiguration`-method:
```java
final FendoDbConfiguration oldConfig = ...
final FendoDbConfiguration newConfig = ...
CloseableDataRecorder instance = factory.getInstance(Paths.get("fendodb"), oldConfig));
final DataRecorderReference ref = instance.updateConfiguration(newConfig);
instance = ref.getDataRecorder();
```
This may be a very time-consuming operation, in particular when changing the time unit.

## OGEMA datalogging settings
If FendoDB is used as data logger for OGEMA (replacing the *recordeddata-slotsdb* bundle), special default values may apply. For compatibility with the SlotsDB bundle, the following properties overwrite the default values for the special data logger instance:
* `org.ogema.recordeddata.slotsdb.max_open_folders`: overwrites the max open folders property
* `org.ogema.recordeddata.slotsdb.flushperiod_ms`: overwrites the flush period
* `org.ogema.recordeddata.slotsdb.limit_days`: overwrites the days limit
* `org.ogema.recordeddata.slotsdb.limit_size`: overwrites the size limit
* `org.ogema.recordeddata.slotsdb.scanning_interval`: overwrites the data expiration check interval

***
## Next
* Proceed to [Properties, tags](https://github.com/smartrplace/fendodb/wiki/Properties,-Tags)
* Back to [Home](https://github.com/smartrplace/fendodb/wiki/Home)