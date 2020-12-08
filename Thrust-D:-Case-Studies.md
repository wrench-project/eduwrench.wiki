

- All case studies focus on issues related to provisioning/scheduling/

### List of SLOs

### List of MODULES

D.1. Case-Study: Workflow on local cluster + cloud
  - Application: Workflow from WorkflowHub
    - Which workflow applications to use?  
      - May be good to have several versions of this case-study for different workflow types
  - One local X-node cluster (BareMetalService)
  - One cloud on which one can lease various kinds of VMs for cost (by the hour)
  - One budget to not overcome
  - Question: what should you do? 
    - How many VMs of what types for how many hours (within budget) 
    - User tags which tasks or groups of tasks should run where
  - The WMS merely implements that (it doesn't implement any actual scheduling algorithm overall)
     - Greedy scheduling on each platform
  - Output: time, $, CO2

  - TAB #1: 
    - Picture of the Workflow: Epigenomic (pick a size)
    - Picture of the cluster
          - some number of hosts with number of cores (enough cores to run full sub-structure on a node?)
          - a local storage with all input data
    - Describe the WMS as using greedy/list-scheduling
    - Run it a few times, and see how long it takes
    - What do we do that's interesting here? 
    - Scheduling: blevel (whatever)
    - Input:
        - number of nodes in cluster to turn on
        - downclocking with DVFS? 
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



D.2. Case-Study: configuring the application
  - Application workload [modify the configuration]
  - Give a platform and a set of service [fixed]

D.3. Case-Study: focus on Scheduling
  - Some way to construct a scheduling strategy (coordinator-worker on steroid, perhaps task-dependencies, I/O, disks, etc.)
  - optimize  different metrics: energy, execution time, throughput, etc.

D.4. Failures?

D.5. Energy?
  - Energy can be a theme in all previous activities


### SLO Map