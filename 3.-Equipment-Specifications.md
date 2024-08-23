**Table of Contents**
1. [Raspberry Device and Accessories](#a-raspberry-device-and-accessories)
2. [Power Bank Selection](#b-power-bank-selection)
3. [Network Connections and Equipment](#c-network-connections-and-equipment)
4. [Tablet Devices](#d-tablet-devices)

---

## Overview

The EMR4All project provides comprehensive recommendations for equipment based on extensive testing to ensure reliable performance in various healthcare environments. Central to the setup is the Raspberry Pi 5, known for its reliability and cost-effectiveness. Recommended accessories include cases that offer effective cooling and storage expansion, along with power banks designed to ensure uninterrupted operation. Network equipment specifications guarantee stable connectivity even in remote areas. Tablets are suggested based on their compatibility with the system and performance. Although these recommendations are based on tested equipment, users have the flexibility to select similar alternatives that meet the specified performance and functionality standards to fit their specific needs.

---

## A. Raspberry Device and Accessories

### 1. **Raspberry Pi 5**
- **Model:** Raspberry Pi 5 8 GB Quad-Core ARM A76 (64 Bits - 2.4 GHz)

### 2. **Case Options**
- **Recommended:** Case with M.2 NVMe SSD Peripheral Board, Built-in PWM Cooler, and Aluminum Heatsink
  - **Remark:** This case is highly recommended because it combines advanced features that enhance the performance and durability of the Raspberry Pi 5. The M.2 NVMe SSD Peripheral Board allows for significant expansion of storage capacity, supporting up to 1 TB or more, which is crucial for managing extensive patient data. The built-in PWM cooler and aluminum heatsink ensure effective thermal management, preventing overheating during extended operation, which is important for maintaining the stability and longevity of the device.
- **Alternative Option:** Aluminum case with a Built-in Fan
  - **Remark:** This alternative provides adequate cooling for setups that utilize only a MicroSD card. While it lacks the advanced storage options of the recommended case, it still offers good protection and cooling for the Raspberry Pi 5. This option is suitable for smaller setups where the extended storage capabilities of the M.2 NVMe SSD are not necessary.

### 3. **Disk Storage and Memory Selection**
- **Option 1: Small Size Users (fewer than 5 users)**
  - **Memory:** MicroSDXC Card, 256 GB
  - **Remark:** For smaller healthcare facilities or mobile setups with fewer users, a 256 GB MicroSDXC card provides sufficient storage for patient records and operational data. This option is cost-effective and adequate for managing a limited volume of data, making it suitable for smaller operations.
  
- **Option 2: Medium Size Health Facility (10-20 users)**
  - **Memory:** PCIe Memory, 1 TB
  - **Remark:** A 1 TB PCIe SSD is recommended for medium-sized health facilities with a higher volume of users and data. PCIe SSDs offer faster data access and transfer speeds compared to MicroSD cards, making them more suitable for facilities with moderate data management needs and user activity.
  
- **Option 3: Large Size Health Facility (20-50 users)**
  - **Memory:** PCIe Memory, 2 TB
  - **Remark:** For larger health facilities with a substantial number of users and a high volume of daily patient data, a 2 TB PCIe SSD provides ample storage capacity. The increased storage space ensures that the system can handle extensive data and user activity without performance degradation, making it ideal for large-scale deployments.

**Remark:** Detailed instructions for deploying the Raspberry Pi and loading OpenMRS using the EMR4All image will be provided. For locations with limited internet connectivity, pre-loaded MicroSDXC cards with the necessary software can be shipped to ensure a smooth setup process. This approach accommodates both high-speed internet users, who can download the software directly, and those in remote areas with limited access.

---

## B. Power Bank Selection

- **Recommended Specifications:**
  - **Capacity:** 20,000 mAh
  - **Output:** USB-C 18W, Power Delivery 5V/3A
  - **Feature:** Passthrough (charging while in use)

**Remark:** A power bank with a capacity of 20,000 mAh and a 5V/3A output is recommended to ensure reliable power supply for the Raspberry Pi 5. The large capacity allows the power bank to support the device for extended periods, up to 48 hours, especially in situations where multiple devices are connected and running offline. The passthrough feature, which allows the power bank to charge itself while simultaneously powering the Raspberry Pi, ensures uninterrupted operation during power outages. This specification is crucial for maintaining functionality in areas with unstable electrical infrastructure.

---

## C. Network Connections and Equipment

- **Access Point:**
  - **Remark:** The Raspberry Pi integrates an access point with router functionality, which supports wireless connections for over 10 devices within a range of 15-30 square meters indoors. This feature is essential for creating a local network where multiple users can access the EMR4All system simultaneously. Wi-Fi extenders can be used to increase coverage in larger areas or facilities, ensuring that the network remains robust and accessible.

- **Internet Connectivity:**
  - **Dongle Modems:** Suitable for remote access with 2G, 3G, or 4G connectivity.
  - **Existing Wireless Networks:** The system can be configured with a static IP to integrate with local routers or use an extended antenna compatible with Linux to enhance signal reception. This flexibility ensures that the EMR4All system can connect to existing network infrastructures or adapt to available internet solutions.
  - **Mobile Hotspot:** USB connection from a mobile phone has been successfully tested and confirmed to work well for internet connectivity. This option is useful in areas with limited fixed internet access, providing a reliable connection for the EMR4All system.

---

## D. Tablet Devices

### 1. **Tablet Specifications**
- **Recommended:** Tablet with a screen size of 8.7" or 11", display resolution of 800 x 1340 Pixels, at least 4GB RAM, and a minimum of 64GB storage.
  - **Remark:** The recommended tablet specifications ensure that the device can effectively display and interact with the EMR4All system. A screen size of 8.7" to 11" provides adequate space for user interfaces and data entry, while a resolution of 800 x 1340 pixels ensures clear and legible text and images. A minimum of 4GB RAM and 64GB storage are essential to run the system smoothly and store necessary data without performance issues.

### 2. **Tablet Case Options**
- **Option 1:** Shockproof case
  - **Remark:** A shockproof case protects the tablet from physical damage due to drops or impacts, which is particularly important in field settings where equipment may be exposed to rough handling.
- **Option 2:** Touchpad Keyboard Case
  - **Remark:** A touchpad keyboard case combines protection with functionality, offering a keyboard for easier data entry and a touchpad for enhanced navigation. This option is beneficial for users who need to frequently input data and interact with the EMR4All system efficiently.

**Remark:** While the specific tablet model mentioned has been tested and provides reliable performance, users can choose any tablet that meets the specified criteria. It is important to select devices that are compatible with the Raspberry Pi and have appropriate screen resolution to ensure that the EMR4All system is displayed correctly and functions as intended.
