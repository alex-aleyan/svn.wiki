### Setting up an SVN repo:
- See [this_link](https://github.com/alex-aleyan/linux_wiki/wiki/SVN) for SVN Server setup
- Getting Started - follow [this](https://www.tutorialspoint.com/svn/svn_environment.htm) link but replace \
orig: ```svn import -m 'Create trunk, branches, tags directory structure' /tmp/svn-template/ ``` \
new: ```svn import /tmp/svn-template http://127.0.0.1/svn/admin_repo -m 'Create trunk, branches, tags dir structure' ```

### Setup
- To add a shortcut to **Repository Browser** on windows - create a shortcut and use this format: ```"C:\Program Files\TortoiseSVN\bin\TortoiseProc.exe" /command:repobrowser /path:"svn:<SVN URL>"```

### SVN Intro:
- To **clone** a repo: ```svn checkout http://127.0.0.1/svn/admin_repo --username=admin```
- Show repo info:
  ```
  [admin@localhost admin_repo]$ svn info
      Path: .
      Working Copy Root Path: /home/admin/svn_repos/admin_repo
      URL: http://127.0.0.1/svn/admin_repo
      Repository Root: http://127.0.0.1/svn/admin_repo
      Repository UUID: a167d2ae-81c5-4738-a17d-7886fa198f30
      Revision: 1
      Node Kind: directory
      Schedule: normal
      Last Changed Author: admin
      Last Changed Rev: 1
      Last Changed Date: 2020-09-03 16:25:36 -0400 (Thu, 03 Sep 2020)
  ```
- Create a file and check file **status**:
  ```
  [admin@localhost trunk]$ touch helloworld.txt
  [admin@localhost trunk]$ svn status
      ?       helloworld.txt
  ```
- Add the file to svn's **pending change-list** (similar to git's staging-area):
  ```
  [admin@localhost trunk]$ svn add helloworld.txt 
    A         helloworld.txt
  ```
- Commit the changes to the SVN Server (git's commit+push)
  ```
  svn commit -m "initial commit: added helloworld.txt"
  ```
- Pull the latest changes from the SVN Server:
  ```
  svn update
  ```
- Merge SVN Commit Versions (not sure):
  ```
  svn merge -r 4:3 helloworld.txt
  ```
- Tag a revision (remember this is trunk based development and all code in trunk is working/happy):
  ```
  svn copy --revision=4 trunk/ tags/basic_array_operations
  ```
