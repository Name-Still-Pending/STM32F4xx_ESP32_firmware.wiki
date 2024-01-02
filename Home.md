# Welcome to the STM32F4xx_ESP32_firmware wiki!
## Table of contents
1. [Introduction](#1-introduction)
2. [Compatibility](#2-compatibility)
3. [Installation guide](#3-installation-guide)
4. [Configuration](#4-configuration)
5. [Examples](#5-examples)
6. Troubleshooting, tips & tricks
7. Known limitations

***

## 1. Introduction

Stuff & things

## 2. Compatibility

* Hardware:
    * STM32F4xx microcontroller.
    * Espressif ESP32 Mini-1 WiFi module.
* Software:
    * FreeRTOS (with CMSIS v2)

## 3. Installation Guide ([link](https://github.com/Name-Still-Pending/STM32F4xx_ESP32_firmware/wiki/Installation-guide))
## 4. Configuration
Configuration option predefines are in [MQTT_dispatcher_config.h](https://github.com/Name-Still-Pending/STM32F4xx_ESP32_firmware/blob/main/Include/MQTT_dispatcher_config.h) and [esp32_manager_config.h](https://github.com/Name-Still-Pending/STM32F4xx_ESP32_firmware/blob/main/Include/esp32_manager_config.h). DO NOT EDIT THOSE FILES, instead overwrite the values by defining them in main.c or using compiler options (preferred for sensitive information like passwords).

The only required (by default) settings are WIFI_SSID, WIFI_PASS, MQTT_BROKER_IP, MQTT_BROKER_PORT (if it's not 1883) and USED_UART (if you're not using USART2).

## 5. Examples
You will need a running MQTT broker and a configured connection. For MQTT API use example, see [Wifi_MQTT_Example.c](https://github.com/Name-Still-Pending/STM32F4xx_ESP32_firmware/blob/main/Src/Wifi_MQTT_Example.c) and [Wifi_MQTT_Example.h](https://github.com/Name-Still-Pending/STM32F4xx_ESP32_firmware/blob/main/Include/Wifi_MQTT_Example.h)


