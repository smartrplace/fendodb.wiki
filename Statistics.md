## Introduction
FendoDB allows its users to request statistical information about individual timeseries or groups of timeseries. There is a set of predefined statistics that can be queried, and it is possible to register additional providers as OSGi services. The predefined providers are:

| Provider id | Description |
|-------------|-------------|
| avg | Average value |
| cnt | Number of data points |
| max | Maximum value |
| min | Minimum value |
| maxT | Timestamp of the maximum value |
| minT | Timestamp of the minimum value |
| gapTime1min | Total gap time, if a gap is defined by 1 minute without value |
| gapTime10min | Total gap time, if a gap is defined by 10 minutes without value |
| gapTime1h | Total gap time, if a gap is defined by 1 hour without value |
| gapTime1d | Total gap time, if a gap is defined by 1 day without value |
| gapTime2d | Total gap time, if a gap is defined by 2 days without value |
| gapCnt1min | Gap count, if a gap is defined by 1 minute without value |
| gapCnt10min | Gap count, if a gap is defined by 10 minutes without value |
| gapCnt1h | Gap count, if a gap is defined by 1 hour without value |
| gapCnt1d | Gap count, if a gap is defined by 1 day without value |
| gaCntp2d | Gap count, if a gap is defined by 2 days without value |

## Retrieving statistics
### Java API
Get the org.smartrplace.logging.fendodb.statsStatisticsService:
```java
@Reference
private StatisticsService statisticsService
```
and apply 
```java
final ReadOnlyTimeSeries singleTimeSeries = ...;
final List<ReadOnlyTimeSeries> multipleTimeSeries = ...;
Map<String,?> results = statisticsService.evaluateByIds(singleTimeSeries, Arrays.asList("avg", "cnt", "max"));
System.out.println("Results for " + singleTimeSeries);
results.entrySet().forEach(entry -> System.out.println("  " + entry.getKey() + ": " + entry.getValue()));
results = statisticsService.evaluateByIds(multipleTimeSeries, Arrays.asList("avg", "cnt", "max"));
System.out.println("Results for " + multipleTimeSeries);
results.entrySet().forEach(entry -> System.out.println("  " + entry.getKey() + ": " + entry.getValue()));
```
Instead of specifying their ids, it is possible to pass the providers directly:
```java
List<?> results = statisticsService.evaluate(singleTimeSeries, Arrays.asList(
        new BasicProviders.GapCntProvider(15 * 60 * 1000), 
        new BasicProviders.GapCntProvider(45 * 60 * 1000)
    ));
```
This way it is possible, for instance, to specify individual gap intervals, as in the example.

Note: in order to retrieve statistics for all timeseries with certain properties, use the [Search by properties](https://github.com/smartrplace/fendodb/wiki/Properties,-Tags#search-for-timeseries)-mechanism to retrieve the relevant timeseries first, and then apply the statistics to them.

### REST API

Some examples:

Get statistics over all timeseries in the database:
```bash
curl -k -i -X GET "https://localhost:8443/rest/fendodb?db=fendodb0&target=stats&provider=avg&provider=cnt&user=rest&pw=rest"
```
Get statistics over all timeseries with property "applicationDomain=Heating":
```bash
curl -k -i -X GET "https://localhost:8443/rest/fendodb?db=fendodb0&target=stats&properties=applicationDomain=Heating&provider=avg&provider=cnt&user=rest&pw=rest"
```
Get statistics for a single timeseries:
```bash
curl -k -i -X GET "https://localhost:8443/rest/fendodb?db=fendodb0&target=stats&id=Building/electricityConnectionBox/connection/powerSensor/reading&provider=avg&provider=cnt&user=rest&pw=rest"
```
Get statistics for a two specific timeseries:
```bash
curl -k -i -X GET "https://localhost:8443/rest/fendodb?db=fendodb0&target=stats&id=Building/electricityConnectionBox/connection/subPhaseConnections/phase1/powerSensor/reading&id=Building/electricityConnectionBox/connection/subPhaseConnections/phase2/powerSensor/reading&provider=avg&provider=cnt&user=rest&pw=rest"
```

### Gogo shell commands
Not available yet.

## Custom statistics providers
Implement the interface `org.smartrplace.logging.fendodb.stats.StatisticsProvider`, and register it as an OSGi service (for the StatisticsProvider interface), with a String-property *providerId*. 

TODO example.

***
## Next
* Proceed to [Data exports](https://github.com/smartrplace/fendodb/wiki/Data-exports)
* Back to [Home](https://github.com/smartrplace/fendodb/wiki/Home)