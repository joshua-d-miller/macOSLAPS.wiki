> **📘 macOSLAPS 4.0 has new documentation: [joshua-d-miller.com/macOSLAPS](https://joshua-d-miller.com/macOSLAPS/).**
> This wiki describes **macOSLAPS 3.x** and is no longer updated. Upgrading? Read [Upgrading from 3.x](https://joshua-d-miller.com/macOSLAPS/upgrading/) first.

#### Introduction

In macOS 10.13, Apple switch their filesystem from `HFS+` to `APFS`. With this change, all users that are either FileVault enabled or have the ability to modify the disk in recovery are supplied with what is called a `secureToken`. This **token** is vital to the operation of the account having the ability to modify current, add and remove FileVault users or authorized users in the Recovery partition.

#### What this means for your LAPS Admin

Because of this change, your administrator most likely has a `secureToken`. To account for this change with macOSLAPS, the `FirstPass` key was introduced. This key allows the Apple Administrator to specify the first password of the newly created administrator account. macOSLAPS will use this password one time and then store all new passwords in the `System` keychain for future password changes. When a user has a `secureToken`, the old password **MUST** be known to macOSLAPS or the password change will fail.

#### 10.15 and beyond

If you are managing your device with an MDM then you are most likely aware of the **bootstrap token**. What this token does is grants Active Directory users (10.15) or any users (11+) the ability to unlock the disk or Recovery via a `secureToken`. If you are running this binary on these newer OS versions it is **HIGHLY** encouraged to specify the `FirstPass` key to ensure proper rotation.

#### Workflow

##### First Run
This rough chart shows how the first run works  

Local Admin &#8594; Has `secureToken` &#8594; Yes &#8594; Use `FirstPass` Key &#8594; Use `System` Keychain to Store Password  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&#8595;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&#8593;  
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;No&emsp;&emsp;&emsp;&emsp;&#8594;&emsp;&emsp;&emsp;Change Password&emsp;&#8594;&emsp;&emsp;&emsp;&emsp;&#8593;  

##### Subsequent Runs
This rough chart shows how routine runs of macOSLAPS work 
 
Local Admin &#8594; Load Password from `SystemKeychain` &#8594; Change Password &#8594; Store new password in `System` Keychain