Esp32
--------------------------------------------------------------------------------

# [Setup](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/)

1. Configure properly your toolchain
   1. [Linux](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/linux-setup.html)
   2. [Windows](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/windows-setup.html)
   3. [Mac OS](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/macos-setup.html)
2. Download the [ESPSDK](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/index.html#step-2-get-esp-idf)

    ```
       mkdir -p ~/esp
       cd ~/esp
       git clone --recursive https://github.com/espressif/esp-idf.git
    ```
3. Set up the tools:
   1. [Linux and Mac OS](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/index.html#id3)
      ```
        cd ~/esp/esp-idf
        ./install.sh esp32
      ```
   2. [Windows](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/index.html#id2)
      ```
        cd %userprofile%\esp\esp-idf
        install.bat esp32
      ```

4. Set up the environment variables:
   1. [Linux and Mac OS](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/index.html#get-started-export)
      ```
        cd ~/esp/esp-idf
        ./install.sh esp32
      ```
   2. [Windows](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/index.html#id2)
      ```
        %userprofile%\esp\esp-idf\export.bat
      ```

- Configure
  - ```idf.py menuconfig``` 

       Remember to set your desired desired bitrate on the MONITOR_BAUD, if not defaults to 74880
    