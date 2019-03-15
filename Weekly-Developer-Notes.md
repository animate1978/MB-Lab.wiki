Weekly developer notes will usually be posted during the weekends (FRI - SUN).
***
# 3/15/2019

There was a lapse of a weekly dev note, this is mainly because at this time there have not been much updates to MB-Lab as there has been in the past, this is primarily due to the real world and it's tasks. However that is not to say that things are not moving forward.

* The skin shader has not had a lot of attention lately but this will change in the coming weeks. There will be improvements to the procedural areas of the skin, these will be subtle differences but noticeable. There also might be some additional texture maps, actually they are masks for the procedural functions of this next version of the skin shader.

* There is a known issue that is a particularly annoying bug, involving the Auto-updater. This bug will cause an error when you try to disable MB-Lab in Preferences. No this is not an attempt to keep you guys locked in forever (lol), this bug will then further cause errors if you try to re-enable MB-Lab right after. There is a work around, if you want to get rid of MB-Lab, which is to manually delete it in your file system, at this time there is no fix. This bug will not cause issues in the normal functionality of MB-Lab, it is being actively investigated.

* Some minor GUI changes are to be expected in the near future, nothing too drastic at this time. There is talk to change the GUI even more so in the future though at this time there is no solid plan.


***


# 3/2/2019

This day brings the release of MB-Lab 1.7.3, which is not a BIG release but an important one because it adds the inclusion of the Auto-Updater code by CGCookie, which had been worked on for the past week. This addition makes it possible to update your copy of MB-Lab to the most recent version. This also allows the user to make backups and restore older versions just in case we mess up and release a buggy version of MB-Lab (it has happened in the past).

After the merge from Dev into master, the addon was then tested to make sure that it does in fact work as expected and so far tests have good.

_**It would be wise to update your clone**_

***

# 2/23/2019

