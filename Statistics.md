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

## Custom statistics providers