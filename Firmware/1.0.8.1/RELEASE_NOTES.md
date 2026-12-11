# 🐼 PandaTouch Firmware Release v1.0.8.1

## 📖 Overview

This update is based on the official release `01.00.08.00`. It adds A2L support in LAN mode, object skipping in LAN mode, plate selection for multi-plate files, remaining filament percentages, USB drive caching, and Panda PWR V2 integration. It also fixes issues with filament mapping, reprinting, image display, file browsing, printer management, and Panda PWR binding.

### ✨ Highlights

- Added USB drive caching to reduce waiting when browsing files on the printer's memory card again and selecting plates to print.

- Added Panda PWR V2 integration.

- Added support for connecting to A2L printers in LAN mode.

- In LAN mode, objects can be selected and skipped directly from the homepage during printing.

- In Thumbnail View, you can select a plate to print from multi-plate files on the printer's memory card or a USB drive.

- Improved AMS filament status and humidity displays. Remaining filament percentages are shown when valid data is received.

- Fixed issues with filament mapping for multi-plate files, reprinting, and images not matching the current print.

- Improved Panda PWR binding and status updates after connection, reducing the wait for its IP address to appear.

- Added external font package support to the existing printing screensaver. Font packages for other languages are available on request.

---

## 📋 Changelog

### ✨ New Features

