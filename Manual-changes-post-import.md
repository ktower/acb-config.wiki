This process is not 100% perfect, and some minor changes need to be made before activating the codeplug in a radio.
This wiki page is an attempt to record what needs to be done.

* Convert private-call TGs to the proper call-type:
  * BM APRS
  * BM Parrot Priv
  * BM Parrot Priv 2
* Change the channels associated with the above TGs to use the proper TG (they seem to fall back onto "Audio Test")
* Move `OS Conn Query` and `OS IP Query` TGs to top of MM zones.
* Set proper per-zone A- and B-Channel settings