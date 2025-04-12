This page will describe the build process broken down into sections along with descriptions and links to the parts used for the build.

## Software

OEM firmware was re-flashed with OpenNept4une which can be found here: https://github.com/OpenNeptune3D/OpenNept4une

## Printer.cfg File

* The printer.cfg file I have available for download is the most recent as of 04/11/2025
* This printer.cfg file is also configured to use two individual Z Axis Stepper Motors utilizing the Z Axis & E1 ports on the main board
   * Original configuration uses a splitter cable from the Z Axis port on the main board to the two Stepper Motors which I have altered for this printer
* This printer.cfg file also has the configuration for Z-Tilt Leveling ability because the Z Axis Stepper Motors are individualized

To enable port E1 on the main board, you will need to insert a TMC2209 UART Driver on the E1 port. The Driver needed is listed below:

Qty 1 - BIGTREETECH TMC2209 V1.3 UART Stepper Motor Driver Module
Cost: $9.99 USD
Link: https://www.amazon.com/dp/B07ZPV4HFP/ref=twister_B0D943MZC8?_encoding=UTF8&th=1


