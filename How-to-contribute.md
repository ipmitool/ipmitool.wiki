# NB: DO NOT CREATE A NEW PULL REQUEST WHEN YOUR PREVIOUS ONE GOT A REQUEST FOR CHANGES!
Read below on how to deal with that situation!

***

There are several ways you can contribute:

# 1. Filie an [issue](/ipmitool/ipmitool/issues) for a bug/problem/feature
 * Be as descriptive as you can. Don't assume anyone knows your setup or can read your mind.
   Attach diagrams, code snippets, log outputs, whatever may help in understanding and reproducing your problem;
   Please pretend you're explaining your problem to someone not familiar with IPMI. Explain why you think what you
   experience is a problem. Provide references to IPMI specification and exact excerpts that back your point of view.
 * If you know a workaround, describe it as well;
 * If you've conducted some investigation/analysis after originally filing the issue, write it down by editing your original post (preferred) or in a comment.

# 2. Contribute the changes

The changes may be submitted directly to the github project.
Even if you're familiar with the process for other projects, please read on
for the details and requirements for ipmitool.

## Prerequisite checklist
* Please, read [[Coding Standards]] before you start;
* The following text assumes you know how to *commit, merge, amend, rebase, squash,* and *push* things, so please get familiar with `git`. There are [lots](https://lmgtfy.com/?q=git+howto) of good resources for that, here is just one [example](https://githowto.com/) that I personally like most;
* Please thoroughly read [this](https://www.burntfen.com/2015-10-30/how-to-amend-a-commit-on-a-github-pull-request) article on making changes to your own commits and pull requests;

## Commit preparation rules
* Changes per commit should be as small as possible. One gigantic diff is hard to review and it will be hard for you to adjust/fix things in it as well;
* Do not mix different changes in one commit. That is, don't change logic/algorithm AND formatting in one commit. Do that in two steps unless formatting is changed in exactly the same code that you're changing. That is, don't refactor formatting *around* the code you're changing in the commit. Do that in a followup commit;
* If you rename/move a file, don't change it in the same commit. Otherwise history tracking will be broken. Rename/move first, change afterwards;
* Each commit message must be in the following format:

  ```
  $short_description

  $long_description

  Resolves <or "Partially resolves"> ipmitool/ipmitool#<issue>
  Signed-off-by: Your Name <your@email>
  ```

  You only need to specify one - either "Resolves" or "Partially resolves", depending on what the commit does.
  You may omit the `Resolves` line if your commit is not related to any existing issue
  and is simple enough to describe the reasoning inside the $long_description or even in $short_description.

  For $short_description use an imperative form ("Add a new feature", "Fix the ominous bug") and try
  to follow the [50/72 formatting](https://stackoverflow.com/questions/2290016/git-commit-messages-50-72-formatting).
  Please also mention the subsystem you're changing, e.g. "fru: Fix multirecord area decoding" or
  "lanplus: Fix MD5 calculation";

  **NB:** Please in the description don't just repeat the commit's diff in English, explain *why* you
  introduce the changes. *What* you do is more or less obvious from the diff, but the motivation for the change
  and explanation of your approach to the solution is sometimes a mystery for reviewers and future developers,
  or may become such over time. Please show some respect and care towards present and future maintainers
  of your code, explain your decisions in as many details as you can. Please don't rely on the explanation or
  comments given in the associated issue because the link between the commit and the issue may get
  broken over time (e.g. if the repository is moved away and the original issue tracker ceases to exist).

## Making the changes

* Create a fork on GitHub and clone it to your machine
* Add an `upstream` remote to your clone"
  ```
  git remote add upstream https://github.com/ipmitool/ipmitool.git
  ```
* Create a branch for your changes, use `bugfix/<issue>-<short-descr>` as the name for your branch. If you're
  submitting a new feature, then use `feature/<issue>-<short-descr>` instead. The `<issue>` part stands for
  the ID of the associated  GitHub issue:      

  ```
  git checkout -b bugfix/123456-fix-broken-something
  ```

* Make changes to your branch and commit them using

  ```
  git commit --signoff
  ```

* Push the branch back to your fork on GitHub:

  ```
  git push -u origin bugfix/123456-fix-broken-something
  ```

* Test that you can fast-forward merge your changes to upstream `master`:

  ```
  git co -b upstream-master upstream/master
  git merge --ff-only bugfix/123456-fix-broken-something
  ```

* **Rebase** your code if necessary. Do **NOT** merge upstream `master` into your branch and do NOT
  create any other sort of 'Update to master' commits:

  ```
  git fetch upstream/master
  git co bugfix/123456 # this is your branch you want upstream to pull from
  git rebase -i upstream/master
  ```

  During the interactive rebase you may drop unneeded commits, reorder commits, or squash (group) them together.
  If there are any conflicts with upstream `master`, you will be able to resolve them at this step.

  Then update your branch:

  ```
  git push -f
  ```

* Create a pull request from your branch to the `master` branch of the original project
  using GitHub web interface

* **IMPORTANT:** If you (or a reviewer) have found and fixed a bug, don't push a separate commit (and of course **DO NOT** create a new branch and a new pull request!), do an amend or fixup, then do `git push -f` to the same branch. Please refer to this [article](https://stackoverflow.com/a/179147/1286717) on StackOverflow for details on how to modify commits in your local repository.

# 3. Support/help other users

Answer questions, code reviews etc.; These are or might be your users as well.

# 4. Test IPMI tool

Perform `ipmitool` tests on your hardware in some specific setups.