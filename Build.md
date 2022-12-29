# Windows

1. Install the QT libraries: You will need to install the QT libraries on your system in order to build a QT project. You can download the QT libraries from the QT website and run the installer to install them on your system.

[Click here](https://www.qt.io/download-qt-installer) to download the QT online installer.

2. Install the QT Creator IDE: The QT Creator Integrated Development Environment (IDE) is a tool that allows you to develop QT applications. You can download the QT Creator from the QT website and run the installer to install it on your system.

3. Download the AutoDrawer source code: You will need to obtain the source code for the AutoDrawer project in order to build it. You can do this by either cloning the project from a version control system like Git, or by downloading a zip file of the source code from a website.

4. Open the AutoDrawer project in QT Creator: Once you have the source code, open QT Creator and choose "Open Project" from the File menu. Navigate to the directory where you downloaded the AutoDrawer source code and select the "AutoDrawer.pro" file to open the project.

5. Configure the build settings: In QT Creator, you can configure the build settings for the AutoDrawer project by clicking on the "Projects" button in the left pane and selecting the "Build & Run" tab. Here you can set the build directory, the build kit, and any other build options you want to use.

6. Build the project: Once you have configured the build settings, you can build the AutoDrawer project by clicking on the "Build" button in the left pane or by choosing "Build Project" from the Build menu. The project will be compiled and linked, and the resulting executable will be placed in the build directory you specified.

7. Run the project: To run the AutoDrawer project, you can click on the "Run" button in the left pane or choose "Run" from the Build menu. This will launch the AutoDrawer executable and you should see the application window appear on your screen.

# Linux
To build for Linux, follow the steps below.


1. Install the QT libraries: You will need to install the QT libraries on your system in order to build a QT project. You can do this by running the following command:

`sudo apt install qt5-default # Ubuntu/Debian-based distributions`

`sudo dnf install qt5-qtbase-devel # Fedora / Red Hat-based distributions`

`sudo pacman -S qt5-base # Arch-based distributions`

`sudo yum install qt5-qtbase-devel # CentOS / RHEL-based distributions`

`sudo zypper install libqt5-qtbase-devel # openSUSE`

`emerge --ask dev-qt/qtcore # Gentoo`

`slackpkg install qt5 # Slackware`

`apk add qt5-qtbase-dev # Alpine`


2. Install the QT Creator IDE: The QT Creator Integrated Development Environment (IDE) is a tool that allows you to develop QT applications. You can install it by running the following command:

`sudo apt-get install qtcreator # Ubuntu/Debian-based distributions`

`sudo dnf install qt-creator # Fedora / Red Hat-based distributions`

`sudo pacman -S qtcreator # Arch-based Distributions`

`sudo yum install qt-creator # CentOS/RHEL-based Distributions`

`sudo zypper install qtcreator # openSUSE`

`emerge qtcreator # Gentoo`

`sudo slackpkg install qtcreator # Slackware`

`sudo apk add qtcreator # Alpine`

`
[QT online installer](https://www.qt.io/download-qt-installer).

3. Download the AutoDrawer source code: You will need to obtain the source code for the AutoDrawer project in order to build it. You can do this by either cloning the project from a version control system like Git, or by downloading a zip file of the source code from a website.

4. Open the AutoDrawer project in QT Creator: Once you have the source code, open QT Creator and choose "Open Project" from the File menu. Navigate to the directory where you downloaded the AutoDrawer source code and select the "AutoDrawer.pro" file to open the project.

5. Configure the build settings: In QT Creator, you can configure the build settings for the AutoDrawer project by clicking on the "Projects" button in the left pane and selecting the "Build & Run" tab. Here you can set the build directory, the build kit, and any other build options you want to use.

6. Build the project: Once you have configured the build settings, you can build the AutoDrawer project by clicking on the "Build" button in the left pane or by choosing "Build Project" from the Build menu. The project will be compiled and linked, and the resulting executable will be placed in the build directory you specified.

7. Run the project: To run the AutoDrawer project, you can click on the "Run" button in the left pane or choose "Run" from the Build menu. This will launch the AutoDrawer executable and you should see the application window appear on your screen.