# Implementation note: synchronization

FendoDb allows concurrent access by multiple threads and protects access to shared resources by means of the following locks:

1. **folder lock** (see [FileObjectProxy#folderLock](https://github.com/smartrplace/fendodb/blob/master/fendodb-core/src/main/java/org/smartrplace/logging/fendodb/impl/FileObjectProxy.java)): a ReentrantReadWriteLock. All create, read and write operations require its read lock, the write lock is needed only when a new day folder is created or data is deleted.
1. **timeseries lock** (see [SlotsDbStorage#lock](https://github.com/smartrplace/fendodb/blob/master/fendodb-core/src/main/java/org/smartrplace/logging/fendodb/impl/SlotsDbStorage.java)): a ReentrantReadWriteLock. Timeseries reads require the read lock, timeseries writes the write lock.
1. **file lock** (see [FlexibleIntervalFileObject](https://github.com/smartrplace/fendodb/blob/master/fendodb-core/src/main/java/org/smartrplace/logging/fendodb/impl/FlexibleIntervalFileObject.java) and [ConstantIntervalFileObject](https://github.com/smartrplace/fendodb/blob/master/fendodb-core/src/main/java/org/smartrplace/logging/fendodb/impl/ConstantIntervalFileObject.java)): the FileInputStreams for the individual data files are protected by synchronization on the *this*-object of the two classes. Note that the corresponding write streams are already protected from concurrent access via the exclusive timeseries write lock, so they do not need any additional synchronization.

The locks must be obtained in exactly this order.
