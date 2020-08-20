# 1 Overview
- Start with the NXP i.mx8 Android™ User's Guide Rev. android-10.0.0_2.3.0 — 15 July 2020.  It's available on this repository.
- Follow this document to build Android from the source.
- I'm running Ubuntu 18.04 on my host machine
  
# 2 Preparation
## 2.1 Setting up your computer
- Install the packages on the Android website http://source.android.com/source/initializing.html 
  - `sudo apt-get install git-core gnupg flex bison build-essential zip curl zlib1g-dev gcc-multilib g++-multilib libc6-dev-i386 lib32ncurses5-dev x11proto-core-dev libx11-dev lib32z1-dev libgl1-mesa-dev libxml2-utils xsltproc unzip fontconfig`
  
- Configure the host to setup the device for development https://developer.android.com/studio/run/device.html#setting-up.
  **Just do step 2 for now:**
  - There are two things that need to be set up correctly: each user that wants to use adb needs to be in the plugdev group, and the system needs to have udev rules installed that cover the device. 
  - **plugdev group**:Add yourself to the plugdev group:
```
sudo usermod -aG plugdev $LOGNAME
```
> Note that groups only get updated on login, so you'll need to log out for this change to take effect. When you log back in, you can use id to check that you're now in the plugdev group.
> To see if you are in the pludev group: `groups <user-name>`
  - **udev rules**: The android-sdk-platform-tools-common package contains a community-maintained default set of udev rules for Android devices. To install:
```
apt-get install android-sdk-platform-tools-common
```

Note that groups only get updated on login, so you'll need to log out for this change to take effect. When you log back in, you can use id to check that you're now in the plugdev group.

udev rules: The android-sdk-platform-tools-common package contains a community-maintained default set of udev rules for Android devices. To install:
```
apt-get install android-sdk-platform-tools-common
```



