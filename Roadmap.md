# MB-Lab 1.7.0

This update is to be in-line with what Manuel was trying to do before the project shut down. This includes better texture maps, possible UV map redo, skin shader improvements, model improvements to teeth, body, eyes, hands etc. The lead up to 1.7.0 will be smaller updates from 1.6.2 to 1.6.9.

### Skin Shader Improvements
**MB-Lab 1.6.2 to 1.6.4**

* There are now 3 layers of Sub Surface Scattering, each with their own unique settings. While this may simulate real world skin, it takes longer to render.
* A freckle generator was built, however it is a basic implementation and puts freckles on areas of skin that normally do not have such features in real world.
* New bump map was created for pores and skin cells. Basic implementation as it too covers entire surface including areas that normally don't, such as lips and fingernails.

**MB-Lab 1.6.5**

The shader network built for 1.6.1 is being redesigned with the Principled BSDF in mind, using more texture maps than previous versions. This will require some code changes as well, since the code loads the assets from "humanoid.blend" dynamically. The new shader network renders much faster and still retains most functionality from original.

### Code changes

Needed to add additional code to load the new texture maps into the correct Image Texture node.


***

# Blender 2.80 Development

Currently the addon is only compatible with **Blender 2.79**

## PYTHON DEVELOPERS NEEDED

This repo is meant to be a starting point to continue work on the Manuel BastioniLAB (www.manuelbastioni.com) so more contributors are needed for this to be developed for Blender 2.80

As suggested on Blenderartist.org

Structure 1: Dedicated team.
Exactly what it sounds like. You have a small team of skilled contributors who are in charge of the development of the addon. Community involvement in Master is limited to bug reports and feature requests.

Structure 2: Community-managed.
Primary development is left to the community as a whole, and simply managed by a dedicated team. Things tend to get messy pretty fast this way, but it might be okay for some of the ‘simpler’ things (such as shaders).

Structure 3: Hybrid.
Primary development is left to a dedicated team, but the community is still very involved with Master. The team selects, improve on and implements some community modifications. Of course, the team also does so with their own ideas.

By department/task, I think it might break down by:

* Modeling: Dedicated team / Hybrid
* Shading/Texturing: Hybrid / Community
* Rigging: Dedicated team / Hybrid
* Programming: Hybrid / Dedicated team
* Website/PR: Dedicated team / Hybrid