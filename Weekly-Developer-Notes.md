Weekly developer notes will usually be posted during the weekends (FRI - SUN).

### 1/11/2019

* A lot of code cleanup happened in the past 24 hours, quite a few optimizations done by user **dvdmgl**, including a complete rework of the logging system. The logging system can be read about here : https://code.blender.org/2016/05/logging-from-python-code-in-blender/

* A new facial rig was developed by Amir Shehata which are connected to the expressions shapekeys, this includes a new script in the repo.

* The skin, teeth and eyes shaders have been updated with separate shading networks for Cycles or EEVEE, they have separate outputs so that depending on the render engine you are using, will use that output. _Known issue : Cornea shader is rendering in EEVEE a lot darker than it should be, working on a fix._

* The assets got a huge update, there are now male and female clothing that were adopted from the MakeHuman project (user contributed assets were licensed as CC0), correctly scaled for MB-Lab and ready to be fitted to your proxy. The clothes also have packed textures so all you need to do is add the asset then fit to the proxy.

This is a big update, it is recommended to update your clone.
