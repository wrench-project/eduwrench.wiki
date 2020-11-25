

- all case studies focus on issues related to provisioning/scheduling/

### List of SLOs

### List of MODULES

D.1. Case-Study: configuring the application
  - Application workload [modify the configuration]
  - Give a platform and a set of service [fixed]

D.2. Case-Study: configuring the platform/services
  - Application: Workflow from WorkflowHub
    - Which workflow applications to use?  
      - May be good to have several versions of this case-study for different workflow types
  - One local 16-node cluster (BareMetalService)
  - One cloud on which one can lease various kinds of VMs for cost (by the hour)
  - One budget to not overcome
  - Question: what should you do? 
    - How many VMs of what types for how many hours (within budget) 
    - User tags which tasks or groups of tasks should run where
  - The WMS merely implements that (it doesn't implement any actual scheduling algorithm overall)
     - Greedy scheduling on each platform
  - Energy in output? 
 

D.3. Case-Study: focus on Scheduling
  - Some way to construct a scheduling strategy (coordinator-worker on steroid, perhaps task-dependencies, I/O, disks, etc.)
  - optimize  different metrics: energy, execution time, throughput, etc.

D.4. Failures?

D.5. Energy?


### SLO Map