# FendoDB as OGEMA datalogger

## Bundles
In order to use fendoDB as OGEMA datalogger, replace the OGEMA-bundle `org.ogema.ref-impl.recordeddata-slotsdb` by the following bundles:
```
org.smartrplace.logging.fendodb-core (fendoDB)
org.smartrplace.logging.fendodb-recordeddata-wrapper (fendoDB as OGEMA datalogger)
```
plus the following optional ones:
```
org.smartrplace.logging.fendodb-tools (tools, for creating a database dumb, etc)
org.smartrplace.logging.fendodb-rest (fendoDB REST interface)
org.smartrplace.logging.fendodb-ogema-tagging (automatically add tags/semantic info to time series)
org.smartrplace.logging.fendodb-viz (fendoDB visualization; requires OGEMA widgets)
org.smartrplace.logging.fendodb-ogema-admin (fragment; makes FendoDbPermission class available to OGEMA security shell commands)
```

See the [example rundir](https://github.com/smartrplace/osgi-run-configs/raw/master/rundir-ogema-felix/rundir-ogema-felix.zip) for a working configuration.