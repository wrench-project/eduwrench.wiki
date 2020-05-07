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
  - [ ] Discussion with open-ended practice questions?

### Meta-Module: Multi-Core Computing

  - [X] Module #1: Parallelism 
  - [X] Module #2: Parallelism and RAM and I/O
  - [X] Module #4: Task dependencies
  - [X] Module #5: Data-parallelism and Amdahl's law
  - [X] Module #7: Capstone Project
  - [ ] Discussion with open-ended practice questions?
    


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
    - [ ] Discussion with open-ended practice questions?

  - [ ] Module #3: Master Worker independent tasks
    - Data Locality
    - TODO: 
      - [ ] Come with narrative
      - [ ] Develop simulator
      - [ ] Discussion with open-ended practice questions?

  - Module #4: Workflows
    - TODO: 
      - [ ] Come with narrative (update existing narrative)
      - [ ] Add mixed parallelism (data- and task-)
      - [ ] Develop simulator (update existing simulator?)
      - [ ] Discussion with open-ended practice questions?
 