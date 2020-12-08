##### Contents
* [Technical Governor Limits](#technical-governor-limits)
* [Execution Governors and Limits](#Execution-Governors-and-Limits)
* [Best Practices](#Best-Practices)

## Technical Governor Limits
```
Number of SOQL queries: 3 out of 100
Number of query rows: 3 out of 50000
Number of SOSL queries: 0 out of 20
Number of DML statements: 0 out of 150
Number of DML rows: 0 out of 10000
Maximum CPU time: 0 out of 10000
Maximum heap size: 0 out of 6000000
Number of callouts: 0 out of 100
Number of Email Invocations: 0 out of 10
Number of future calls: 0 out of 50
Number of queueable jobs added to the queue: 0 out of 50
Number of Mobile Apex push calls: 0 out of 10
```

## Execution Governors and Limits

 *Description* | *Synchronous Limit* | *Asynchronous Limit* 
-|-|-
 Total number of SOQL queries issued  |100    | 200  
 Total number of records retrieved by SOQL queries| 50,000|  |
| Total number of records retrieved by Database.getQueryLocator |10,000 |  |
| Total number of SOSL queries issued	| 20 |  |
| Total number of records retrieved by a single SOSL query| 2,000 |  |
| Total number of DML statements issued|  150 |  |
| Total number of records processed as a result of DML statements, Approval.process, or database.emptyRecycleBin	| 10,000 |  |
| Total stack depth for any Apex invocation that recursively fires triggers due to insert, update, or delete statements| 16 |  |
| Total number of callouts (HTTP requests or web services calls) in a transaction |  100 |  |
| Maximum cumulative timeout for all callouts (HTTP requests or Web services calls) in a transaction  | 120 seconds |   |
| Maximum number of methods with the future annotation allowed per Apex invocation |  50 |  0 in batch and future contexts; 1 in queueable context |
| Maximum number of Apex jobs added to the queue with System.enqueueJob  |  50 |  1 |
|  Total number of sendEmail methods allowed |  10 |   |
|  Total heap size |  6 MB |  12 MB |
|  Maximum CPU time on the Salesforce servers  |  10,000 milliseconds |  60,000 milliseconds |
|  Maximum execution time for each Apex transaction |  10 minutes |   |
|  Maximum number of push notification method calls allowed per Apex transaction |  10 |   |
|  Maximum number of push notifications that can be sent in each push notification method call | 2,000  |   |
|  Maximum number of EventBus.publish calls for events configured to publish immediately | 150 |   |


 ## Best Practices