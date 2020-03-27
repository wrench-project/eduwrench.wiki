This is an outline of the current plan for new module organization for Thrust A of the Cybertraining grant.

### Meta-Module: Single-Core Computing
 
  - [X] Module #1: work/speed/time
  
  - [X] Module #2: time-sharing
   
  - [X] Module #3: RAM limits
 
  - [X] Module #4: I/O
    - TODO:
       - [X] Come up with a narrative
       - [X] Implement a simulator
       - [ ] Make it visualizable
          - [X] Implement necessary time stamps (reads and writes)
          - [X] Output to JSON
          - [ ] Update Dashboard code / viz code

  - [X] Module #5: Capstone project
    

### Meta-Module: Multi-Core Computing

  - [X] Module #1: Parallelism _(On site: Module B)_
    - n cores, m identical tasks that only do CPU
    - speedup, efficiency
    - One source of efficiency loss: idle time (e.g., 5 tasks, 2 cores)
   
  - [X] Module #2: Parallelism and RAM _(On site: Module B)_
    - RAM constraints can cause idle time
    
  - [ ] Module #3: Parallelism and I/O
    - I/O resource are shared: could increase CPU idle time
    - Overlap of I/O and computation
    - TODO: 
      - [X] Come with narrative
      - [ ] Develop simulator

  - [ ] Module #4: Task dependencies (Task Graphs, just with "control dependencies")
    - Another source of parallel efficiency loss
    - TODO: 
      - [ ] Come with narrative
      - [ ] Develop simulator 
 
  - [ ] Module #5: Parallelization and Amdahl's law
    - So far, we've considered 1-core tasks ab initio
    - Some times these come about naturally (e.g., example with multiple files)
    - But some times, and application works on a single datum
    - The application is thus inherently sequential, and must be parallelized!
    - This is known to be difficult (see courses to learn how to write code)
    - Amdahl's Law
    - TODO: 
      - [ ] Develop Narrative (No simulator)

  - [ ] Module #6: Task and Data Parallelism, and mixing them!
    - TODO:
      - [ ] Develop Narrative
        - Explain task- vs. data-parallelism
        - Explain why it's complicated  (combinatorial)
        - Give an example application?
      - [ ] Develop Simulation
        - A 3-core machine
        - Two tasks, each of them runnable on 1 to 3 cores (with different efficiencies!)
        - Just allows to pick #cores per task (not useful to leave a core idle if no need)
        - Three options:
          - parallel: 1 + 2
          - parallel: 2 + 1
          - sequential: 3+3
 

  - [ ] Module #7: Capstone Project
    - hardware upgrades, applications re-factor, money
    - TODO: 
      - [ ] Come with narrative
      - [ ] Develop simulator 
    


### Distributed Computing:

  - [X] Module #1: Networking  _(On site: Module C)_
    
  - [ ] Module #2: Client Server
    - **One client with a Disk / One Server with a Multicore CPU and some RAM:**
      - Phase #1: Disk faster >> network:
        - Estimate task execution time (e.g., image-processing application)
      - Phase #2: Buffering for I/O and networking
        - Reason #1: Data may be too big to fit in client's RAM
        - Reason #2: We need to pipeline I/O and networking (reminiscent of I/O and CPU in Single Core module)
        - Interesting stuff is: buffer size,  latency, relative bws  of disk and networking
              - Set the buffer size: see the pipelining effect
              -  For large data, the pipelining makes it that we almost go as fast as the slowest "link"
              - Out-there question about computing the optimal buffer size
              - Relate it to the real world (e.g., scp buffer size seems to be 16K)
    - **One client with a FAST disk / Multiple servers: ***
      - Choosing the best server
          - The task should be multi-threaded with a known parallel efficiently
    - **Captsone**: you pay $1  per core-hour

    - [ ] A simulator for the above: Question: Use the Master-Worker simulator?


  - [ ] Module #3: Master Worker independent tasks
    - Data Locality
    - TODO: 
      - [ ] Come with narrative
      - [ ] Develop simulator

  - Module #4: Master Worker Dependent tasks
    - TODO: 
      - [ ] Decide whether this is redundant with #5
      - [ ] Come with narrative
      - [ ] Develop simulator 

  - Module #5: Workflows
    - TODO: 
      - [ ] Come with narrative
      - [ ] Develop simulator 
 