- Added A2L printer support in LAN mode, fixing connection failures caused by longer serial numbers and improving model recognition and filament status displays.  
  [#396](https://github.com/bigtreetech/PandaTouch/issues/396)

![An A2L device in the printer list](images/a2l-printer-list.png)

- Added object skipping in LAN mode. During printing, you can select objects to skip from the homepage. Skipped-object status and counts are updated based on feedback from the printer.  
  [#403](https://github.com/bigtreetech/PandaTouch/issues/403)

![Selecting objects to skip in LAN mode](images/lan-object-skipping.png)

![The homepage showing the skipped-object count](images/lan-skipped-objects-home.png)

- Added plate selection for multi-plate files. Open a sliced multi-plate 3MF file from the printer's memory card or a USB drive in Thumbnail View to select the plate to print, then confirm the filaments and print options for that plate.  
  [#119](https://github.com/bigtreetech/PandaTouch/issues/119)

![Selecting the second plate in a multi-plate file](images/multi-plate-selection.png)

- Added remaining filament percentage displays. When remaining filament estimation is enabled on the printer and valid data is provided for RFID-equipped filament, a percentage is shown below the spool. No percentage is shown when valid remaining filament data is unavailable.  
  [#352](https://github.com/bigtreetech/PandaTouch/issues/352)

![AMS 2 Pro showing humidity and valid remaining filament data, with no percentage shown for slots without remaining data](images/ams2-humidity-and-remaining.png)

- Added USB drive caching. When enabled, thumbnails, plate numbers, and filament information read from the printer's memory card can be cached on a USB drive connected to Panda Touch, reducing waiting when browsing files again and selecting plates. Images and object information used for object skipping in LAN mode can also be cached.

| USB Drive Caching Settings | Cache On/Off Selection |
| :---: | :---: |
| <img width="400" alt="The English settings page, with Cache thumbnails to USB highlighted in red and currently set to On" src="images/usb-cache-enabled.png"> | <img width="400" alt="The English cache setting selector, with Off and On options and On currently selected" src="images/usb-cache-options.png"> |

The red box in the left image highlights the "Cache thumbnails to USB" setting. The right image shows the On/Off selector. Changing the setting requires a further confirmation, which saves the setting and restarts the device.

- Added Panda PWR V2 integration. You can view voltage, current, power, and energy usage on Panda Touch, and control the power supply and USB-A and Type-C outputs.

<img width="800" alt="Panda Touch integration with Panda PWR V2" src="images/panda-pwr-v2-touch-control-illustration.webp">

### 🔧 Bug Fixes

- Fixed incorrect AMS unit and slot identification, incorrect indicators for the currently loaded filament on AMS Lite and H2 series printers, and the loading spinner continuing after filament data has been reread.

- Fixed unknown filament being shown as an empty slot, stale filament information remaining in empty slots, and inconsistencies between the large and small spool views. Connected AMS units with no filament loaded are now also displayed correctly.

- Fixed filament mapping errors for multi-color and multi-plate files, ensuring that the selected plate uses the corresponding filaments and AMS slots.

- Fixed filament change errors caused by incomplete restoration of the plate number and AMS or external spool mappings when printing from Print History or reprinting from the homepage.

- Fixed image loading and refresh issues on the homepage, in the file browser, and in the object skipping screen, including mismatched images for multi-plate files, stale images, persistent loading states, and incorrect colors or transparency.

- Fixed repeated no-card message refreshes and directory reads on the file page when the printer has no memory card. The file page updates its content when a card is inserted, removed, or replaced.

- Fixed USB drive file uploads stalling near the start or failing during transfer to the printer.  
  [#398](https://github.com/bigtreetech/PandaTouch/issues/398)

- Fixed issues during printer scanning and deletion, and improved model recognition and manual model selection. Fixed an issue where tapping a printer card could switch to the wrong printer after printers were reordered, deleted, or added again.

- Fixed Panda PWR binding confirmation issues and cases where retries after cancellation, failure, or timeout could affect other devices that were already bound.  
  [#410](https://github.com/bigtreetech/PandaTouch/issues/410)

- Fixed the homepage briefly returning to Idle during print startup, old screens flashing back and screen tearing when switching pages, and incorrect button state displays.

### 🚀 Functional Optimizations

- Added missing symbols and Japanese characters to the UI fonts to fix missing characters in translated messages.

- Adjusted humidity displays for different AMS models: standard AMS units show levels A–E, while AMS 2 Pro and AMS HT show humidity percentages. Switching devices updates the corresponding data, and the humidity display is hidden when no valid data is available.

![A standard AMS showing a humidity level, with level D in this example](images/ams-humidity-level.png)

- Added external font package support to the existing printing screensaver, improving the display of Chinese and other characters in printer names and file names. The original font remains in use when no valid font package is available.

If you need a font package for another language on the printing screensaver, please specify the required language or characters in [GitHub Issues](https://github.com/bigtreetech/PandaTouch/issues/new). You can also include examples of the names you want to display. We will provide the font package and instructions in that issue. Font packages are loaded from a USB drive and used to display names on the screensaver.

![The printing screensaver displaying Chinese names using a font package](images/print-screensaver-chinese.png)

- Improved homepage thumbnail retrieval and recovery in LAN mode, allowing the current print image to reload after switching printers or views.  
  [#229](https://github.com/bigtreetech/PandaTouch/issues/229)

- Improved file thumbnail loading indicators and refresh behavior. A default image is displayed when loading fails or no usable thumbnail is available. Also improved thumbnail compatibility with OrcaSlicer files.

- Improved file and filament information retrieval to reduce full-page refreshes while browsing. Removed the fixed wait after USB drive uploads; Panda Touch now returns to the homepage automatically after a print request is successfully submitted.

- Optimized Panda PWR communication timeouts, status queries, and retries after failures, improving connection and status updates after binding and reducing the wait for its IP address to appear.

![The Panda PWR status page in English, showing voltage, current, power, and energy usage](images/panda-pwr-status.png)

Printer names and the IP address have been hidden in this image.

- Optimized the handling of incoming printer status data to reduce memory usage.

- Improved partial refreshes when pressing keyboard keys. The QR code and instructions for adding a device through the app under Settings > Network are now hidden by default.

- Corrected the unit used for Panda PWR energy usage to `kWh`.

---

## ℹ️ Usage Notes

### USB Drive Caching

1. Insert a readable and writable FAT32 USB drive into Panda Touch and wait for it to be recognized.
2. Open Settings, find "Cache thumbnails to USB," and enable it.
3. Confirm to save the setting and restart Panda Touch, or cancel to keep the previous setting.
4. Connect to the printer and browse files on its memory card. A cache is created after the first read and can be used when the files are opened again.

- Caching is disabled by default. Both enabling and disabling it require confirmation and a restart.
- Caching speeds up reading files from the printer's memory card. A printer connection is still required, and the first read may still take time.
- The cache is stored in the `.PandaTouch/FTPS` directory on the USB drive and uses up to approximately 2 GiB. Older cache entries are automatically removed when the limit is reached.
- If the USB drive is removed or the cache is unavailable, files on the printer's memory card can still be read over the network. A message is displayed if the USB drive is not writable or caching fails.

### Printing and Filament

- Object skipping in LAN mode requires valid object information and the corresponding images for the current plate, with at least two identifiable objects on that plate. The feature is unavailable when the required information is missing.
- Plate selection is available only in Thumbnail View; List View still prints the first plate by default. When selecting a plate from a multi-plate file on the printer's memory card, use single-printer control. Group printing is not currently supported for this operation.
- When printing with AMS, if the sliced file is missing the IDs needed to match filaments, Panda Touch prompts you to export the sliced file again and does not submit that print request.
- Humidity and remaining filament data come from the printer. Humidity is not displayed for AMS Lite or external spools.
- Remaining filament percentages require estimation to be enabled on the printer and valid data to be provided for RFID-equipped filament. Percentages are hidden when no valid data is available, a slot is empty, or estimation is disabled.
- `0%` can also be a valid remaining filament estimate reported by the printer and does not mean that the slot is empty.

---

## 🔄 Update Method

Download the firmware `.bin` and the `.img` file for your preferred language from this GitHub Release, then follow the [Panda Touch firmware update instructions](https://global.bttwiki.com/PandaTouch.html#how-to-update-firmware) to complete the update.

External font packages for the printing screensaver are provided on request through Issues and are not included in the standard update files above.
