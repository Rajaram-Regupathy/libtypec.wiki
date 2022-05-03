## Introduction
USB-C port has been widely adopted in the computing  ecosystem with its extended capability of managing power, data, display and tunnel in a single port. Standards governing these ports provide ability to the port and its partner software to define policies that can dynamically change port characteristics. Additionally the policies can also be influenced by the ecosystem, including the USB-C cables that are embedded with ICs to set the characteristics of the cable. This necessitates the end user to be aware of the USB-C device's characteristics along with the Operating System (OS) having capability to present the user with necessary information for better experience.

There are also standards governing the OS <-> platform interaction like the USB Type-C Connector System Software Interface (UCSI) specification or the USB Type-C Bridge Class specification that allows the OS to retrieve necessary details on port activity and present to the user for better user experience (UX).
## typecstatus - Gauge your USB-C port for better UX

‘typecstatus’ is an utility aimed to provide functionality that monitors USB-C ports of the platform and provides notifications to the user on the port status and policy decisions. The utility is based on ‘libtypec’ which provides a UCSI like  interface for the utility to retrieve necessary information. 
### Name
typecstatus - Presents USB Type-C port status
### Synopsis
typecstatus [ options ]
### Description
typecstatus is a utility for monitoring and displaying USB Type-C port status to the user as notifications.
### Options
#### Usage Scenario:
Let us take a scenario of charging over a USB-C port. Unlike legacy charging which comes with proprietary barrel type for  each vendor and fixed power, USB-C power adaptors are compatible across devices and users may need to be aware of the charger compatibility and capability.  

The UCSI specification brings out this detail through “Battery Charging Capability Status” that shall reflect charging conditions if the Platform Policy Manager(PPM) determines if the charger connected is not efficient enough to power the platform. 

According to the UCSI specification example, if the nominal charging rate capability is 45W, slow charging rate capability is indicated when the negotiated power level is between 27W and 45W, very slow charging rate capability is indicated when the negotiated power level is between 15W and 27W and No charging capability is indicated when the negotiated power level is less than 15W.

Here is a initial prototype output for different chargers:

![type1](https://user-images.githubusercontent.com/10556810/166466815-9ec4d775-a1f1-486f-9131-0ed512ff6d41.png)


![type2](https://user-images.githubusercontent.com/10556810/166466978-877e8049-e791-46bf-8d41-893b4f56d789.png)



## Conclusion

USB-C devices are widely available in the market in various forms and end users need to be aware of device compatibility for their usage scenario for better experience. Adequate information to the userspace through OS is important to provide better user experience to the consumer. 

