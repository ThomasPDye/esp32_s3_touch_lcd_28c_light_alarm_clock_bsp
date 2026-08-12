# BSP: ESP32_S3_TOUCH_LCD_2.8C_LIGHT_ALARM_CLOCK_BSP

| [HW Reference](https://files.waveshare.com/wiki/ESP32-S3-Touch-LCD-2.8C/ESP32-S3-Touch-LCD-2.8C_schematic_diagram.pdf) | [HOW TO USE API](API.md) |
| --- | --- |

> This board support package was **generated with the [ESP-BSP Generator](https://bsp-generator.espressif.tools)**. Keep the saved configuration JSON from your run so you can reload it, adjust pins or features, and regenerate when ESP-IDF or BSP templates change — instead of editing generated files by hand.



## Overview

<table>
<tr><td>

Light Based ESP32-S3 alarm clock

</td><td width="200" valign="top">
</td></tr>
</table>

## Capabilities and dependencies

<div align="center">
<!-- START_DEPENDENCIES -->

|     Available    |       Capability       |Controller/Codec|                                                 Component                                                |   Version  |
|------------------|------------------------|----------------|----------------------------------------------------------------------------------------------------------|------------|
|:heavy_check_mark:|     :pager: DISPLAY    |                | idf<br/>[espressif/esp_lcd_st7701](https://components.espressif.com/components/espressif/esp_lcd_st7701) | >=5.2<br/>*|
|:heavy_check_mark:|:black_circle: LVGL_PORT|                |      [espressif/esp_lvgl_port](https://components.espressif.com/components/espressif/esp_lvgl_port)      |     ^2     |
|:heavy_check_mark:|    :point_up: TOUCH    |                |[espressif/esp_lcd_touch_gt911](https://components.espressif.com/components/espressif/esp_lcd_touch_gt911)|      *     |
|        :x:       | :radio_button: BUTTONS |                |                                                                                                          |            |
|        :x:       |   :white_circle: KNOB  |                |                                                                                                          |            |
|        :x:       |  :musical_note: AUDIO  |                |                                                                                                          |            |
|        :x:       | :speaker: AUDIO_SPEAKER|                |                                                                                                          |            |
|        :x:       | :microphone: AUDIO_MIC |                |                                                                                                          |            |
|:heavy_check_mark:|  :floppy_disk: SDCARD  |                |                                                    idf                                                   |    >=5.2   |
|:heavy_check_mark:|       :bulb: LED       |                |            idf<br/>[led_indicator](https://components.espressif.com/components/led_indicator)            |>=5.2<br/>^2|
|        :x:       |     :camera: CAMERA    |                |                                                                                                          |            |
|        :x:       |      :battery: BAT     |                |                                                                                                          |            |
|        :x:       |    :video_game: IMU    |                |                                                                                                          |            |
|        :x:       | :black_circle: HUMITURE|                |                                                                                                          |            |

<!-- END_DEPENDENCIES -->
</div>

## Compatible BSP Examples

<div align="center">
<!-- START_EXAMPLES -->

<!-- END_EXAMPLES -->
</div>