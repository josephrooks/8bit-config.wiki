![Modreq command output](https://i.imgur.com/dbvn9iz.png)

Modreq is an in-game help ticket system. Normal users can use ```/modreq <details here>``` to file a new request. Online moderators are notified immediately, while offline moderators are notified of open modreqs when they log in. Requests include the location where they were filed, so moderators in [ModMode](https://github.com/josephrooks/8bit-config/wiki/Modmode) can easily teleport to them.

The most used commands are summarized below. A more complete command reference is available on the [ModReq GitHub page](https://github.com/NerdNu/ModReq#commands).

# Modreq Cheat Sheet

![](https://i.imgur.com/gs8FgMT.png)

### ```/check```
Show a list of open modreqs. Add ```-p <page number>``` to view other pages, i.e. ```/check -p 2```

### ```/check #```
Show the details of a specific modreq.

### ```/tp-id #```
Teleport to the location where a modreq was filed. (Requires entering ModMode.)

### ```/claim #```
Assign a modreq to yourself.

### ```/unclaim #```
Unclaim a modreq so someone else can claim it.

### ```/done # [optional note]```
Close a request after you've taken care of it.

### ```/reopen #```
Reopen a closed modreq.

### ```/elevate #```
Elevate a modreq to an Admin. Most useful when sharing the location of something with them so they can get to it easily. Can also be used to share the location and/or details of a technical issue with a TechAdmin.