# GA/TAS PULSE Builder's Guide

[<img src="img/Discord-Logo-Blurple.png" height="45px">](https://discord.gg/SRSVqchq)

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

**Q**: After I turn of my hitspot, GA/TAS does not create a hotspot by itself

**A**: GA/TAS will try connnect to any available network in the list. Once a connect drops, it will try other networks seemlessly and will not setup a hotspot by itself. Only when it never could connect to a hotspot, it will create it's own. This was created so tat if you phones battery this, you have time to connect a powerbank and once you phone is backup, GA/TAS will reconnect to your phone.

---

**Q**: My iPhone functions has a hotspot and want to use an other iPad with For Flight.

**A**: This is unfortunatly not possible, iPhone create a hotspot with network isolaution. This means that unfortunately we cannot provide GDL90 data to an other device connected to the hotspot. However, if the other device supports Bluetooth BLE, you can use that to provide NMEA data to your EFB, SkyDemon allows you to do this.

---

