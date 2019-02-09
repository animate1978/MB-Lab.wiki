# MB-Lab 1.7.0

### Blender 2.80 Port

This is a surprise update due to the Blender 2.80 porting done by 'amirpavlo', the code was then merged with the master branch late in the night.

***

# Reverse Engineering 

This is a project that NEEDS to be reverse engineered in order for the group to continue development on base models and the associated data. It is quite a complex addon, using several scripts that call upon each other for this function or that. The JSON data is what needs to be decoded, as it contains the information that is key to developing new base models.

***
# MB-Lab 1.7.x Feature Ideas

* Hair system based on polygons, or baked from particle hair (https://www.blendswap.com/blends/view/48987)
* FBX Bundle for Unreal and Unity export via : http://renderhjs.net/fbxbundle/ (NOT 2.80 compatible yet)
* Conversion to Rigify rig via https://github.com/danielenger/Rigify-Meta-Rig-for-MB-Lab 
* Animation presets for real time engines? (https://github.com/animate1978/MB-Lab/issues/9#issue-391749263)
* JSON data restructure in talks (https://github.com/animate1978/MB-Lab/issues/14#issue-393587282)
* Bake Principled BSDF inputs to texture maps so skin editor changes can be finalized (https://github.com/danielenger/Principled-Baker)

# Known Issues in Blender 2.80

https://github.com/animate1978/MB-Lab/issues/20#issue-394876855

***

## PYTHON DEVELOPERS NEEDED

This repo is meant to be a starting point to continue work on the Manuel BastioniLAB (www.manuelbastioni.com) so more contributors are needed for this to be developed further for Blender 2.80 and beyond.

As suggested on Blenderartist.org

**Structure 1: Dedicated team.**
Exactly what it sounds like. You have a small team of skilled contributors who are in charge of the development of the addon. Community involvement in Master is limited to bug reports and feature requests.

**Structure 2: Community-managed.**
Primary development is left to the community as a whole, and simply managed by a dedicated team. Things tend to get messy pretty fast this way, but it might be okay for some of the ‘simpler’ things (such as shaders).

**Structure 3: Hybrid.**
Primary development is left to a dedicated team, but the community is still very involved with Master. The team selects, improve on and implements some community modifications. Of course, the team also does so with their own ideas.

By department/task, I think it might break down by:

* Modeling: Dedicated team / Hybrid
* Shading/Texturing: Hybrid / Community
* Rigging: Dedicated team / Hybrid
* Programming: Hybrid / Dedicated team
* Website/PR: Dedicated team / Hybrid