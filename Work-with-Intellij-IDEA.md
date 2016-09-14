Lessons learned:
 - The generated source files in some target directories weren't included in the source paths, leading to tons of build errors. To fix it, use sbt to build the project first, then check the directories in which code is generated as ``source'' project/modules subtab.   


A better approach:
 - (Learned from stackoverflow) generate .iml file using [sbt-idea](https://github.com/mpeltonen/sbt-idea) plugin. ``sbt clean'' before rebuild in Idea. 