We have two "long-lived" branches on this project: `master` and `dev`.

The `master` branch tracks code which can be deployed to production. You cannot create commits on the master branch directly, you may only merge code from the `dev` branch into `master` in order to create new production-ready code, and you must do so through a Pull Request.

The `dev` branch tracks code which is being worked on in order to go into production. That means that in-between production releases, all code will be tracked and tested on the `dev` branch. However, you also cannot make commits on the `dev` branch directly. In order to get code onto the `dev` branch, you must create a Pull Request from a `feature` branch.

`feature` branches are the branches you will make commits in. To create a `feature` branch, you must branch off the `dev` branch, and name your feature branch in accordance with the issue that you are working on. For example, for issue #72 title "Fix webpage color", your feature branch will be called `feature/72-fix-webpage-color`. When you are done coding, you can create a pull request from your `feature` branch to the `dev` branch.