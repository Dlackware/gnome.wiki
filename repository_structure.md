# Repository structure

## Script repositories

There are two of them. The systemd repository https://github.com/Dlackware/systemd is the basement for the Gnome build scripts https://github.com/Dlackware/gnome. They contain:

1. Build scripts (based on SlackBuilds' templates)
* Release related files (files that can differ for every release), like compile order with the order in which the packages are built

All scripts are categorized into slackware groups ("a/", "ap/", "d/" and so on) and some additional ones for new scripts (for example, "gnome/" group).

Release branching model is used for both script repositories. 

## Build system

There is also a third repository with help scripts (https://github.com/Dlackware/dlackware). For this repository the feature branching model can be used.