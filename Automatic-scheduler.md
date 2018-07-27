To create a new task, create a simple Pojo that implements the Job interface from the Quartz package.

```java
package jobs;

import org.quartz.Job;
import org.quartz.JobExecutionContext;
import org.quartz.JobExecutionException;

import com.google.inject.Singleton;

@Singleton
@Schedule(cron = "0 0 3 * * ?", description = "This is a job description")
public class MyJob implements Job {

    @Override
    public void execute(final JobExecutionContext jobExecutionContext) throws JobExecutionException {
        //Do nothing for now
    }
}
```

To schedule the job, add the @Schedule annotation, which requires a cron expression for the execution and an optional description of the job.

Scheduling a job only works with cron expression.  
By default, mangoo I/O looks up all jobs in a package called “jobs”, but this can be configured by setting the following property in the application.yaml

```
scheduler:
    package   : project.my.package
```

Once mangoo I/O starts, it will automatically pick up the @Schedule annotated classes, adds them to the scheduler and starts the scheduler.