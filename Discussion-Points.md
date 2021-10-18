Points for discussion (if you have input on these subjects please add a wiki page)

Dependency Management
---------------------
DLS has a hierarchy of containers built upon each other. At present the source for each resides in its own repo and CI pushes the built image to a package registry. We have no way of automatically updating the hierarchy when one of the images is modified.

Trade off of developer vs runtime
---------------------------------

Handling GUI (EPICS)
-------------------- 