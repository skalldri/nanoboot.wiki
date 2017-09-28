# DISCLAIMER
This page represents a proposed design for a Fastboot-over-Bluetooth protocol. It is not an official Fastboot implementation, and is not officially supported by any Fastboot client.

# Fastboot Protocol
The original fastboot protocol is defined [here](https://android.googlesource.com/platform/system/core/+/master/fastboot). The original implementation supports TCP/IP, UDP/IP, and USB.

Fastboot over Bluetooth is designed to imitate the Fastboot over USB protocol.

# Bluetooth Protocol
Fastboot over Bluetooth uses the RFCOMM Bluetooth Protocol, as it is widely supported by different platforms and is easy to support from existing applications. RFCOMM devices present as a serial sort on the host device.

# Communication Protocol
Once a connection is established, the standard fastboot protocol is used to communicate with the device.

# Fastboot Variables
There are no extra fastboot variables at this time.

# Fastboot Commands
There are no extra fastboot commands at this time.