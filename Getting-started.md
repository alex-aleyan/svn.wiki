### Setting up an SVN repo:
- Getting Started - follow [this](https://www.tutorialspoint.com/svn/svn_environment.htm) link but replace \
orig: ```svn import -m 'Create trunk, branches, tags directory structure' /tmp/svn-template/ ``` \
new: ```svn import /tmp/svn-template http://127.0.0.1/svn/admin_repo -m 'Create trunk, branches, tags dir structure' ```

### Clonng an SVN repo:
- To check out the repo: ```svn checkout http://127.0.0.1/svn/admin_repo --username=admin```
- Show info:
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
- Create a file and check the repo status:
  ```
  [admin@localhost trunk]$ touch helloworld.txt
  [admin@localhost trunk]$ svn status
      ?       helloworld.txt
  ```
- Add **helloworld.txt** to svn's pending change-list:
  ```
  [admin@localhost trunk]$ svn add helloworld.txt 
    A         helloworld.txt
  ```