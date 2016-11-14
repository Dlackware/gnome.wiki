# Script repositories

There are three of them:

1. PAM: https://github.com/Dlackware/pam
2. systemd: https://github.com/Dlackware/systemd
3. Gnome itself which depends on the previous two: https://github.com/Dlackware/gnome

Each of this contains:

* Build scripts (based on SlackBuilds' templates)
* Release related files (can differ for every release), like "compile order" files with the order in which the packages are built

Release branching model is used for both script repositories. 

# Build system

There is also another repository with help scripts (https://github.com/Dlackware/dlackware). For this repository the feature branching model is used.