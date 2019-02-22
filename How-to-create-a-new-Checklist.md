#### You can create a checklist by looking over the following pages to get an idea of the layout.

#### Here are all the checklists currently on the site as and a few menu items (like home and about,  you can ignore these)

* https://github.com/KalAbaddon/listd.k13.app/tree/master/user/pages

#### And here is a folder layout using the F14 as an example

#### Root page for ALL F14 checklists. 

* https://github.com/KalAbaddon/listd.k13.app/tree/master/user/pages/05.F-14

#### Once you are in that folder you can see the folders for each checklist

#### for example the folder the "Official HeatBlur" "Cross Bleed Airstart" Checklist is as follows. 

* https://github.com/KalAbaddon/listd.k13.app/tree/master/user/pages/05.F-14/HB.CrossBleedAirstart

#### and under that folder we find the actual checklist file for the Cross Bleed Airstart Checklist.

* https://github.com/KalAbaddon/listd.k13.app/blob/master/user/pages/05.F-14/HB.CrossBleedAirstart/checklist.md

### So all that said if you want to assist all I need is a checklist.md file or a checklistnd.md file.

*checklist.md is for checklists with a step and detail field,  checklist is if it only has steps.  If your steps have a few blank "details" please still use the checklist.md file and just do not add a detail line for any step that does not have a detail.  here are examples of both types.*

#### example of file with not every step having a detail. (named checklist.md)

* https://raw.githubusercontent.com/KalAbaddon/listd.k13.app/master/user/pages/05.F-14/HB.PostStartRIO/checklist.md

#### example of a file with no steps having a detail (named checklist*nd*.md)

* https://raw.githubusercontent.com/KalAbaddon/listd.k13.app/master/user/pages/09.MiG-19P/RAZBAM.PreEngineStart/checklistnd.md

# the above is all that is most imporatnt,  the rest is just helpfull to me.


#### So to add a checklist to an existing aircraft you would need to create the file like follows

\05.F-14\AUTHORNAME.CheckListName\checklist.md


#### To add a F-16 Prestart check in a format that only showed steps and zero details you would make a new folder with the highest number and name the file checklistnd.md ( at the time of writing folder number was 10,  this is no big deal and I can fix in a sec so dont sweat it  in fact I may remove the number sooner then later)

\10.F-16\AUTHORNAME.PreStart\checklistnd.md



There is no ned to include any pics,  I was only using them as place holders.

Thanks
KalAbaddon






```---
title: Pre Engine Start with Ground Power
 
taxonomy:
    tag:
        - checklist
        - Preengine start with gp
        - M-2000C
    author: KalAbaddon
 
checklist:
    -   step: 1 Battery
        details: ON
    -   step: 2 GPU Connected & Providing Power  
        details: CHECK
    -   step: 3 NAV lights  
        details: ON  
    -   step: 4 F2 view external preflight check - Payload & skin  
        details: Done - Checked  
    -   step: 5 Altimeter Pressure setting  
        details: SET to QFE (or QNH)  
    -   step: 6 INS (PSM panel)  
        details: SET to VEILLE  
    -   step: 7 00 PREP WPT Position & Altitude  
        details: SET proper values  
    -   step: 8 INS (PSM panel)  
        details: SET to ALN  
    -   step: 9 INS Alignment  
        details: START (VAL button)  
    -   step: 10 Fuel Panel Quantity - Crossfeed switch  
        details: CHECK - CLOSED  
    -   step: 11 BINGO  
        details: SET BINGO Value  
    -   step: 12 Alarm panel and Fire Warning Lights  
        details: TEST  
    -   step: 13 HUD  
        details: ON  
    -   step: 14 Radar main switch  
        details: SET to PCH  
    -   step: 15 HDD (Radar display)  
        details: ON  
    -   step: 16 Payload  
        details: CHECK (PRES switch)  
    -   step: 17 A/A-CHARGES Switch - CONF caution light  
        details: SET - OFF  
    -   step: 18 Emergency Hydraulic pump  
        details: TEST then OFF  
    -   step: 19 FS emergency/parking brake pressure  
        details: CHECK > 80b (EP if req.)  
    -   step: 20 VOR/ILS & TACAN  
        details: SET (Depart. airbase)  
    -   step: 21 Countermeasures Panel & ECLAIR control box  
        details: SET (Pilot's discretion)  
    -   step: 22 IFF Interrogator  
        details: SET (Pilot's discretion)  
    -   step: 23 IFF  
        details: SET (as briefed)  
    -   step: 24 Radios (both)  
        details: ON & set  
    -   step: 25 If MP flight, Radio Check  
        details: Done  
    -   step: 26 INS Waypoints 01 to 20 (depending on mission)  
        details: ENTERED & CHECKED  
    -   step: 27 INS Alignment – 'PRÊT' light  
        details: CHECK Completed - ON  
    -   step: 28 INS (PSM panel)  
        details: SET to NAV  
    -   step: 29 "Ready for start-up"  
        details: Radio CALL (Leader/ATC)
---
 
## M-2000C Pre Engine Start with Ground Power```