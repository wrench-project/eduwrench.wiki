
- All modules focus on issues related to provisioning/scheduling/

### List of SLOs

### List of MODULES

#### D.1. Case-Study: Workflow on local cluster + cloud + Energy/CO2

  - Application: Workflow from WorkflowHub
    - Which workflow applications to use?
      - May be good to have several versions of this case-study for different workflow types
    - Initially: make up some "whatever" workflow to test things out
      - e.g., using the wrench::Workflow::addTask()/addFile() API
  
  - One local X-node, each node with Y cores, cluster (BareMetalComputeService)
      - X and Y are command-line arguments to the simulator

  - One cloud on which one can lease various kinds of VMs for cost (by the hour)
      - specified by command-line arguments, we'll see how

  - One budget to not overcome (in dollars)
      - specified by command-line arguments

  - Question: what should you do?
    - How many VMs of what types for how many hours (within budget)
       - specified by command-line arguments
    - User tags which tasks or groups of tasks should run where
       - specified by command-line arguments

  - COMMAND-LINE ARGUMENTS: When it gets too complicated, switch to 
     - a json file?
     - a "json string" pass to stdin of the simulator?

  - The WMS merely implements that (it doesn't implement any actual scheduling algorithm overall)
     - Greedy scheduling on each platform
 
  - Output: time, $ (include power bill!), "energy" (CO2 footprint, total joule power consumption
    - on the cloud: don't pay for power (pay for the VMs already)
    - on the local cluster: pay for power with some power bill model

  - TAB #1: NO REMOTE CLOUD, ONLY LOCAL DEDICATED CLUSTER
    - UI:
      - Picture of the Workflow: Epigenomic (pick a size)
      - Picture of the cluster
          - some number of hosts with number of cores (enough cores to run full sub-structure on a node?)
          - a local storage with all input data
      - Describe the WMS as using greedy/list-scheduling
    - Run it a few times, and see how long it takes
    - What do we do that's interesting here?
    - Scheduling: blevel (whatever)

    - Input:
        - number of nodes in cluster to turn on (from the simulator's perspective: just the number of nodes in the cluster)
        - downclocking with DVFS seems like a good idea
           - passed to the simulator via "command-line"
 
   - Output:
        - execution time
        - Gantt chart
        - $ cost, CO2 emissions
        - Pareto front based on tons of simulations....

    - Questions:
        - Multiple scenarios: configure the cluster to achieve goals
             - fastest
             - cheapest while running on no more than XX hours / CO2
             - Is it better to turn down two hosts or to download clock all hosts?


   - TAB #2: Now we have a cloud!
       - The cloud has infinite resources, and charges hourly, connected via some bandwidth
       - Only one kind of VMs
       - Input: How many VMs should we lease and how should we partition the workflow?
       - Output: Time + Cost + CO2


#### D.2. Case-Study: Reimplementing the application:  Local + Batch   (+ Energy/Co2 as above)

  - Given platform:
    - Local two machines (BareMetal)
      - some number of cores
      - CO2  (electrical bill for both local and remote)

    - Remote cluster: Batch with background load -
      - Cost in $ per CPU hour: it's really an allocation for which you pay total + CO2 (nice power plant solar?)
      - CAN'T HAVE MORE THAN 4 PENDING/RUNNING JOBS!
         - Evan's paper - light
      - Question: what do we know about the load?
         - Perhaps a deterministic load and we say: the app has can start at 3PM each day but must be complete by 7AM, and batch load is lower at night?
         - perhaps just non-deterministic and show distributions over multiple runs?
            - leading to a "look at the load and decide what to do" strategy?  could be interesting

    - Application: 1 sequential program: I (big)  -> T -> O1 (tiny):
       - GOAL: Run it 1000 times before the end of the month (today is the 1st)
       - Can be parallelized as a a bunch of sequential tasks I->Tx->Ox and then just concatenate output (free)
         - TIME TO IMPLEMENT: ONE DAY

       - More work can be done to make each task multi-threaded:
         - TIME TO IMPLEMENT: ONE WEEK
           - with 2 threads with 1.5 efficiency
           - with 4 threads with 1.25 efficiency
           - Beyond not worth it

        - If using batch: send I to cluster and then: "How to group things into jobs?"
          - FIXED:
            - 1 TOTAL job
            - 1 job per task
            - Bundle tasks for 1-node jobs
            - Ask for multiple nodes?
           - SMART:
             - Look at load, and decide what to do...
             - TIME TO IMPLEMENT: ONE DAY


#### D.3. Case-Study: focus on Scheduling
  - Some way to construct a scheduling strategy (coordinator-worker on steroid, perhaps task-dependencies, I/O, disks, etc.)
  - optimize  different metrics: energy, execution time, throughput, etc.


### SLO Map
