# TL_Config.h specification
    #ifndef TL_CONFIG_H
    #define TL_CONFIG_H

    #include "TL_Device_ID.h"

    #define PLATFORM 1
    #define BOARD 1002
    #define FUNCTION MODULE  
    
    #define FUNCTION_DIGITAL_INPUT 1  
    #define FUNCTION_DIGITAL_OUTPUT 2  
    #define FUNCTION_ANALOG A2  
    #define FUNCTION_ANALOG1 A3  
    #define FUNCTION_ANALOG2 A4 
    #define FUNCTION_PWM 7  
    #define FUNCTION_SPI_MOSI P8_15  
    #define FUNCTION_SPI_MISO P8_16  
    #define FUNCTION_SPI_SS P8_17  
    #define FUNCTION_SPI_SCK P8_18  
    #define FUNCTION_UART_RX 20  
    #define FUNCTION_UART_TX 21  
    #define FUNCTION_I2C_SDA 6  
    #define FUNCTION_I2C_SCL 7
    
    #endif



# Mapping among Device, Functionality and Module

|Device ID|Device Name|Device Function|Device Module|  
|-----|:---------------------------------------------------------------------:|:-------------:|:------------:|    
|1001|LinkIt One|Serial|One_Serial|  
|1001|LinkIt One|Time|One_Time|  
|1001|LinkIt One|Timer|One_Timer|  
|1001|LinkIt One|WiFi|One_WiFi|  
|1001|LinkIt One|GPS|One_GPS|  
|1001|LinkIt One|GPRS|One_GPRS|  
|1001|LinkIt One|Bluetooth|One_Bluetooth|  
|1001|LinkIt One|Storage|One_SD|  
|1001|LinkIt One|Audio|One_Audio|  
|1001|LinkIt One|LED|One_LED|  
|1001|LinkIt One|File|One_File|  
|1002|Arduino Uno|Serial|Arduino_Serial|  
|1002|Arduino Uno|Time|Arduino_Time|  
|1002|Arduino Uno|Timer|Arduino_Timer|  
|1002|Arduino Uno|LED|Arduino_LED|  
|1002|Arduino Uno|File|Arduino_File|  
|1002|Arduino Uno|TCP|Arduino_TCP|  
|1002|Arduino Uno|MQTT|Arduino_MQTT|  
|1002|Arduino Uno|HTTP|Arduino_HTTP|  
|1003|Raspberry Pi|Serial|RPI_Serial|  
|1003|Raspberry Pi|Time|RPI_Time|  
|1003|Raspberry Pi|Timer|RPI_Timer|  
|1003|Raspberry Pi|Audio|RPI_Audio|  
|1003|Raspberry Pi|Storage|RPI_SD|  
|1003|Raspberry Pi|Wire|RPI_Wire|  
|1003|Raspberry Pi|TCP|RPI_TCP|  
|1003|Raspberry Pi|MQTT|RPI_MQTT|  
|1003|Raspberry Pi|HTTP|RPI_HTTP|  
|1003|Raspberry Pi|File|RPI_File|  
|1004|BeagleBone Green|Serial|BBB_Serial|  
|1004|BeagleBone Green|Time|BBB_Time|  
|1004|BeagleBone Green|Timer|BBB_Timer|  
|1004|BeagleBone Green|Storage|BBB_SD|  
|1004|BeagleBone Green|LED|BBB_LED|  
|1004|BeagleBone Green|Wire|BBB_Wire|  
|1004|BeagleBone Green|TCP|BBB_TCP|  
|1004|BeagleBone Green|File|BBB_File|  
|1004|BeagleBone Green|MQTT|BBB_MQTT|  
|1004|BeagleBone Green|HTTP|BBB_HTTP|  
|1005|BeagleBone Black|Serial|BBB_Serial|  
|1005|BeagleBone Black|Time|BBB_Time|  
|1005|BeagleBone Black|Timer|BBB_Timer|  
|1005|BeagleBone Black|Storage|BBB_SD|  
|1005|BeagleBone Black|LED|BBB_LED|  
|1005|BeagleBone Black|Wire|BBB_Wire|  
|1005|BeagleBone Black|File|BBB_File|  
|1005|BeagleBone Black|TCP|BBB_TCP|  
|1005|BeagleBone Black|MQTT|BBB_MQTT|  
|1005|BeagleBone Black|HTTP|BBB_HTTP|  
|1006|BeagleBone Green Wireless|Serial|BBB_Serial|  
|1006|BeagleBone Green Wireless|Time|BBB_Time|  
|1006|BeagleBone Green Wireless|Timer|BBB_Timer|  
|1006|BeagleBone Green Wireless|Storage|BBB_SD|  
|1006|BeagleBone Green Wireless|Wire|BBB_Wire|  
|1006|BeagleBone Green Wireless|LED|BBB_LED|  
|1006|BeagleBone Green Wireless|TCP|BBB_TCP|  
|1006|BeagleBone Green Wireless|MQTT|BBB_MQTT|  
|1006|BeagleBone Green Wireless|HTTP|BBB_HTTP|  
|1006|BeagleBone Green Wireless|File|BBB_File|  
|1006|BeagleBone Green Wireless|WiFi|BBB_WiFi|  
|1006|BeagleBone Green Wireless|Bluetooth|BBB_Bluetooth|  
|1007|Arduino MICRO|Serial|Arduino_Serial|  
|1007|Arduino MICRO|Time|Arduino_Time|  
|1007|Arduino MICRO|Timer|Arduino_Timer|  
|1007|Arduino MICRO|LED|Arduino_LED|  
|1008|Arduino MEGA 2560|Serial|Arduino_Serial|  
|1008|Arduino MEGA 2560|Time|Arduino_Time|  
|1008|Arduino MEGA 2560|Timer|Arduino_Timer|  
|1008|Arduino MEGA 2560|LED|Arduino_LED|  
|1008|Arduino MEGA 2560|TCP|Arduino_TCP|  
|1008|Arduino MEGA 2560|MQTT|Arduino_MQTT|  
|1008|Arduino MEGA 2560|HTTP|Arduino_HTTP|  
|1008|Arduino MEGA 2560|File|Arduino_File|  
|1009|Arduino Due|Serial|Arduino_Serial|  
|1009|Arduino Due|Time|Arduino_Time|  
|1009|Arduino Due|Timer|Arduino_Timer|  
|1009|Arduino Due|Audio|Arduino_Audio|  
|1009|Arduino Due|LED|Arduino_LED|  
|1009|Arduino Due|TCP|Arduino_TCP|  
|1009|Arduino Due|MQTT|Arduino_MQTT|  
|1009|Arduino Due|HTTP|Arduino_HTTP|  
|1009|Arduino Due|File|Arduino_File|  
|1010|Arduino Nano|Serial|Arduino_Serial|  
|1010|Arduino Nano|Time|Arduino_Time|  
|1010|Arduino Nano|Timer|Arduino_Timer|  
|1010|Arduino Nano|LED|Arduino_LED|  
|1011|Tiny BLE|Time|Mbed_Time|  
|1011|Tiny BLE|LED|Mbed_LED|  
|1011|Tiny BLE|Bluetooth|Mbed_Bluetooth|  
|1011|Tiny BLE|Accelerometer|Mbed_Accelerometer|  
|1011|Tiny BLE|Gyro|Mbed_Gyro|  
|2001|Wifi Shield V2.0|WiFi|WiFly|  
|2002|SIM808 Shield|GPRS|SIM_GPRS|  
|2002|SIM808 Shield|GPS|SIM_GPS|  
|2003|SD Card Shield V4|Storage|SD_Shield|  
|2004|Bluetooth Shield|Bluetooth|Bluetooth|  
|2005|GPRS Shield V2.0|GPRS|GPRS|  
|2006|NFC Shield V2.0|NFC|NFC|  
|2007|Base Shield for IOIO-OTG|NULL|NULL|  
|2008|Mega Shield|NULL|NULL|  
|2009|Ethernet Shield V1.0|Wire|ETH|  
|2010|Base Shield V2(5V)|NULL|NULL|  
|2011|GrovePi+|NULL|NULL|  
|2012|GrovePi|NULL|NULL|  
|2013|Base Shield V2(3V3)|NULL|NULL|  
|3001|Grove Digital Light Sensor|Light|Grove_Digital_Light|  
|3002|Grove 125KHz RFID Reader|NFC|Grove_RFID|  
|3003|Grove 2-Coil Latching Relay|Relay|Grove_Latching_Relay|  
|3004|Grove 3-Axis Analog Accelerometer|Accelerometer|Accelerometer_Analog|  
|3005|Grove 3-Axis Digital Accelerometer(1.5g)|Accelerometer|Accelerometer_Digital1.5|  
|3006|Grove 3-Axis Digital Compass|Compass|Grove_Compass|  
|3007|Grove Single Axis Analog Gyro|Gyro|Grove_Gyro_Single|  
|3008|Grove 3-Axis Digital Gyro|Gyro|Grove_Gyro3|  
|3009|Grove 4-Digit Display|Display|Grove_Digital_Display|  
|3010|USB WiFi Adapter|WiFi|WiFi_USB|  
|3011|Grove Air Quality sensor v1.3|Air_Quality|Grove_Air_Quality|  
|3012|Grove Alcohol Sensor|Alcohol|Grove_Alcohol|  
|3013|Grove 80cm Infrared Proximity Sensor|Infrared_Proximity|Grove_Infrared_Proximity|  
|3014|Grove High Temperature Sensor|Temperature|Grove_High_Temperature|  
|3015|Grove BLE(V1)|Bluetooth|Grove_BLE|  
|3016|Grove BLE (dual model) v1.0|Bluetooth|DUAL_BLE|  
|3017|Grove CO2 Sensor|CO2|Grove_CO2|  
|3018|Grove GPS|GPS|U_BLOX|  
|3019|Grove Dust Sensor|PM25|Grove_Dust|  
|3020|Grove Infrared Emitter|Infrared_Send|Infrared_Send|  
|3021|Grove Infrared Receiver|Infrared_Receive|Infrared_Receive|  
|3022|Grove Infrared Temperature Sensor|Temperature|Grove_Infrared_Temperature|  
|3023|Grove Light Sensor|Light|Grove_Light|  
|3024|Grove Loudness Sensor|Sound|Grove_Loudness|  
|3025|Grove Luminance Sensor|Light|Grove_Luminance|  
|3026|Grove NFC Reader|NFC|Grove_NFC_Recorder|  
|3027|Grove NFC Tag|NFC|Grove_NFC_Tag|  
|3028|Grove Recorder|Sound_Recoder|Grove_Sound_Recoder|  
|3029|Grove Sound Recorder|Sound_Recoder|Grove_Sound_Recoder|  
|3030|Grove Sound Sensor|Sound|Grove_Sound|  
|3031|Grove Temperature and Humidity Sensor Pro|Temperature|DHT22|  
|3031|Grove Temperature and Humidity Sensor Pro|Humidity|DHT22|  
|3032|Grove Temperature and Humidity Sensor|Temperature|DHT11|  
|3032|Grove Temperature and Humidity Sensor|Humidity|DHT11|  
|3033|Grove Temperature Sensor|Temperature|Grove_Temperature|  
|3034|Grove Tempture&Humidity Sensor (High-Accuracy &Mini) v1.0|Temperature|TH02|  
|3034|Grove Tempture&Humidity Sensor (High-Accuracy &Mini) v1.0|Humidity|TH02|  
|3035|SDS018|PM25|SDS018|  
|3036|DN7C3CA006|PM25|DN7C3CA006|  
|3037|Grove Uart Wifi|WiFi|ESP8266|  
|3038|Grove Infrared Reflective Sensor|Infrared_Reflective|Infrared_Reflective|  
|3039|Grove Gas Sensor(O2)|O2|Grove_O2|  
|3040|Grove Gas Sensor(MQ5)|Gas|Grove_MQ5|  
|3041|Grove Gas Sensor(MQ3)|Gas|Grove_MQ3|  
|3042|Grove Water Sensor|Water|Grove_Water|  
|3043|Grove Barometer Sensor (BMP180)|Temperature|BMP180|  
|3043|Grove Barometer Sensor (BMP180)|Barometer|BMP180|  
|3044|Grove Barometer Sensor|Temperature|Grove_Barometer|  
|3044|Grove Barometer Sensor|Barometer|Grove_Barometer|  
|3045|Grove Barometer (High-Accuracy)|Temperature|Grove_Barometer_HA|  
|3045|Grove Barometer (High-Accuracy)|Barometer|Grove_Barometer_HA|  
|3046|Grove 3-Axis Digital Accelerometer(16g)|Accelerometer|Accelerometer_Digital16|  
|3047|Grove 3-Axis Digital Accelerometer(400g)|Accelerometer|Accelerometer_Digital400|  
|3048|Grove IMU 9DOF v1.0|Accelerometer|Grove_IMU9|  
|3048|Grove IMU 9DOF v1.0|Gyro|Grove_IMU9|  
|3048|Grove IMU 9DOF v1.0|Magnet|Grove_IMU9|  
|3049|Grove IMU 10DOF|Accelerometer|Grove_IMU10|  
|3049|Grove IMU 10DOF|Gyro|Grove_IMU10|  
|3049|Grove IMU 10DOF|Magnet|Grove_IMU10|  
|3049|Grove IMU 10DOF|Barometer|Grove_IMU10|  
|3050|Wrobot Light Sensor|Light|Wrobot_Light|  
|3051|Mini Luminance Sensor|Light|Mini_Luminance|  
|3052|ESP8266 WiFi Module|Wifi|ESP8266|  
|3053|Grove HCHO Sensor|HCHO|Grove_HCHO|  
|3054|Soil Moisture Analog Sensor|Soil_Humidity|Soil_Moisture_Analog|  
|3055|MG811 CO2 Gas Sensor|CO2|MG811|  
|3056|Grove Moisture Sensor|Soil_Humidity|Grove_Moisture|  
|3057|Pimoroni Unicorn HAT|LED|LED_Matrix|  
|3058|Adafruit DotStar Digital LED Strip - White 60 LED - Per Meter - WHITE|LED|LED_Strip|  
|3059|Pixie - 3W Chainable Smart LED Pixel|LED|LED_Pixel|  
|3060|NeoPixel NeoMatrix 8x8 - 64 RGB LED|LED|LED_Matrix|  
|3061|Grove Relay|Relay|Grove_Relay|  
|3062|USB Microphone For Raspberry Pi|Voice|Voice_USB|  
|3063|Grove - LCD RGB Backlight|Display|Grove_LCD_RGB|  
|3064|Grove DC Motor|Motor|Grove_DC_Motor|  
|3065|Grove Finger Clip Heart Rate Sensor|Heart_Rate|Grove_Finger_Clip_Heart_Rate|  
|3066|Grove GSR Sensor|Skin_Current|Grove_GSR|  
|3067|Grove Chainable RGB LED|Bulb|Grove_Chainable_RGB_Bulb|  
|3068|Grove-Mini I2C Motor Driver|Car|Grove_Car|  
|3069|Grove Red LED|LED|Grove_LED|  
|3070|Grove Servo|Servo|Grove_Servo|  

# Platform

|Board ID|Board Name|Platform ID|  
|-----|:----------------------------------:|:-------------:|  
|1002|Arduino Uno|1|  
|1007|Arduino MICRO|1|  
|1008|Arduino MEGA 2560|1|  
|1009|Arduino Due|1|  
|1010|Arduino Nano|1|  
|1001|Linkit One|2|  
|1004|BeagleBone Green|3|  
|1005|BeagleBone Black|3|  
|1006|BeagleBone Green Wireless|3|  
|1003|Raspberry Pi|4|  
|1011|Tiny BLE|5|  