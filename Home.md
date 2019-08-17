# **Installation**

1. Start [ImageJ2](https://imagej.nih.gov/ij/?)/[FIJI](https://fiji.sc/) [1-3]
2. Start the ImageJ Updater [Help>Update...]
3. Click on _Manage update sites_
4. Click on _Add update site_ (see Figure 1)
5. A _New_ row is to be created at the bottom of the update sites list
6. Type **NeuroMol Lab** in the _Name_ column
7. Type **http://sites.imagej.net/Paucabar/** in the _URL_ column

> Please note that the _Cell_proliferationHCS_ plugin **requires** the _Morphology_ and _BaSiC_ plugins. If you already have the plugins installed you can skip this step. Otherwise the process will stop to indicate the missing plugins and how to install them. To prevent the macro from stopping you can add the update sites of the plugins according to the instructions below:
> 
> * Check the _Morphology_ update site
> * Check the _BaSiC_ update site

8. _Close_ the _Manage update sites_ window
9. _Apply changes_
10. Restart ImageJ2/FIJI
11. Check if _NeuroMol Lab_ appears now in the _Plugins_ dropdown menu (note that the plugins from the update sites are placed at the bottom of the dropdown menu)

![Snag_29e5797f](https://user-images.githubusercontent.com/39589980/58595799-27f8a500-8272-11e9-8c32-1c72b591c702.png)

**Figure 1.** _Manage update sites_ window. An update site is a web space used by the _ImageJ Updater_ which enables users to share their macros, scripts and plugins. By adding an update site the macros, scripts and plugins maintained there will be installed and updated just like core ImageJ plugins.