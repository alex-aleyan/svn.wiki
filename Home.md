Getting Started - follow (this](https://www.tutorialspoint.com/svn/svn_environment.htm) link but replace 
this: ```[root@CentOS svn]# svn import -m 'Create trunk, branches, tags directory structure' /tmp/svn-template/ ```
with this: ```svn import /tmp/svn-template http://127.0.0.1/svn/admin_repo -m 'Create trunk, branches, tags dir structure' ```