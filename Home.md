## About

`ipmitool` provides a simple command-line interface to IPMI-enabled devices through various interfaces, such as IPMIv1.5 or IPMIv2.0 LAN, FreeIPMI, OpenIPMI, Serial, USB, Linux/Solaris kernel driver, and even OpenBMC d-bus.

## How to compile IPMItool from the source

```bash
./bootstrap
./configure
make
make install DESTDIR=/tmp/package-ipmitool
```

## How to get support?

### Mailing-list

Mailing-list is a good place to ask questions and eventually get help. Also, it might be a good place to get a code review. However, mailing-list doesn't serve for tracking issues and patches. Therefore, for all bugs and improvements, file an issue with [GitHub](https://github.com/ipmitool/ipmitool/issues)

### File an issue with [GitHub](https://github.com/ipmitool/ipmitool/issues)

Unlike mailing-list, bugs and patches can be tracked this way. Please, attach output from ipmitool as well, if applicable, to demonstrate/point-out issue. If you have created a patch to address the issue, please *DO NOT* copy and paste it into the issue description or comment, use file attachments instead or better yet create a pull request. The latter makes reviewing your patch especially convenient.

### Contact your vendor

What has my vendor to do with IPMI tool? Well, vendor sold you server with (specific and proprietary) implementation of IPMI. Also, vendor has access to manpower, know-how about their IPMI stack implementation and servers to test at. Think of it as a customer service, because it is.

## How to contribute

There are several ways you can contribute:

#### File an [issue](/ipmitool/ipmitool/issues) for a bug/problem/feature
 * Be as descriptive as you can. Don't assume anyone knows your setup or can read your mind.
   Attach diagrams, code snippets, log outputs, whatever may help in understanding and reproducing your problem;
 * If you know a workaround, describe it as well;
 * If you've conducted some investigation/analysis, write it down by editing your original post (preferred) or in a comment.

#### Contribute the changes
 * Please, read [[Coding Standards]] before you do!
 * Changes per commit should be as small as possible. One gigantic diff is hard to review and it will be hard for you to adjust/fix things in it as well;
 * Do not mix different changes in one commit. That is, don't change logic/algorithm AND formatting in one commit. Do that in two steps;
 * If you rename/move a file, don't change it in the same commit;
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
   and explanation of your approach to the solution is sometimes a mystery (or may become such over time) for
   reviewers and future developers. Please show some respect and care towards present and future maintainers
   of your code, explain your decisions in as many details as you can.

 * Then there are two ways to go:
   * Create a pull request:
     * Create a fork on GitHub and clone it to your machine
     * Create a branch for your changes, use `bugfix/<issue>` as the name for your branch. If you're
       submitting a new feature, then use `feature/<issue>` instead. The `<issue>` part stands for
       the ID of the associated  GitHub issue:      

       ```
       git checkout -b bugfix/123456 
       ```

     * Make changes to your branch and commit them using

       ```
       git commit --signoff
       ```

     * Push the branch back to your fork on GitHub:

       ```
       git push -u origin bugfix/123456
       ```

     * Test that you can fast-forward merge your changes to upstream `master`:

       ```
       git co -b usptream-master upstream/master
       git merge --ff-only bugfix/123456
       ```

     * Rebase your code if necessary. Do NOT merge upstream `master` into your branch and do NOT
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
     * If you (or a reviewer) found and fixed a bug, don't push a separate commit. Instead, do a fixup (join the fix
       with the original commit using `git commit`, `git rebase -i`) in your local repo, then do `git push -f` to the
       same branch.

   * Submit a patch:
     * Clone the [original](https://github.com/ipmitool/ipmitool) project with git:

       ```
       git clone https://github.com/ipmitool/ipmitool.git
       ```

     * Create a branch for your changes, use `bugfix/<issue>` as the name for your branch. If you're
       submitting a new feature, then use `feature/<issue>` instead. The `<issue>` part stands for
       the ID of the associated  GitHub issue:

       ```
       git checkout -b bugfix/123456
       ```

     * Make your changes to the new branch and commit them using

       ```
       git commit --signoff
       ```

     * Make sure that your branch doesn't contain 'follow up' commits, squash them together with the original commits;
     * Generate patch with git while on your new branch:

       ```
       git format-patch origin/master
       ```

     * Attach the created patch file to the associated issue (preferred) or send it to the mailing list

####  Support/help other users

Answer questions, code reviews etc.; These are or might be your users as well

#### Test IPMI tool

## Links
* [[Coding Standards]]
* [[Tips]]
* [[Howto Create Release Tar Bundle]]