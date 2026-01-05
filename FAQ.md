# GA/TAS PULSE Builder's Guide

[<img src="img/Discord-Logo-Blurple.png" height="45px">](https://discord.gg/J6mXTcWndS)


--- 

**Q**: What is the standard username and password of the hotspot of GA/TAS?

**A**: SSD: **GATAS** password: **12345678** IP: [http://192.168.1.1](http://192.168.1.1)

---

**Q**: What is GA/TAS?

**A**: GA/TAS is a conspicuity device for General Aviation. It can send and receive on various protocols like FLARM, ADS-L, OGN and was developed by R. van Twisk

---

**Q**: I have connected to the LED, what does the flash pattern mean?

**A**: The LED indicates **two independent states**:

1. **Flash interval** → GPS status  
2. **Number of flashes per interval** → Wi-Fi status  


#### Flash Interval (GPS Status)

- **Flashes every 1 second**  
  → GPS fix obtained

- **Flashes every 3 seconds**  
  → No GPS fix yet (GA/TAS is still searching for GPS)

#### Number of Flashes (Wi-Fi Status)

- **1 flash**  
  → GATAS is connected to an external Wi-Fi access point or hotspot

- **2 flashes**  
  → GATAS is operating as a Wi-Fi access point

- **3 flashes**  
  → GATAS has no Wi-Fi connection and is actively scanning for networks

### Examples

- **Two flashes every second**  
  → GPS fix obtained, GATAS is acting as a Wi-Fi access point

- **Three flashes every 3 seconds**  
  → No GPS fix, GATAS is scanning for Wi-Fi networks

---

**Q**: What is DDB, shoudl I enable this in gatas Connect?

**A**: DDB is an [online database](https://ddb.glidernet.org) of hexcode to callsign managed by the OGN network. Enabling it will allow GA/TAS to fetch callsign information for aircraft received over radio protocols where the protocol does not carry any callsign information. This allow you, the user to see the callsign of the aircraft in the EFB.

---

**Q**: After I turn off my mobile hotspot, GA/TAS does not create its own hotspot. Why?

**A**: GA/TAS always tries to connect to any known or available Wi-Fi network first.
If the current connection drops, it will automatically and seamlessly try other networks from its list. During this process, it will not start its own hotspot.
GA/TAS will only create its own hotspot if it has never been able to connect to any Wi-Fi network at all. 
This behavior is intentional. It allows time to restore your phone’s hotspot (for example, by connecting a power bank when the phone battery dies). Once your phone is back online, GA/TAS will automatically reconnect to it.

---

**Q**: My iPhone functions has a hotspot and want to use an other iPad with ForeFlight.

**A**: This is unfortunately not possible, iPhone create a hotspot with network isolation. This means that unfortunately we cannot provide GDL90 data to an other device connected to the hotspot. However, if the other software supports Bluetooth BLE, you can use that to provide NMEA data to your EFB, SkyDemon allows you to do this, ForeFlight does not.

---

