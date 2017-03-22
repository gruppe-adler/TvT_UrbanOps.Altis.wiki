## Eliminating all OPFOR
BLUFOR can win by simply eliminating all OPFOR players and disabling their respawn. There can still be OPFOR AI units in the area.

* eliminate all OPFOR players
* if the OPFOR Respawn mission parameter is enabled (default), kill the *Dealer*

## Controlling the *Location*
To win by control, BLUFOR has to erect three flag poles and have higher force concentration than OPFOR inside the location area. The flags have to be placed at three randomly generated positions inside the area. OPFOR does not know these positions. OPFOR can not destroy these flags. Every BLUFOR player has 3 flags in their fortification inventory (ACE-Selfinteraction → Equipment → Fortifications). For every flag that is placed, OPFOR has to defend for ([*DefenseTime*](Parameters)/12) minutes longer.

* place a flag in all marked areas
* control the *Location* for X minutes ([*CaptureTime*](Parameters))
  * BLUFOR is in control when the ratio of BLUFOR units to OPFOR units (including AI) is at X:Y ([*ControlRatio*](Parameters))
  * if BLUFOR loses control, the capture time needed to win is not reset

## Pictures
[![](http://i.imgur.com/KSo9p1X.jpg)](http://i.imgur.com/KSo9p1X.jpg)
