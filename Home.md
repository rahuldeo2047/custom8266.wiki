Welcome to the custom8266 wiki!
Go to 

`$ cd ~/.platformio/platforms`

`$ git clone https://github.com/rahuldeo2047/custom8266.git`


The platformio.ini of a project should contain following:

`[env:d1_mini]`

`platform = custom8266`

`;platform = espressif8266`

`framework = esp8266-rtos-sdk-idf-platformio`

`;framework = esp8266-rtos-sdk`

`board = d1_mini`

`build_flags = `
    `-D PRINTF_SCANF_FLOAT_SUPPORT`

`lib_deps =`
    `https://github.com/Gianbacchio/ESP8266-TelegramBot.git`

`; ; Custom Serial Monitor port`
`monitor_port = /dev/ttyUSB0`

`; ; Custom Serial Monitor speed (baud rate)`
`monitor_speed = 115200`

Then run pio

`$ cd project example folder`

`$ pio run`