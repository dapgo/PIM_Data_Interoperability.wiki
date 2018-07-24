[[https://github.com/dapgo/PIM_Data_Interoperability/blob/master/resources/Interoperability_apps_diagram.png|alt=Diagram_PIM_apps]]

# General information
https://en.wikipedia.org/wiki/Interoperability#Software


# Info about some PIM Software/data 

## Notes for firefox (FOSS)
### How to import/export?
Support sync between Android app and Addon for Firefox
Addon for Firefox is a webextension, so it is not compatible with legacy extensions a it will not work in old ver of FF or Palemoon.
Sync: It requires an account in Firefox server 

### How to export?
Addon saves data in JSON file **storage.js** stored at specific folder .\ejm_ff_profile\browser-extension-data\notes@mozilla.com


## Simple Calendar (FOSS)
### How to import/export?
.ics file
CalDAV: It requires a syncing app as aCalDAV/DAVdroid and an account in a Internet server (like fruux.com)



## Omni-notes (FOSS)

### How to import?
There is a Restore function, it reads from a specific folder
 paste/save modified file (omni-notes) to device  .\android\Omni Notes Foss\
 Restore backup


### How to export?
There is a backup function, it saves in a specific folder .\android\Omni Notes Foss\




## Noteeverything (free/no PRO addon)

### How to import?
There are import functions for several format (Palm,Outlook,AK notepad, OI notepad...)
However import from Noteeverything requires the PRO addon, which doesn't work on all devices.
Using Mybackup (rerware) with previous backup
https://play.google.com/store/apps/details?id=com.rerware.android.MyBackup&hl=es

`So as workaround¿not working anymore???`
 `paste/save modified file (backup.tmp /¿¿¿¿notes.db???) to device  ./android/noteeverything/backup`
 `Install "Note everything" apk (¿¿¿version 4.2.4???) , app will detect previous backup in the folder and will ask for a restore`


### How to export?
There is not function for this, but there is a backup in:
./android/noteeverything/backup
Using Mybackup (rerware)


## DejaOffice 

### How to import?
   paste/save modified file (companionlink2015-xx-xx).db to device ./android/clusb/
   rename or delete companionlink.db (Dejaoffice must be closed)
   rename backup file (companionlink2015-xx-xx).db to companionlink.db