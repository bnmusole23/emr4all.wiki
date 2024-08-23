Here’s a structured wiki section for the equipment selection process of the EMR4All project:

---

## Equipment Specifications for EMR4All Project

### Table of Contents
1. [Raspberry Device and Accessories](#a-raspberry-device-and-accessories)
2. [Power Bank Selection](#b-power-bank-selection)
3. [Network Connections and Equipment](#c-network-connections-and-equipment)
4. [Tablet Devices](#d-tablet-devices)

---

### A. Raspberry Device and Accessories

#### 1. **Raspberry Pi 5**
- **Model:** Raspberry Pi 5 8 GB Quad-Core ARM A76 (64 Bits - 2.4 GHz)

#### 2. **Case Options**
- **Recommended:** Argon NEO 5 M.2 NVME Case for Raspberry Pi 5
  - **Features:** Includes M.2 NVMe SSD PCIe Peripheral Board, Built-in PWM Cooler, and Aluminum Heatsink
  - **Remark:** This case offers the flexibility to extend memory storage up to 1 TB or more, with much faster speeds than a MicroSD card.
- **Alternative Option:** Argon NEO 5 BRED for Raspberry Pi 5
  - **Features:** Aluminum case with a Built-in Fan, suitable for setups using only a MicroSD card.

#### 3. **Disk Storage and Memory Selection**
- **Option 1: Small Size Users (less than 5 users)**
  - **Example:** 2 nurses, 1 laboratory technician, 2 doctors, with a daily patient frequency of fewer than 50.
  - **Memory:** MicroSDXC Card, 256 GB (e.g., SanDisk 256GB Extreme microSDXC UHS-I Memory Card with Adapter - Up to 190MB/s)
  
- **Option 2: Medium Size Health Facility (10-20 users)**
  - **Example:** 4 nurses, 1 laboratory technician, 5 doctors, with a daily patient frequency between 50 to 100.
  - **Memory:** PCIe Memory, 1 TB (e.g., Crucial P3 Plus 1TB PCIe Gen4 3D NAND NVMe M.2 SSD, up to 5000 MB/s)
  
- **Option 3: Large Size Health Facility (20-50 users)**
  - **Example:** Patient stream between 100 to 200 per day.
  - **Memory:** PCIe Memory, 2 TB (e.g., Crucial P3 Plus 2TB PCIe Gen4 3D NAND NVMe M.2 SSD, up to 5000MB/s)

**Remark:** For new PCIe memory or SD cards, instructions will be provided to deploy the Raspberry Pi and load OpenMRS using the EM4All image stored on the cloud. A script will be available for users with high-speed internet access, detailing how to import the EMR4All image onto local Raspberry Pi devices. For remote locations with limited internet, pre-loaded MicroSDXC cards with OpenMRS software can be shipped.

---

### B. Power Bank Selection

- **Recommended Specifications:**
  - **Capacity:** 20,000 mAh
  - **Output:** USB-C 18W, Power Delivery 5V/3A
  - **Feature:** Passthrough (charging while in use)

**Remark:** It is essential to use a power bank with 5V/3A support to ensure compatibility with Raspberry Pi 5. A fully charged 20,000 mAh power bank can provide power for up to 48 hours with less than five devices connected to the Raspberry Pi running offline. The Raspberry Pi can also operate on normal electric power using its provided charger.

---

### C. Network Connections and Equipment

- **Access Point:**
  - **Remark:** The EMR4All Raspberry Pi integrates an access point with router functionality, supporting wireless connections for more than 10 devices and covering 15-30 square meters indoors. Wi-Fi extenders can be used to increase coverage.

- **Internet Connectivity:**
  - **Dongle Modems:** For remote access (2G, 3G, or 4G)
  - **Existing Wireless Networks:** EMR4All can be configured with a static IP to the local router or use an extended antenna compatible with Linux (e.g., BrosTrend 650Mbps WiFi Adapter).
  - **Mobile Hotspot:** USB connection from a mobile phone has been tested and confirmed to work well.

---

### D. Tablet Devices

#### 1. **Tablet Specifications**
- **Recommended Device:** Samsung Galaxy Tab A9 or higher
  - **Screen Size:** 8.7" or 11"
  - **Display Resolution:** 800 x 1340 Pixels
  - **RAM:** Minimum 4GB
  - **Storage:** Minimum 64GB

#### 2. **Tablet Case Options**
- **Option 1:** Shockproof case (e.g., HXCASEAC Case for Samsung Galaxy Tab A9)
- **Option 2:** Touchpad Keyboard Case (e.g., QYiiD Keyboard Case for Samsung Galaxy Tab A9 8.7-Inch)

**Remark:** The Samsung Galaxy Tab A9 was selected as a reference device due to its reliable browser performance. However, any device capable of connecting to the Raspberry Pi can be used. Users should consider screen resolution limitations when choosing a device, as devices with lower resolution may not display the EMR4All system optimally.

