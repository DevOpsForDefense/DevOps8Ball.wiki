The DevOps 8 Ball is a small project put in place as an experiment to see if we can create a hands on demonstration for the DevOps for Defense meetup.  The idea is to create an app that allows the user to enter a question, "shake", and get a response back.  Responses will be randomly selected.  Each response is either one of the "standard" Magic 8 Ball responses or some quote or quip from an Agile or DevOps related publication or presentation.  If the response is from a DevOps resource, a link to the source should be provided.  In the end, it should serve as a fun front end for a recommended reading/watch list for the end user.

# Dog Fooding
We will try to eat our own DevOps dog food as we create this project.  Honestly, it probably isn't fair to say "we" at this point, because I'm probably the only contributor.  But maybe someone else from the meetup will volunteer to join in.  Hopefully it will be fun. 

## Project Tracking
We are constrained to using free project tracking solutions.  To start things off, we'll try to use the built-in GitHub tools.  We'll be doing a continuous flow Agile approach using a Kanban board to track our work.  We'll only use a simple 4 column board for now with columns titled To Do, Ready, In Progress, and Done.  We won't attempt Scrum, which is probably good because the GitHub tools really don't support Scrum and Sprint planning very well based on what I've seen so far.  Perhaps we'll do an experiment later that attempts to use Scrum.

## MVPs and Goals
To plan work, we will try to employ a Lean Startup methodology.  We will define a hypothesis, create Minimum Viable Products to test the hypothesis, collect data from the MVP, and see if we learn something as we attempt to confirm or bust our hypothesis.
We will manage the definition of our Minimum Viable Products and associated goals as a living document.
[MVP Page](https://github.com/DevOpsForDefense/DevOps8Ball/wiki/MVPs)

## Continuous Delivery
We will start with "trunk-based" development using GitHub as our Software Configuration Management (SCM) tool.  Initially, when we commit & push we should target MASTER.  Later we'll explore branching and pull requests.  We will start development using Java.  I choose Java because it is currently my most comfortable implementation language and because I really want to support diverse environments.  I will be using a Windows 10 laptop for development.  We'll setup one of 3 Raspberry Pis running Ubuntu MATE to host a Jenkins-based Continuous Delivery pipeline.  The 2nd Raspberry Pi will either be an extension of the pipeline (e.g. SonarQube or Slave build server) or an operations target...not sure what yet, maybe an Android target or maybe a container.  The 3rd Raspberry Pis will be our Ubuntu MATE target, perhaps with both a "native" and a web-based front end.  We will use Gradle as our build tool.  We will setup some open source automated quality assurance.  We will use JUnit for unit tests and Cucumber for automated acceptance tests (e.g. Behavior Driven Development).  Documentation will be produced using JavaDoc (or maybe Doxygen...we'll see).

## Summary
Well, that gives us a starting point.  We will change things along the way based on the experiments we define.  Hopefully the actual complexity of the DevOps 8 Ball will remain very low.  The real purpose of the project is to focus on the flow through the Continuous Delivery pipeline (DevOps 1st Way), establishing and analyzing feedback (DevOps 2nd Way), and performing experiments (DevOps 3rd Way).  Along the way, we'll make sure to have a little fun and touch on attributes of high performance teams as identified by the DevOps Research Association's State of DevOps report.  We'll see how it goes, and adjust along the way as needed.

## Join Us
https://www.meetup.com/DevOps-for-Defense/

