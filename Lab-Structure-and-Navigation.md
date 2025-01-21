# Lab Structure and Navigation

As the Copilot development scenarios have become more numerous and varied, it has become necessary to add more lab "paths" and variations. This page is a guide to how we structure the labs and navigation in light of these variations.

## Paths, labs, exercises, and steps

Copilot Camp "paths" are similar to paths in a real camp, in that they are sequences of labs (places) you can visit as you enjoy Copilot Camp. Each lab has a prefix (such as "E" for Extend, "B" for Build, etc.) and a sequence number, beginning with 0. Lab 0 in any path is for setup, and labs starting at 1 guide the student through building a solution. Numbered exercises within each lab and steps within each exercise allow tracking progress, reporting problems, and asking for assistance. For example, a student may say, "I need help with lab B3 Exercise 2 Step 5" so it is easy to identify what they're asking about. 

   * Labs are a logical set of exercises, and the solution should be in a known, working state at the completion of each lab.
       * each lab builds on the knowledge provided in the previous labs
       * each lab may also build on the solution from the previous lab, such as adding new features to the code from the previous lab

     Where applicable, a solution folder should be provided with the code at the end of each exercise. These files are found under /src/&lt;path-name&gt;/&lt;lab-name&gt;. In general, labs should be short enough for an average student to complete within 20-30 minutes.

   * Exercises are a logical set of steps related to accomplishing a particular goal, such as developing a web service or updating app package files

   * Steps are short enough to allow reporting of progress or an issue. For example, if the student will update 3 parts of an app package, there should be 3 steps so you can easily communicate something like, "I think you skipped Exercise 2 Step 4".

## Branching and alternatives

The following scenarios need to be addressed to provide for parallel paths and alternative labs.

### Related paths and Multiple languages

An example of this would be a set of 