Points for discussion (if you have input on these subjects or other questions please add a wiki page)

[[Dependency Management]]


[[Trade off of developer vs runtime]]



Handling GUI (EPICS)
--------------------
Ideally a full Web GUI will be available for EPICS at some point and be served out of a container that shares a pod with the IOC. But in the meantime is it possible to use a file based OPI such as Phoebus and still serve the files from a 2nd container? I feel it is important to place the GUI along side the IOC container so that version management is bundled up and no separate mechanism is required to tie IOC versions with their screens.