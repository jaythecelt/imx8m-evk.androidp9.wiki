# 1 Overview
- This page describes how I setup my host Linux machine, built and deployed Android 10 on the IMX8M-EVK Rev B.
- My host is Ubuntu 18.04 on an Intel NUC.
- I mostly followed the NXP i.mx8 Android™ User's Guide Rev. android-10.0.0_2.3.0 — 15 July 2020.  It's available on this repository.
> https://developer.ridgerun.com/wiki/index.php?title=IMX8/iMX8MEVK/Android/Building_Android is also a good reference  
- **Note**: This wiki describes the steps I performed for my particular use case.  Your mileage may vary.

Useful Links:
- [i.MX Software and Development Tools ](https://www.nxp.com/design/software/embedded-software/i-mx-software:IMX-SW)


  
# 2 Preparation
## 2.1 Setting up your computer

- Create the folder structure on the host.  This is what I used, you can use whatever structure makes sense for you:
```
~/imx8/evk
~/imx8/evk/android10
```
- Install the docs in this repo:  
```
git init
git clone https://github.com/jaythecelt/imx8m-evk.androidp9.git
```
 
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
  
- Back to the **Android Users' Guide**
- Install:
```
sudo apt-get install uuid uuid-dev
sudo apt-get install zlib1g-dev liblz-dev
sudo apt-get install liblzo2-2 liblzo2-dev
sudo apt-get install lzop
sudo apt-get install git-core curl
sudo apt-get install u-boot-tools
sudo apt-get install mtd-utils
sudo apt-get install android-tools-fsutils
sudo apt-get install openjdk-8-jdk
sudo apt-get install device-tree-compiler
sudo apt-get install gdisk
sudo apt-get install m4
sudo apt-get install libz-dev
sudo apt-get install bison
sudo apt-get install flex
sudo apt-get install libssl-dev
sudo apt-get install gcc-multilib
```
  
Update the default Java version:
```
sudo update-alternatives --config java
sudo update-alternatives --config javac
```
  
- If needed, set the creds for git:
  - `git config --global user.name "<user-name>"`
  - `git config --global user.email "<email>"`
  - `git config --global user.password "<password>"`

 
# 3 Build Android 10
## Gitting i.MX Android release source code
All of the git repos for Android are [here](https://android.googlesource.com/), but we're only interested in the source for Android 10 on the imx8m-evk.  Download the following (from the [EVK site](https://www.nxp.com/design/development-boards/i-mx-evaluation-and-development-boards/evaluation-kit-for-the-i-mx-8m-applications-processor:MCIMX8M-EVK), under 'Software'.  You'll need an NXP account for this):  
- [Q10.0.0_2.3.0_ANDROID_SOURCE](https://www.nxp.com/webapp/Download?colCode=Q10.0.0_2.3.0_ANDROID_SOURCE&appType=license)
- [Q10.0.0_2.3.0_DEMO_8MQ](https://www.nxp.com/webapp/Download?colCode=Q10.0.0_2.3.0_DEMO_8MQ&appType=license)  
  
**Note**: _The_ `Q10.0.0_2.3.0_ANDROID_SOURCE` _file was downloaded as_ `imx-android-10.0.0_2.3.0.tar.gz` _and_ `Q10.0.0_2.3.0_DEMO_8MQ` _was downloaded as_ `android-10.0.0_2.3.0_image_8mqevk.tar.gz`.  
_Not sure why the names don't match, but I renamed them to_ `Q10.0.0_2.3.0_ANDROID_SOURCE and Q10.0.0_2.3.0_DEMO_8MQ` _respectively ... 
just because the former are clearer names than the latter ... just be aware of the discrepancy_.  
**Note**: _You don't need Q10.0.0_2.3.0_DEMO_8MQ, but download it anyway_
  
> `Q10.0.0_2.3.0_ANDROID_SOURCE.tar.gz` == `imx-android-10.0.0_2.3.0.tar.gz`  
> `Q10.0.0_2.3.0_DEMO_8MQ.tar.gz`       == `android-10.0.0_2.3.0_image_8mqevk.tar.gz`.  


```
cd ~/imx8/evk/android10
tar xzvf zip/Q10.0.0_2.3.0_ANDROID_SOURCE.tar.gz
```
The i.MX Android release source code consists of three parts:  
- NXP i.MX public source code, which is maintained in the [CodeAurora Forum repository](https://www.codeaurora.org/projects/i-mx).
- AOSP Android public source code, which is maintained in [android.googlesource.com](https://android.googlesource.com/).
- NXP i.MX Android proprietary source code package, which is maintained in www.NXP.com
  
## Setup the build
Run these to set up the build:
```
cd ~/imx8/evk/android10
mkdir bin
curl https://storage.googleapis.com/git-repo-downloads/repo > ./bin/repo
chmod a+x ./bin/repo
export PATH=${PATH}:~/imx8/evk/android10/bin
source ./imx-android-10.0.0_2.3.0/imx_android_setup.sh
```
By default, the imx_android_setup.sh script will create the source code build environment in the
folder _<current-folder>_/android_build  
  
${MY_ANDROID} will be referred as the i.MX Android source code root directory in all i.MX Andorid
release documentation.  
```
cd .. # to ~/imx8/evk/android10
export MY_ANDROID=`pwd`/android_build
cd android_build # Back to ~/imx8/evk/android10/android_build
```

***

### I don't know what this means ... diff --git says the --git option does not exist.  
> In the imx_android_setup.sh script, a .xml file which contains the code repository information is specified. Code
> repository revision is specified with the release tag in this file. The release tag should not be moved when the code
> is externally released, so no matter when the imx_android_setup.sh is executed, the working area of code
> repositories synchronized by this script are the same.
> If i.MX Android team has critical fixes on the released code, another .xml file is created to help customers to
> synchronize the code. Then customers need to modify the imx_android_setup.sh. For this release, make the
> following changes on the script:  
```
diff --git a/imx_android_setup.sh b/imx_android_setup.sh
index 324ec67..4618679 100644
--- a/imx_android_setup.sh
+++ b/imx_android_setup.sh
@@ -26,7 +26,7 @@ if [ ! -d "$android_builddir" ]; then
 # Create Android build directory if it does not exist.
 mkdir "$android_builddir"
 cd "$android_builddir"
- repo init -u https://source.codeaurora.org/external/imx/imx-manifest.git -
b imx-android-10 -m imx-android-10.0.0_2.3.0.xml
+ repo init -u https://source.codeaurora.org/external/imx/imx-manifest.git -
b imx-android-10 -m rel_android-10.0.0_2.3.0.xml
 rc=$?
 if [ "$rc" != 0 ]; then
 echo "---------------------------------------------------"
```

***





