Console program to copy all active (adding in profile MS Outlook) pst files from default MS Outlook location, to backup folder. It's stripped down and modified version of the program https://github.com/MarekOtulakowski/backupMyMail (previous repository http://backupmymail.codeplex.com)

This program copy pst file even MS Outlook is open, using hobocopy(c) program download from https://github.com/candera/hobocopy/downloads website. In contrast to previous project https://github.com/MarekOtulakowski/backupMyMail, program read information about pst files only windows registry (not using reference to Microsoft.Office.Interop.Outlook) 

Version history:
* v1.0.0.0 to v1.0.0.3 tested only: - MS Outlook 2007 usage Windows 7 x64 (64 bit) - (mail IMAP configuration) - MS Outlook 2010 (32 bit) + usage Windows 7 x86 (32 bit) - (mail IMAP configuration) 
* v1.3.0.0 adding support to backup pst from MS Outlook 2013 (64 and 32 bit) and copy registry setting MS Outlook 2013 (different registry key than eariler MS Outlook version)

Console version info:
Info from use: backupmsoutlook.exe /?
backupmsoutlook is program to copy all pst files from default Microsoft Outlook profile to backup folder.
Write at GPL v.2 license, read here http://opensource.org/licenses/GPL-2.0 backupmsoutlook version 1.0.0.3 Homepage project http://code.google.com/p/backupmsoutlook (this page)
Usage: backupmsoutlook
Example: backupmsoutlook c:\backup c:\log.txt false false

Additional libraries:
* Schedulder task (application independent auxiliary) using library http://taskscheduler.codeplex.com/ to run scheduler use backupmsoutlook.Schedule.exe file

View main form (v.1.0.0.3)

![main 1.0.0.3](https://lh5.googleusercontent.com/-ZGT8bjC-89k/Tr_AmmsLSwI/AAAAAAAAAMM/2p7DiPC12-4/s466/schedule-main.jpg)

Task adding (v.1.0.0.3)

![task 1.0.0.3](https://lh5.googleusercontent.com/-P7-wATuxGFM/Tr_At5fKIrI/AAAAAAAAAMk/M_LCkTTIwpI/s504/schedule-task.jpg)
