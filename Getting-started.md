### Setting up an SVN repo:
- Getting Started - follow [this](https://www.tutorialspoint.com/svn/svn_environment.htm) link but replace \
orig: ```svn import -m 'Create trunk, branches, tags directory structure' /tmp/svn-template/ ``` \
new: ```svn import /tmp/svn-template http://127.0.0.1/svn/admin_repo -m 'Create trunk, branches, tags dir structure' ```

### Clonng an SVN repo:
- To check out the repo: ```svn checkout http://127.0.0.1/svn/admin_repo --username=admin```