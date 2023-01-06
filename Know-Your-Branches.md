This repository uses a bunch of branches, which contain some information about what's going on. The main branch is `release` which contains the stable code which will most probably work on all the supported platforms without an issue. Then we have a bunch more branches and folders and they go like this,

* `bugfix/`: This is a folder and may contain a bunch of bug-fixing branches, dedicated to a single bug.
* `hotfix/`: This is a folder and may contain a bunch of hot-fixing branches.
* `feature/`: This is a folder and may contain a bunch of feature implementations.
* `backup/`: This is a folder and will contain multiple branches with different backups of the repository. This is used if we're removing something important from the repository and if we might need it in the future.
* `platform/`: This is a folder and contains platform-specific implementations. This folder is mainly used when adding support for a new platform.
* `quickfix/`: This is a folder that contains quick fixes that don't need a formal issue or anything else. For dumb issues that we make as hoomans...
* `cleanup`: This is a single branch and is used when doing maintenance things on the codebase.
* `dev`: This is the main development branch. This is where we actively develop things before finally merging into `release`.