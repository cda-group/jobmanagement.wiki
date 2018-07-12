# TaskManager

TaskManager's are where the workload happen. The node's computing resources are devided into TaskSlot's. After allocating slot(s), the TaskManager creates a TaskMaster to deal with the ArcJob.

## TaskMaster
The TaskMaster takes care of retrieving ArcTasks, starting ArcTasks (see TaskExecutor) and reconfigure ArcTasks.

## TaskExecutor
The TaskExecutor creates the execution environment, starts tasks and monitors health and metrics of the task.

## TaskSlot

A TaskSlot represents a container of computing resources on the TaskManager.

----

# ResourceManager
The ResourceManager is responsible for handling the computing resources in the Arc Cluster.

## SlotManager
Handles TaskSlots which it receives from all registered TaskManagers.

----

# AppManager
AppManager is the entry point. Client/Users interacts with the AppManager to deploy jobs, check metrics and more.

## AppMaster

An AppMaster is created for each ArcJob. The AppMaster receives job metrics and can redeploy, reconfigure or exit.


----

# StateManager
StateManager's are cluster nodes that receive metrics and state of jobs.

## StateMaster

For each job, one StateMaster is created and receives data only connected to its job.