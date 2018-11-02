# Bluetooth Broadcasting with Raspberry Pi 
using hci config and hcitool
## hciconfig
> hciconfig [-a] hciX [command [command parameters]] 

 hciconfig is used to configure Bluetooth devices. hciX is the name of a Bluetooth device installed in the system. If hciX is not given, hciconfig prints name and basic information about all the Bluetooth devices installed in the system. If hciX is given but no command is given, it prints basic information on device hciX only. Basic information is interface type, BD address, ACL MTU, SCO MTU, flags (up, init, running, raw, page scan enabled, inquiry scan enabled, inquiry, authentication enabled, encryption enabled).   

## hcitool
Example Code:
> sudo hcitool -i hci0 cmd 0x08 0x0008 17 02 01 06 03 03 aa fe 0f 16 aa fe 10 00 03 77 65 62 67 61 7a 65 72 08 00 00 00 00 00 00 00 00

> hcitool [-i <hciX>] [command [command parameters]]

hcitool is used to configure Bluetooth connections and send some special command to Bluetooth devices. If no command is given, or if the option -h is used, hcitool prints some usage information and exits.

> -i <hciX> 

The command is applied to device hciX , which must be the name of an installed Bluetooth device. If not specified, the command will be sent to the first available Bluetooth device.

> cmd ogf ocf [parameters]
    Submit an arbitrary HCI command to local device. ogf, ocf and parameters are hexadecimal bytes. 

Each command is assigned a 2 byte Opcode used to uniquely identify different
types of commands. The Opcode parameter is divided into two fields, called
the OpCode Group Field (OGF) and OpCode Command Field (OCF). The
OGF occupies the upper 6 bits of the Opcode, while the OCF occupies the
remaining 10 bits

> 0x08 

OGF = Operation Group Field = Bluetooth Command Group = 0x08

> 0x0008

OCF = Operation Command Field = HCI_LE_Set_Advertising_Data = 0x0008

Followed by the advertising data.

## Configuration needed to broadcast 
* enable bluetooth device
>  sudo hciconfig hci0 up
* set the device to "advertise and not-connectable"
> sudo hciconfig hci0 leadv 3
* enter advertising data
> sudo hcitool -i hci0 cmd 0x08 0x0008 17 02 01 06 03 03 aa fe 0f 16 aa fe 10 00 03 77 65 62 67 61 7a 65 72 08 00 00 00 00 00 00 00 00



## Sources
* https://www.real-world-systems.com/docs/hcitool.1.html
* https://www.silabs.com/community/wireless/bluetooth/knowledge-base.entry.html/2017/02/10/bluetooth_advertisin-hGsf
* http://dubsman.gitlab.io/posts/what-the-hell-does-hci-tool-do.html
* https://linux.die.net/man/1/hcitool
* https://hackaday.io/project/10314-raspberry-pi-3-as-an-eddystone-url-beacon
* https://stackoverrun.com/de/q/6055021