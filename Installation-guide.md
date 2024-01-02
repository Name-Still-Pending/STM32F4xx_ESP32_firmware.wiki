## 1. Including files
Clone this repository somewhere into your project directory:
```
git clone https://github.com/Name-Still-Pending/STM32F4xx_ESP32_firmware.git
```
Or add it as a submodule, which is preferred if you're working in a repository:
```
git submodule add https://github.com/Name-Still-Pending/STM32F4xx_ESP32_firmware.git
```
The folder STM32F4xx_ESP32_firmware should appear in your project explorer (after you refresh the project)

![slika](https://github.com/Name-Still-Pending/STM32F4xx_ESP32_firmware/assets/60173410/a1a4a041-d1d5-48e9-b485-fa253944fd59))

Make sure its subdirectories 'Include' and 'Src' aren't excluded from build and that they are added to include paths.

![slika](https://github.com/Name-Still-Pending/STM32F4xx_ESP32_firmware/assets/60173410/9d7b70ae-bce2-4228-9edf-a3a76605b584)

![slika](https://github.com/Name-Still-Pending/STM32F4xx_ESP32_firmware/assets/60173410/57c52c0c-3755-4b75-baca-88375e4a7404)


## 2. Configuring USART
For this example, we will be using USART2 with PA2 as TX and PA3 as RX.
### 2.1 Settings
Set your chosen USART to asynchronous mode and configure it like so:

![slika](https://github.com/Name-Still-Pending/STM32F4xx_ESP32_firmware/assets/60173410/b741b9d7-0524-4e7f-86fe-60235a7f6be1)

### 2.2 Interrupts
Enable global interrupts. Check your NVIC configuration to make sure they are enabled.

![slika](https://github.com/Name-Still-Pending/STM32F4xx_ESP32_firmware/assets/60173410/63c50736-cb54-41d0-8d63-ab0f33a81e38)

With this, your USART is configured.

## 3. Code editing

1. Define which U(S)ART device you're using, with a predef in your **main.h** file.

![slika](https://github.com/Name-Still-Pending/STM32F4xx_ESP32_firmware/assets/60173410/f98086c3-7f4c-4587-9da1-93c461ca4351)

2. Include [usart_rx_queue.h](https://github.com/Name-Still-Pending/STM32F4xx_ESP32_firmware/blob/main/Include/usart_rx_queue.h) in **stm32f4xx_it.x** put the **USART_QUEUE_RX_ISR_SNIPPET** macro into your chosen USART's interrupt service routine.

![slika](https://github.com/Name-Still-Pending/STM32F4xx_ESP32_firmware/assets/60173410/05812892-15d7-49f9-8981-4a1bb6449b76)
![slika](https://github.com/Name-Still-Pending/STM32F4xx_ESP32_firmware/assets/60173410/cf94e6e5-bd3c-44e8-b44d-f5ac6737e522)

3. Include [esp32_manager.h](https://github.com/Name-Still-Pending/STM32F4xx_ESP32_firmware/blob/main/Include/esp32_manager.h) in your **main.c**, add the **EXTERN_TASK_HANDLES** macro to your private variables section, and call **esp32_init(&<your_chosen_uart_handle>)** in **main()** (before osKernelStart()). You should check the function's output to make sure it executed successfully.

![slika](https://github.com/Name-Still-Pending/STM32F4xx_ESP32_firmware/assets/60173410/a274e6c4-77a1-48a7-bf78-f3be7839c143)
![slika](https://github.com/Name-Still-Pending/STM32F4xx_ESP32_firmware/assets/60173410/a55449ad-bc69-4d26-b0b9-89b17bff10f9)
![slika](https://github.com/Name-Still-Pending/STM32F4xx_ESP32_firmware/assets/60173410/ba0cc93e-0ee3-4bb9-8778-029b61f290ef)

Note that you still need to configure some settings to enable WiFi connection (see [esp32_manager_config.h](https://github.com/Name-Still-Pending/STM32F4xx_ESP32_firmware/blob/main/Include/esp32_manager_config.h).

4. To enable the use of MQTT dispatcher, include [MQTT_dispatcher.h](https://github.com/Name-Still-Pending/STM32F4xx_ESP32_firmware/blob/main/Include/MQTT_dispatcher.h)) in your **main.c** and call **mqtt_init()**.

![slika](https://github.com/Name-Still-Pending/STM32F4xx_ESP32_firmware/assets/60173410/4fa6c860-4130-476a-b9fa-049343756387)
![slika](https://github.com/Name-Still-Pending/STM32F4xx_ESP32_firmware/assets/60173410/7c3ecab4-e525-4afb-bdf4-907c76702c5a)

Note that MQTT dispatcher will not work without the ESP32 manager and a WiFi connection.
You must also configure some settings. (see [MQTT_dispatcher_config.h](https://github.com/Name-Still-Pending/STM32F4xx_ESP32_firmware/blob/main/Include/MQTT_dispatcher_config.h)).


