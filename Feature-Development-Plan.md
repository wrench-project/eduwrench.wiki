This Wiki page describes features that should be implemented in EduWRENCH to improve user experience and/or software maintainability. **The descriptions below are not 100% specified / clear, and design choices will have to be made (and entered in this page if relevant)**

## Short-term features

These are to be implemented over the course of a semester (e.g., as part of a capstone project). There are loosely sorted by increasing order of difficulty / amount of work. 


#### Simulation button should be disabled until output is available

  - This is more of a bug fix, but it's annoying for some simulations that take a little bit of time to run
  - This has already been implemented for the simulations in some modules, for instance the C.2 module. This should be generalized and applied to all simulations. 


#### Reveal content only when logged in

  - If a user has not logged in, then some parts of the content should not be accessible. Instead a "please log in" message should show up. This should include all simulations and practice questions, and perhaps other parts of the content
  - A simple component/function/whatever should be created to allow the above and do essentially a big if-then-else to either show the relevant content or show the "please log in message". This is already implemented for the simulation activities (see the `auth == true ?` ternary operator in the code of all tabs that include a simulation activity).
  - The goal is that it becomes easy to modify a tab's code to include/exclude whole sections of content based on whether the use is logged in or not

#### Tab URLs
 
  - We haven't been able to figure out (yet) how to include hyperlinks to tabs instead of to overall modules. This would be useful and improve user experience.
  - This was not possible with older versions of Gatsby (as far as we know), but perhaps later versions can make this possible. To investigate! (Noting that upgrading to a later Gatsby may break our current implementation, which would then require more development)

#### Module explorer

  - It would be great for the site to include a visualization of the modules as a graph with dependency arrows, and tooltips that pop up when hovering, so that users get a sense of the whole content at a glance
  - This would replace the "Modules" page (which for now just shows the same Module list as the EduWRENCH homepage)
  - A likely good drawing library to use to do this would be [Cytoscape](https://js.cytoscape.org/).

#### Batch scheduling module in the browser

  - Module C.1 is a bit different, as the user must start a local docker container in which the simulation runs
  - Currently, the instructions say that the user should connect to a local web page (i.e., http://localhost:xxxx/) to see the simulation activity, which is a bit clunky
  - Instead, it would be great for the simulation activity to run in the browser, integrated with the EduWRENCH Web page
  - If no container is started, then some "start your container!" message should be displayed
  - There may be technical difficulties here, but in principle it should work
  - This will then make it possible to update the simulation counts in the database since the JavaScript front end will be able to place requests to the backend server like for all other simulation activities. 

#### Logging in using CI logon in addition to Google Sign in

  - Currently, the only way to log in to the site is by using a Google account
  - It would be useful (and more professional) to also allow logging in using [https://www.cilogon.org/](https://www.cilogon.org/)
  - This requires exploring the cilogon API and understanding how it could be integrated with the EduWRENCH source

#### Workflow Visualization

  - Module D.1 shows images of a workflow. This is totally hard-coded for now, and a true visualization would be great. 
  - This is not necessarily critical for this pedagogic module, or for EduWRENCH, but would be broadly useful for all kinds of users. The idea is to have a JavaScript widget that takes in a .json workflow description file in the [WfCommons format](https://wfcommons.org/format). 
  - This could be a very large project/effort, that should absolutely reuse existing JavaScript viz library/tools. For instance, [Cytoscape](https://js.cytoscape.org/) could be a good candidate.
 


---

## Longer-term, more ambitious ideas that would require more time/people/funding more likely

- Suggested by Thomas Fahringer: Make it possible to "keep" the results from a previous simulation invocation, so that one can compare with new simulator invocation results  (e.g., "side by side").

- Professor log in to customize content for a particular course