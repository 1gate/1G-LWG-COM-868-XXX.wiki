1GATE LoRaWAN Compact Gateway is build around a Raspberry Pi 3 embedded computer and a proprietary RPI HAT LoRa Concentror. Our LoRa concentrator use the Semtech SX1301 digital baseband chip and two Semtech SX1257 RF Front-end transceiver.

GNSS connectivity (u-blox MAX-M8Q) is available as an option.

![LoRa Concentrator](/1gate/1G-LWG-COM-868-XXX/wiki/images/1G-LWG-COM-868-E01.png)

Raspberry Pi 3

![Raspberry Pi 3](/1gate/1G-LWG-COM-868-XXX/wiki/images/Raspberry_Pi_3_Model_B_V1.2.png)

LoRa Concentrator

![LoRa Concentrator](/1gate/1G-LWG-COM-868-XXX/wiki/images/1G-LRC-RD1-868-E11.png)

LoRa Concentrator Block Diagram

![LoRa Concentrator Block Diagram](/1gate/1G-LWG-COM-868-XXX/wiki/images/BRD-00002-X01-BLOCK-DIAGRAM.png)

Raspberry Pi 3 Model B V1.2 GPIO Header

| Description | RPi pin | BCM GPIO | WiringPi | Mode | Usage
| :---: | :---: | :---: | :---: | :---: | :---:
|ID_SD        |27       | GPIO0    |30        |bidir | ID EEPROM
|ID_SC        |28       |GPIO1     |31        |bidir |ID EEPROM
|SDA1         |3        |GPIO2     |8         |bidir |MAX-M8Q DDC
|SCL1         |5        |GPIO3     |9         |bidir |MAX-M8Q DDC
|GPIO4        |7        |GPIO4     |7         |input |MAX-M8Q PPS
|SPI0_CE0_N   |24       |GPIO8     |10        |output|SX1301 SPI
|SPI0_MISO    |21       |GPIO9     |13        |input |SX1301 SPI
|SPI0_MOSI    |19       |GPIO10    |12        |output|SX1301 SPI
|SPI0_CLK     |23       |GPIO11    |14        |output|SX1301 SPI
|TXD0         |8        |GPIO14    |15        |output|MAX-M8Q UART
|RXD0         |10       |GPIO15    |16        |input |MAX-M8Q UART
|GPIO18       |12       |GPIO18    |1         |output|MAX-M8Q Reset
|GPIO25       |22       |GPIO25    |6         |output|SX1301 Reset
|GPIO27       |13       |GPIO27    |2         |output |MAX-M8Q Interruption




