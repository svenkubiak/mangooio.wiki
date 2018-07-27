Again, start with creating a new task, by creating a simple Pojo, except without the @Schedule annotation

```java
package jobs;

import org.quartz.Job;
import org.quartz.JobExecutionContext;
import org.quartz.JobExecutionException;

import com.google.inject.Singleton;

@Singleton
public class MyJob implements Job {

    @Override
    public void execute(final JobExecutionContext jobExecutionContext) throws JobExecutionException {
        //Do nothing for now
    }
}
```

As this job is not scheduled or executed at all right now, you have to tell the scheduler when to execute the task and to start the scheduler itself. It is recommended to use the Lifecycle for scheduling tasks and starting the scheduler.

```java
package conf;

import org.quartz.JobDetail;
import org.quartz.Trigger;

import jobs.InfoJob;
import io.mangoo.interfaces.MangooLifecycle;
import io.mangoo.scheduler.Scheduler;
import io.mangoo.utils.SchedulerUtils;

import com.google.inject.Inject;
import com.google.inject.Singleton;

@Singleton
public class Lifecycle implements MangooLifecycle {

    @Inject
    private Scheduler scheduler;

    @Override
    public void applicationStarted() {
        JobDetail jobDetail = SchedulerUtils.getJobDetail("MyJobDetail", "MyJobGroup", MyJob.class);
        Trigger trigger = SchedulerUtils.getTrigger("MyJobTrigger", "MyTriggerGroup", "MyTriggerDescription", "15 15 15 15 * ?");

        scheduler.schedule(jobDetail, trigger);
        scheduler.start();
    }
}
```

To schedule the previously defined class, you have to create a JobDetail and a Trigger which you pass to the scheduler. Once that is done, you can start the scheduler by simply calling the start method.