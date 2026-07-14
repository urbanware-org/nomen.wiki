# ***Nomen*** <img src="https://raw.githubusercontent.com/urbanware-org/nomen/master/nomen.png" alt="Nomen logo" height="48px" width="48px" align="right"/>

**Table of contents**
*   [Important notice](#important-notice)
*   [Maintenance mode](#maintenance-mode)
*   [Components](#components)
*   [Useless facts](#useless-facts)

----

## Important notice

> [!WARNING]
> Please use this tool and all of its components with care to avoid **data damage** or **loss** as improper use (e.g. modifying files inside system directories) will **corrupt your system**!

Before actually renaming files, it is **strongly recommended** to **simulate** every rename process first to check which files would have been renamed. As a matter of fact, there is **no** function to undo the changes done by any of the tools, so you should be aware of what you are doing. If not, do **not** use this tool.

All components, with the exception of the *Nomen Directory Name Space Modifier* (`nomen-dirspace`), provide the `--simulate` command-line argument for that purpose.

[Top](#)

## Maintenance mode

As of May 2026, *Nomen* has transitioned into maintenance mode, which indicates that no further features or enhancements will be introduced in the future.

Despite this, the project **continues to be actively maintained**, with necessary **bugfixes**, **updates** and **compatibility upgrades** provided as needed.

[Top](#)

## Components

### *Nomen Directory Name Space Modifier*

The **directory name space modifier** is a simple tool that removes leading, trailing as well as duplicate whitespaces from directory names or inserts and removes spaces next to punctuation characters.

### *Nomen File Extension Case Converter*

The **file extension case converter** converts the case of file extensions either to lowercase, title case or uppercase.

### *Nomen File Extension Renamer*

The **file extension renamer** adjusts differently spelled file extensions from files of the same file type to get consistent extensions.

### *Nomen File Name Case Converter*

The **file name case converter** converts the case of the base name of files either to lowercase, title case, uppercase or a user-defined mixed case.

This component also comes with a feature that allows using config files to convert the case of certain strings always to lowercase, title case, uppercase or a user-defined mixed case, no matter which target case was given.

### *Nomen File Name Modifier*

The **file name modifier** is a basic component that adds, removes or replaces a user-defined string inside the base name of files.

### *Nomen File Renamer*

The **file renamer** renames the base name of files based on the name of the directory where the files are stored in and adds a unique numeric ID.

This component comes with different rename modes (e.g. to keep the files in chronological order) and also allows to exclude files and directories using an exclude pattern which supports wildcards as well as regular expression syntax. For details see the corresponding documentation of [*Python* 2](https://docs.python.org/2.7/library/re.html?highlight=regex#regular-expression-syntax) (outdated) or [*Python* 3](https://docs.python.org/3/library/re.html).

[Top](#)

## Useless facts

### Miscellaneous

*   The first version uploaded on this *GitHub* repository was *Nomen* 2.3.5 built on April 14<sup>th</sup>, 2018.
*   Before uploading, the project has neither been changed nor even touched for almost two years.

### History

A few years ago, a buddy asked me if it would be possible to develop a tool that consistently renames files based on the directory name they are stored in. So, I wrote an application called *AutoRename* exactly for that purpose.

It simply renamed each file inside a directory using the directory name, a separator and a consecutive number, to keep the files in chronological order. Quite some people used it to rename and organize their picture files within a few seconds (at least for those files they did not want to rename manually).

The project worked fine, but I did not like the facts that it could not be used for scripting purposes and that it was only running on *Windows* operating systems. Due to this, I decided to redevelop the tool.

So, *Nomen* (Latin for "name") is the platform independent and enhanced successor of *AutoRename*. Another nice side effect is that the new project is significantly faster than its predecessor.

[Top](#)
