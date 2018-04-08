## Using the FendoDB Reader
If you have an existing FendoDB database folder and want to convert its data to CSV, use the [FendoDB Reader](https://github.com/smartrplace/osgi-run-configs/raw/master/fendodb-reader/FendoDbReader-0.0.2.jar), and follow instructions at https://github.com/smartrplace/osgi-run-configs/blob/master/fendodb-reader/README.

## Using the Java API
In order to programmatically export data, use the static methods in `FendoDbTools` (available in the *fendodb-tools* bundle). For instance:
```java
final DumpConfiguration dumpConfig = DumpConfigurationBuilder.getInstance()
        .setInterval(1514764800000L, 1517443200000L) // only export data in the specified time interval (millis since Unix epoch)
        .setDoZip(true)
        .build();
try (final CloseableDataRecorder instance = factory.getExistingInstance(Paths.get("fendodb"))) {
    FendoDbTools.dump(instance, Paths.get("fendoCopy"), dumpConfig);
}
```

***
## Next
* Proceed to [Scripting: Groovy & Javascript](https://github.com/smartrplace/fendodb/wiki/Scripting:-Groovy-&-Javascript)
* Back to [Home](https://github.com/smartrplace/fendodb/wiki/Home)