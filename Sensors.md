These are the sensors compatible with the Arduino code and that were used and tested with the boats. Note that any GPS that sends NMEA data is compatible with the code.

To make the boat autonomous, you need 3 main sensors, a GPS, an IMU/Compass and a Wind sensor (wind direction sensor). Other sensors such as the wind anemometer gives more feature and accuracy to controllers.

When building the boat, it is recommended not to buy the XSens AHRS/IMU. Because it is quite expensive and cheaper IMU exists. What you really need is an IMU with a compass, capable of giving the heading of your boat compared to North. You can make your own software (fusion data) to have that information from simple IMUs too.


| Sensor  | Model | Description | Power |
| ------------- | ------------- | ------------- | ------------- |
| AHRS - IMU  | [XSens Mti-3](https://www.xsens.com/products/mti-1-series/)  | AHRS giving heading relative to true north, contains Accelerometer, Gyroscope and embeded calculator for filtering  | 3.3V  |
| IMU  | [CMPS12](https://robot-electronics.co.uk/cmps12-tilt-compensated-magnetic-compass.html)  | Simple cheap IMU which has internal calibration. Gives euler angles.  | 5V  |
| GPS  | [Adafruit Ultimate GPS](https://www.adafruit.com/product/746)  | Serial communication GPS | 5V  |
| GPS  | [GlobalSat BU-353](https://www.amazon.co.uk/GlobalSat-BU-353-S4-Receiver-SiRF-Black/dp/B008200LHW)  | USB communication GPS  | 5V  |
| Wind Sensor/Wind Anemometer  | [Davis Instrument Anemometer](https://www.davisinstruments.com/product/anemometer-for-weather-monitor-or-wizard/)  | Gives direction and speed  | 5V  |
| Ultrasonic Wind Sensor  | [Calypso Instruments](https://calypsoinstruments.com/shop/product/ultrasonic-wired-wifi-41)  | Gives direction and speed via Bluetooth  | Self-powered  |