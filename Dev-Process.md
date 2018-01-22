**1. Create a new branch for your work**

   * If it is for a story on Trello, then, the branch name should  
     be based on the Trello Card ID prefixed with `feature/`, e.g.

         feature/330-show-user-profile-after-login

   * If it is tests for a story on Trello, and the feature has already  
     been implemented, then it should be based on the Trello Card ID  
     prefixed with `test/`, e.g.

         test/330-show-user-profile-after-login

   * Otherwise, it should be prefixed with `chore/` and followed with  
     a minimal descriptive label of the work, e.g.

         chore/fix-building-of-typescript-project

   * The part of the branch identifier after the prefix should match:

     ```js
     /[a-z0-9]([a-z0-9]-)*/
     ```

**2. Implement the branch**

   * Break down your commits so that ideally they only cover one  
     subdirectory of a repo per commit.

   * If you are like @tav, then you might want to use the affected  
     subdirectory (up to 2 deep) or file, if only a single top-level  
     file was affected, as the prefix, followed by the change in the  
     present tense for your commit message, e.g.

         service/ui: add dependency analysis of templates

   * If working together with QA, then have the tester/automator write  
     their tests in a `test/<trello-card-id>` branch, and rebase off of  
     each other's work as you go.

**3. Once you're happy with the work, then prepare it for Code Review**

   * Make sure you are up to date with the latest `master` by   
     rebasing your branch on top of it. Squash your commits where  
     appropriate.

   * Run tests locally to catch any potential errors early.

**4. Create a Pull Request**

   * Use the branch id as the title for the Pull Request, e.g.

         feature/330-show-user-profile-after-login

   * Write a decent overview of the changes in the Pull Request  
     description as this will serve as documentation that can be  
     referenced by the rest of the team.

   * If CI is set up for the repo and it fails on your Pull Request,  
     then go back to step 2.

   * Attach your Pull Request to the Trello Card if it is for a story.

**5. Get someone to do a Code Review**

   * Where possible, CI should catch any stylistic issues, e.g. by  
     using an automated code formatter, etc. Thus Code Review should  
     be more about ensuring the code works as intended and minimises  
     the introduction of technical debt.

   * If the reviewer suggests any changes, then incorporate the  
     suggestions as appropriate.

   * Otherwise, the reviewer should approve the pull request and  
     merge it into `master`.
