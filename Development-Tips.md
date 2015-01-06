### How to make a .zip from the current repository

_This is needed for the installation files._

`git archive HEAD --format=zip --prefix=blender-vr/ -o ../deployment/blender-vr.zip blenderVR modules utils samples README.txt requirements.txt configurations`