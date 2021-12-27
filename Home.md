## Getting Started with macOSLAPS

#### Overview
Swift binary that is installed on local macOS clients to perform randomization of a local administrator password on the device. Adds the functionality of LAPS for Windows to macOS clients.

####  Where to Download
A package installer is available under **[Releases](https://github.com/joshua-d-miller/macOSLAPS/releases)**

#### Setup
Please see Active Directory Setup or Local / MDM Setup for information on configuring macOSLAPS for these environments.

#### Requirements
  - Active Directory
    - **Local Administrator Account** - The name of the local administrator account you want to manage
    - **Writable Domain Controller** - Allows the computer to write the password and expiration to Active Directory
    - **Connecting to AD via On Premise or VPN** - Since we are using Active Directory you will need to be able to talk to your Domain
  - Local
    - **Local Administrator Account** - The name of the local administrator account you want to manage
    - **MDM** - Needed as a location to store the password besides locally