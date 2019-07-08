# Install MB-Lab

## IMPORTANT!!

One of the most common issues is installation of MB-Lab, which we all admit is a pain because of how GitHub packages release ZIP files. Please read _**CAREFULLY!!**_

If you **[download a clone](https://github.com/animate1978/MB-Lab/archive/master.zip)** where Github renames it **MB-Lab-master**, you will not have issues.

Github packages releases **WILL** affect how you install MB-Lab if downloading from the **[release page](https://github.com/animate1978/MB-Lab/releases) ONLY!**

GitHub packages ZIP files with the version numbers in the name. The folder **INSIDE** this ZIP file is what needs to be changed, rename it from **MB-Lab 1.x.x** to **MB-Lab-1-x-x** or **MBLAB** if you want to be simple, **just get rid of the periods in the directory name** and Blender will recognize it and add the addon to the list.

This is because if you install an addon with periods, Blender assumes it is a file extension of some kind and gets confused, which causes confusion in most of installation issues with MB-Lab.

# Blender Installation

### Step 1

This method using the **GitHub releases WILL CAUSE PROBLEMS!!! Read Above!**

In Blender, open the user preferences window, choosing File → User Preferences in Blender **2.79**

OR

Choose Edit → Preferences in Blender **2.80**

![](https://raw.githubusercontent.com/animate1978/MB-Lab/master/docs/images/installation00.png)

### Step 2

Press the "Install from File" button in the left bottom side of the window

![](https://raw.githubusercontent.com/animate1978/MB-Lab/master/docs/images/installation01.png)

### Step 3

Use the file selector window in order to find the zip file, select it and click the button "Install from File".

![](https://raw.githubusercontent.com/animate1978/MB-Lab/master/docs/images/installation02.png)

### Step 4

When the installation will be completed, a new category named "Characters" will appear in the Categories list. Select it and enable the lab using the check button.
When the plugin is enabled, remember to press the button "Save User Settings", in order to load the lab automatically each time you start Blender.

![](https://raw.githubusercontent.com/animate1978/MB-Lab/master/docs/images/installation03.png)

![](https://raw.githubusercontent.com/animate1978/MB-Lab/master/docs/images/installation04.png)

### Step 5

Close the User Preferences window. Press "N" to make the Sidebar with the MB-Lab interface appear in Blender 2.80

# Uninstall MB-Lab

**NOTE! Due to the Auto-Updater code having some bugs, at this time it is recommended that you MANUALLY DELETE MB-Lab if you choose to disable or remove MB-Lab.**


In Blender, open the user preferences window, choosing File → User Preferences

In the addons tab, look for Characters → MB-Lab

Click on "Remove" button

![](https://raw.githubusercontent.com/animate1978/MB-Lab/master/docs/images/hot_to_remove01.png)

**It is VERY important to not have multiple copies of ManuelBastioniLAB or MB-Lab, there will be conflicts! Remove the old version first, then install from file the new version.**

# MANUAL INSTALLATION

You can manually install MB-Lab as well. You need to unzip MB-Lab to the following directories for your OS.

## Windows 7

`C:\Users\USERNAME\AppData\Roaming\Blender Foundation\Blender\2.80\scripts\addons\`

## Windows 10 (assuming it is the same???)

`C:\Users\USERNAME\AppData\Roaming\Blender Foundation\Blender\2.80\scripts\addons\`

## Linux (Ubuntu, Debian...)

`/home/USERNAME/.config/blender/2.80/scripts/addons/`

## MacOS

`~/Library/Application Support/Blender/2.80/scripts/addons/`



# Upgrading via the Auto-Updater

Starting with MB-Lab 1.7.3 it is now possible to upgrade MB-Lab without having to install each time.

The updater can auto check at a user defined set interval.

The updater also can make backups of MB-Lab so if by chance a buggy version is released, this can revert back to working version.

The only downside is that the updater works from version 1.7.3 onward so it is not possible to revert back to previous versions, so this makes it a pretty important update as well.

![](https://github.com/animate1978/MB-Lab/blob/master/docs/images/auto_updater_173.png)

# Cloning via Git

[Git docs](https://git-scm.com/book/en/v2/Git-Basics-Getting-a-Git-Repository)

You can clone the MB-Lab project directly into your addon directory, this is how the developers work for instance.

https://github.com/animate1978/MB-Lab.git

There are two main branches.

* Master - This is the "release" code.

* Dev - This is the development code _**NOTE : This branch can contain buggy code**_