As the Copilot development scenarios have become more numerous and varied, it has become necessary to add more lab "paths" and variations. This page is a guide to how we structure the labs and navigation in light of these variations.

## Paths, labs, exercises, and steps

Copilot Camp "paths" are similar to paths in a real camp, in that they are sequences of labs (places) you can visit as you enjoy Copilot Camp. Each lab has a prefix (such as "E" for Extend, "B" for Build, etc.) and a sequence number, beginning with 0. Lab 0 in any path is for setup, and labs starting at 1 guide the student through building a solution. Numbered exercises within each lab and steps within each exercise allow tracking progress, reporting problems, and asking for assistance. For example, a student may say, "I need help with lab B3 Exercise 2 Step 5" so it is easy to identify what they're asking about. 

   * Labs are a logical set of exercises, and the solution should be in a known, working state at the completion of each lab.
       * each lab builds on the knowledge provided in the previous labs
       * each lab may also build on the solution from the previous lab, such as adding new features to the code from the previous lab
       * each lab is a single page in the **/docs/pages/&lt;path&gt;** folder

     Where applicable, a solution folder should be provided with the code at the end of each lab. These files are found under /src/&lt;path-name&gt;/&lt;lab-name&gt;. In general, labs should be short enough for an average student to complete within 20-30 minutes.

   * Exercises are a logical set of steps related to accomplishing a particular goal, such as developing a web service or updating app package files

   * Steps are short enough to allow reporting of progress or an issue. For example, if the student will update 3 parts of an app package, there should be 3 steps so you can easily communicate something like, "I think you skipped Exercise 2 Step 4".

## Editing the navigation

   * Labs and paths are part of the mkdocs global navigation. To edit this, modify the **/mkdocs.yml** file
   * Exercises are H2 tags within a lab file
   * Steps are H3 tags within a lab file, and end with a &lt;cc-end-step&gt; control [as explained here](https://microsoft.github.io/copilot-camp/pages/test/)

## Branching and alternatives

The following scenarios need to be addressed to provide for parallel paths and alternative labs.

### Related paths and Multiple languages

In some cases, several paths may be related, such as building low-code agents with the agent builder vs. SharePoint vs. Copilot Studio. Each of these is still a distinct path and, while the names and prefixes may be similar to make that clear, each such path should have its own top-level navigation and /src folder.

This includes multiple languages. For example, if there are "Build" paths (custom engine agents) in TypeScript and in .NET, each should have its own name, prefix, and /src folder.

If the same content is needed in more than one path or lab, such as conceptual details that are the same for multiple languages, use include files so there is only one copy. 

### Alternative labs

In some cases there will be alternative labs within a path. An example of this is planned in the Extend ("E") path, where there are 3 ways to do authentication (OAuth with manual setup, OAuth with Teams Toolkit setup, and SSO). In this case the alternatives should share a lab number to make the sequence clear, along with a lower-case letter for each alternative such as:

   * E6a - Entra ID SSO
   * E6b - OAuth with Teams Toolkit and Entra ID
   * E6c - OAuth with manual setup (the original E6 lab is renamed)

When there are alternative next steps, the normal "Next" button is replaced with an explanation of the choice and a button for each one. (NOTE: This will require updating the "Next" button code which currently assumes a single sequence of labs)

### Bonus (optional) labs

In some cases there are optional labs that can be skipped. These are referred to as "bonus" labs because you don't have to do them, but if you do it's a bonus. Bonus labs should be numbered with the normal sequence numbers, but clearly marked as optional with an explanation and "Next" button at the top of the optional lab.
In the case of the Extend path, the "bonus" lab EB would become Lab E6 since, though it builds on lab E4, it is logical to include it after Adaptive cards (E5) due to the logical sequence of adding adaptive cards after creating the agent. In any case students would always be able to follow the sequence numbers in order and find success.

The resulting Extend path then looks like this:

   * E0 - Setup
   * E1 - First declarative agent
   * E2 - Build an API
   * E3 - Add a declarative agent and API plugin
   * E4 - Enhance the API and plugin
   * E5 - Add adaptive cards
   * E6 - (optional) - Add a Graph connector (formerly lab EB)
   * E7a - Add authentication with Entra ID SSO
   * E7b - Add authentication with OAuth and Teams Toolkit
   * E7c - Add authentication manually with OAuth

## Renaming and broken links

We should make every effort not to break links to the first lab in a path, since these are most likely to be linked to. However due to the dynamic nature of Copilot, it may not be possible to avoid renaming labs within a path.

Telemetry links and step completion controls should also be updated when labs are renamed.

## TO DO LIST

   * Update "Next" buttons to allow for alternatives. This likely means adding web controls for each button rather than automatically generating the button at the end of each lab because there's no way to know which one is next.
   * Update E path with new structure
   * Set up a staging site (or site/repo for each path) for testing and review
