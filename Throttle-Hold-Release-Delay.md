# Task definition

Normally, helicopter spool up is slow. However, bigger birds are deadly, and some ESCs are buggy - there are cases where misconfiguration may cause a zero to full throttle change with zero delay.

Also, it is sometimes possible to accidentally flip the throttle hold switch, which causes a possibly complicated spool up/bailout sequence which is difficult to track.

Need to configure the transmitter in such a way that there is a first audible alarm when the throttle hold is released, followed by a timeout, after which a second audible alarm is issued, and throttle hold is released. Furthermore, this delay must not be present if the transmitter is currently within the [[Autorotation Bailout timeout|Autorotation-Bailout-Alarm]].

(to be continued)