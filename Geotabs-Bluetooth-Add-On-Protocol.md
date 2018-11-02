# Geotabs Bluetooth Add-On Protocol

The Sensor Box is at able to detect the following Informations: 

* Temperature

  Temperature uses in the MyGeotab SDK the identifier 0x07. The identifier is followed by three bytes of data, which must be converted into FP24. The information is stored in degrees celsius.

* Relative Humidity

  Relative Humidity uses in the MyGeotab SDK the identifier 0x09. The identifier is followed by three bytes of data, which must be converted into FP24. The information is stored in percent.


* Barometric Pressure

  Barometric Pressure uses in the MyGeotab SDK the identifier 0x0A. The identifier is followed by three bytes of data, which must be converted into FP24. The information is stored in Pascals, therefore a conversion to hPa is not necessary.


* PM2.5

  PM2.5 is not represented by an identifier. The legal maximum limit is set to 25ug/m^3, therefore all necessary data can be stored in 1 byte of data (representing values between 0 and 255). A possible byte is 0xE6.

* PM10

  PM2.5 is not represented by an identifier. The legal maximum limit is set to 50ug/m^3, therefore all necessary data can be stored in 1 byte of data (representing values between 0 and 255). A possible byte is 0xE7.

## Advertising Packet
A possible advertising packet is displayed and explained in the following image: 
https://github.com/AirQualityGermany/Cooperation-RWTH-and-Geotab/blob/master/BluetoothBroadcasting/Broadcastdesign_v1_0.pdf




## Source
https://geotab.github.io/sdk/hardware/addon-protocols/ble/

