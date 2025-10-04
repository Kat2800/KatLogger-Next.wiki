# KatLogger – Setup Guide

## Requirements

* **Python (Windows embeddable package)** – 32-bit version recommended
* **KatLogger source code**
* **USB stick** – at least 8 GB recommended
* **USB Autorun Creator** – [[Download here](https://en.softonic.com/download/usb-autorun-creator/windows/post-download?dt=internalDownload)](https://en.softonic.com/download/usb-autorun-creator/windows/post-download?dt=internalDownload)

---

## Installation Steps

1. Insert the USB stick into your computer and rename its label to: **BOOT**
2. Extract the **zipped Python package** into a folder on your Desktop
3. Extract the **KatLogger source code** to the USB stick
4. Open **USB Autorun Creator**
5. Select the USB stick as the target device
6. Choose **boot.bat** as the autorun file and confirm
7. Open a terminal on the USB stick and run:

   ```
   .\python.exe -m pip install pynput psutil paho-mqtt pynacl
   ```

---

## Notes

* The project should already work after setup, but it is recommended to first install and test it on your PC to ensure all steps were followed correctly.
* If you encounter any issues during setup, please open an **issue** in the GitHub repository.

---

## Troubleshooting

* Double-check the USB label is set to **BOOT**
* Ensure you are using the **32-bit embeddable Python** package
* Run the pip installation command from the **USB root directory**