quartz job concurrent 并发设置
https://blog.csdn.net/pdw2009/article/details/50195639
> Your job class needs to implement StatefulJob, or alternatively, if you are using Quartz 2.x, be annotated with @DisallowConcurrentExecution.

> This is how concurrent execution can be controlled in Quartz, and in particular MethodInvokingJobDetailFactoryBean just uses different job classes depending on the value of concurrent.


quartz job有时我们希望当前的job执行后，再执行下次的job，有两种方法可实现
* job类实现StatefulJob接口(已经不推荐使用）
* 在job类前加上@DisallowConcurrentExecution



> 有时我们不希望程序一次动就执行job等待下次触发，在quartz.properties中加上：`org.quartz.threadPool.threadsInheritContextClassLoaderOfInitializingThread=true`
other:
https://www.concretepage.com/spring-4/spring-4-quartz-2-scheduler-integration-annotation-example-using-javaconfig
https://stackoverflow.com/questions/1636556/ensure-that-spring-quartz-job-execution-doesnt-overlap?utm_medium=organic&utm_source=google_rich_qa&utm_campaign=google_rich_qa
http://www.quartz-scheduler.org/documentation/quartz-2.x/examples/Example4
https://stackoverflow.com/questions/28879397/java-quartz-scheduled-job-disallow-concurrent-execution-of-job/28880097#28880097