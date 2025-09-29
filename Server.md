Server
======

Web hosting
-----------
TODO might wanna merge/replace this with info from Xonotic/Docs/mapdownload.txt

-	`sv_curl_defaulturl`
	-	Set to your web host, required `.pk3` files will be downloaded from here.

XonStat
-------

Multiple server instances
-------------------------

Multiple data directories
-------------------------

High server load
----------------
Since 0.8.2, [weapon](Weapons) [CVar](CVars) changes are automatically rescanned every `w_prop_interval` seconds, the default is `5`.
Increasing this CVar will reduce load, but weapon tweaks will take longer to propogate.
