## Features to implement in the short term

Below are short descriptions of desirable features to be implemented in the EduWRENCH Web site. The are loosely sorted by decreasing important/priority. A lot of the features below require the development of a "user database" in which we store all kinds of information regarding past usage of the site by users. **The descriptions below are not 100% specified / clear, and design choices will have to be made (and entered in this page if relevant)**

#### Better practice question widgets:

  - Rather than just having the user click to reveal the answer, some practice questions should provide a way (text box or radio button depending on the case) for the user to enter a possible answer as well as a button called something like "give up and reveal answer".
  - The "practice question component" should thus make it possible to do the above for some practice questions, while for other doing just the current "reveal the answer" approach.
  - Input to the component, if doing the new approach, should include a way to encode the correct answer (e.g., a numerical range, an list of options indicating the correct one).
  - If the user entered something valid, it would be nice to see some "congratulations" message of some kind
  - All this should be stored in a database so that we remember what has been done and mark it on the page in some fashion


#### Reveal content only when logged in

  - If a user has not logged in, then some parts of the content should be be accessible and instead of "please log in" message should show up. That should include all simulations and practice questions.
  - A simple component should be created to allow the above and do essentially a big if-then-else to either show the relevant content or show the "please log in message"


#### Collecting user feedback

  - For logged in users, we should collect "satisfaction feedback":
    - For each simulation, after it's been executed some number of times (like 2), have a pop up with a question asking about the level of usefulness of the simulation.
    - At the end of each tab, if feedback hasn't been provided yet, have a little "feedback zone" with  a few questions
       - How useful did they find the modules in learning the topic?
       - Rate the quality of the modules? ...
       - Provide constructing comments to improve the content
     - Random pop up after you've used the site a little bit (to be defined) to ask about the user:
       - are you using this for "as course assignments, for self-learning, or other."
       - are you a student/professor/other?
       - anything you want to tell us?
   - All the above needs to be stored in a database, so that we don't ask users the same thing over and over

#### Custom user information

  - If a user is logged in, we will collect in a database information about what that user has done:
    - Whatever is mentioned in the above proposed enhancements
    - Whether tab was visited or not (show green check-mark on list of modules perhaps)
    - For each tab:
       - Number of Simulations ran
       - Number of revealed practice question answers
         - Number of give ups
         - Number of "correct"

#### Add a page about "user feedback"

  - This page should display summary statistics from the user database
     - Number of studentss /  Number of profs /
     - usage throughout time etc.
     - for each module: rank the quality

#### Simulation button should be disabled until output is available

  - This is more of a bug fix, but it's annoying

#### Batch scheduling module in the browser

  - Use starts local docker as usual
  - But the terminal runs in the browser integrated in the Web page rather than in a separate tag
  - If no container is not started, then print "start your container!"
  - Makes it possible to deal with usage statistics by having the front-end JS call the database...

---

## Longer-term, more ambitious ideas that would require more time/people/funding more likely

- Suggested by Thomas Fahringer: Make it possible to "keep" the results from a previous simulation invocation, so that one can compare with new simulator invocation results  (e.g., "side by side").

- Professor log in to customize content for a particular course