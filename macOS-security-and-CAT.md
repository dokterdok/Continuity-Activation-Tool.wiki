## Introduction

CAT needs to do some deep changes to the system. In order for it to do all the changes needed it needs administrator privileges.
CAT also patches kernel extensions (kexts) to enable all Continuity features. MacOS has several counter measures to prevent modified kexts from being loaded. 
CAT disables these features and they can't be enable again without loosing the kext and the functions of the kext (Bluetooth and WiFi).

Since macOS 10.11 (El Capitan), Apple added even more measures of security, namely SIP (System Integrity Protection, sometimes called Rootless). SIP needs to be disabled BEFORE running CAT by booting into the Recovery Partition (steps below) and can only PARTIALLY be re-enabled after confirming that Continuity works.

All changes to the security features of macOS will be reverted when uninstalling CAT.

### Warning
Running CAT causes security features to be DISABLED ! This will leave your Mac more vulnerable to attacks!

### Disable SIP
1. Reboot your Mac and hold CMD + R
2. Open Utilities - Terminal
3. Type "csrutil disable"
4. Reboot


### Enable SIP partially
1. Reboot your Mac and hold CMD + R
2. Open Utilities - Terminal
3. Type "csrutil enable --without kext"
4. Reboot