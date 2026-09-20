# Backing Up Your zBitx Configuration Files  

Backing up your configuration files helps prevent headaches and saves time when changing, reloading, or upgrading your zBitx operating system.  


## Important Files, Their Purpose, and Locations  

### **Essential Configuration Files** (Highly Recommended for Backup)  
These files store critical settings and logs unique to your setup:  

- **hw_settings.ini**  
  - Contains power output calibration data unique to each sBitx mainboard.  
  - **Location:** _/home/pi/sbitx/data_  

- **user_settings.ini**  
  - Stores callsign information, band-stacking frequency data, and other custom settings in the GUI.  
  - **Location:** _/home/pi/sbitx/data_  

- **sbitx.db**  
  - Stores QSO logs.  
  - **Location:** _/home/pi/sbitx/data_  

- **"filename".mc**  
  - Contains macros used in FT8 and CW modes.  
  - **Location:** _/home/pi/sbitx/web_  


---

## **Backup Requirements**  
- A USB storage drive (1GB or larger)  
- Micro USB to USB A adapter
- zBitx radio

---

## **Backup Procedures**  

### **Manual Backup**  
For manual backups, you can use the file manager to copy files to your USB storage drive.  

#### **Steps:**  
1. Insert the UAB storage drive into the adapter and the insert it into the port labelled USB
2. Open the VNC Window in a web browser from https://zbitx.local:8443
3. Open zBitx Toolbox and find the EZ Data app
4. Select the 

---

## **Important Note**  
When changing operating systems or reflashing the SD card, you must restore at least the **hw_settings.ini** file to retain calibration data.  