* Only minor edits have been done in the Dev branch of MB-Lab, we removed the last of the old logging code (which in cases would cause minor errors in Blender). This will be committed to the master branch next week.
* More time has been spent on researching how Manuel built the JSON files and that progress has been slow. We really need someone skilled in Python code to help us out.
* Initial implementation for [Auto-Updater from CGCookie](https://github.com/CGCookie/blender-addon-updater) has been committed to the Dev branch but  _**it does not function yet.**_

***

# 2/16/2019

A number of changes happened over the past week.

First the term "Diffuse" has been replaced with "Albedo", this was brought to our attention that the "modern" terminology was not correct. Diffuse refers to a shading method, where as Albedo is a fancy name for Color Map. However it does make sense and even though the Diffuse map for MB-Lab was not shaded, I went and processed it anyway just to make sure. I followed a process from here : https://www.cgdirector.com/albedo-map/

This change in terms also caused a bug that failed to finalize a character when trying to export all the image maps, it was calling for the Eyes Diffuse map still but that too was changed. This has been fixed as of today.

Next the Roughness Map was changed, from what really was a glossy map to a more accurate version. This map also is smaller in file size so that is a nice bonus.

Talk in the discord server this week revolved around the hair issue. The project really wants to include this or these, as an option after finalization. But what is going to be the method? Particle hair cannot be exported directly to any other rendering engine out there (it's not just a Blender thing either), so using particle hair outside of Blender is not an option and there is no plans by the Blender developers to ever do so. So this leaves faking the hair using polygons.

Some ideas include - 

* Hair cards (cards, strips, strands etc...)
* Polygon meshes with armatures
* Polygon meshes turned into cloth sims

Each has it's own pros and cons, not going to go into depth here but each will be explored in some way and tested. There is no concrete plan right now to incorporate a hair system just yet until there is something that doesn't look just awful.

***

# 2/9/2019

Not much has been changed in the past week, only the development docs of MB-Lab were finally put into master, though it is still a WIP the basis is there.

More has been done on the research end of MB-Lab, specifically what is in the JSON files? Some of it is human readable, as in that it makes sense what the data is for and can be modified with expected (somewhat) results. The other data that does NOT make sense to us humans but is perfectly readable by algorithms, THAT is the data that needs to be reverse engineered. However research into this is slow so don't expect instant results. Right now it is more of taking notes locally, might make use of the #TODO in the code of MB-Lab, just so that things make sense. There is not much in the terms of comments in the code, which makes decoding the JSON files that much harder. One tool I have come to love is [Stanis Python Editor](https://pythonide.blogspot.com/), invaluable for this project in my workflow. Has not been actively developed in a few years but still available on [Sourceforge](https://sourceforge.net/projects/spe/).

The armature of MB-Lab is also being researched to being changed in the near future. The research part is what is called, what data needs to be entered and or changed, actually make the change to the armature and then hope that it all runs smooth, fingers crossed. For this reason a new branch might appear in the repository just so that nothing gets broken like it has in the past.

Was also informed that the terminology in the shaders is wrong, plus the roughness map is not correct (which I really knew I just have yet to fix), so expect a texture and shader update in the Development branch sometime in the next week or so.

***

# 2/2/2019

## Documentation WIP

Since Manuel had taken his website down, the tutorials and manual to use the addon are now gone. So work has gone into developing a new manual that is being hosted at Readthedocs.org. Currently the docs are being held in the Development branch of MB-Lab until it is mostly complete, it is being written in [Sphinx](https://www.sphinx-doc.org/en/master/index.html) so it is a whole new syntax to learn but so far looks good. If you want to take a look just be warned that it is still a WIP and many sections are currently being written but not committed to repository yet and sections already written may be changed in future updates.

https://mb-lab.readthedocs.io/en/development/index.html

As of this week there has been little in code development, more work into documentation.


***

# 1/25/2019

## New Repositories and Sites

MB-Lab has not undergone any code changes or updates this week, other than the earlier bug fix ([see below](https://github.com/animate1978/MB-Lab/wiki/Weekly-Developer-Notes#1222019)). A lot has been focused on getting a test site up, which is "live" at this moment. It is based on GitHub Pages but uses a template from another GitHub repo (unrelated to MB-Lab) as a basis. Have a look!

[https://mb-lab-community.github.io/MB-Lab.github.io/](https://mb-lab-community.github.io/MB-Lab.github.io/)

The User Guide NEEDS work, it is currently empty but will be worked on very soon.

Now that some work has gone into an online presence it's time to shift gears and focus on MB-Lab itself again.

***

# 1/22/2019

## BUG FIX

* morphengine.py and humanoid.py restored back to working order. MB-Lab should be stable right now.


***
# 1/20/2019

* The Proxy Fitting system was reverted back to the 1.7.0 version, it works correctly now.
* AutoModelling is now broken, which also ties into another bug
* Using the Body Measures system, when clicking on Update Character will result in a bug.
* The EEVEE Skin shader network has been updated, with a setup similar to the original shader network in ManuelBastioniLAB 1.6.1, it is not an exact duplicate but a close enough approximation.
* Facial Rig bug fixed.

At this time there are new bugs that have to be looked at, existing bugs that need to resolved and only a new feature in the shader network, it is NOT recommended to update your clone from 1.7.0 until these issues get resolved.

***
# 1/12/2019

KNOWN ISSUES

* Proxy system broken at the moment - https://github.com/animate1978/MB-Lab/issues/46#issue-398529019
* Toe Paste Flip Bug, this one became present post 1.6.1 somehow despite the code being unchanged - https://github.com/animate1978/MB-Lab/issues/29#issue-397368921 _(FIXED)_

The Proxy bug is a serious bug, this will break the armature from the mesh. Do not use at the moment until it is fixed.

The Toe flip bug is ONLY present in the toe bones, not exactly sure even how to fix this right now. _(FIXED)_

***


# 1/11/2019

* A lot of code cleanup happened in the past 24 hours, quite a few optimizations done by user **dvdmgl**, including a complete rework of the logging system. The logging system can be read about here : https://code.blender.org/2016/05/logging-from-python-code-in-blender/

* A new facial rig was developed by Amir Shehata which are connected to the expressions shapekeys, this includes a new script in the repo.

* The skin, teeth and eyes shaders have been updated with separate shading networks for Cycles or EEVEE, they have separate outputs so that depending on the render engine you are using, will use that output. _Known issue : Cornea shader is rendering in EEVEE a lot darker than it should be, working on a fix._

* The assets got a huge update, there are now male and female clothing that were adopted from the MakeHuman project (user contributed assets were licensed as CC0), correctly scaled for MB-Lab and ready to be fitted to your proxy. The clothes also have packed textures so all you need to do is add the asset then fit to the proxy.

This is a big update, it is recommended to update your clone.
