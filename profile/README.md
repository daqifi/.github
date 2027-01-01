![DAQiFi: wireless data acquisition. Devices, apps and code to measure, record and share real signals](https://raw.githubusercontent.com/daqifi/.github/main/profile/banner.webp)

**[Try the demo](https://live.daqifi.com/)** · **[Get the app](https://github.com/daqifi/daqifi-app#install)** · **[Buy a Nyquist](https://daqifi.com/)** · **[Contact](https://daqifi.com/contact-us/)**

DAQiFi makes the Nyquist, a data acquisition device that reads your sensors over USB or WiFi, or records them to an SD card
with no computer connected. The apps are free, with no account and no license key. The Python and .NET libraries
are open source, the firmware source is public, and so are the schematics.

<p>
  <a href="https://github.com/daqifi/daqifi-app"><img src="https://raw.githubusercontent.com/daqifi/.github/main/profile/app.webp" width="49%" alt="The DAQiFi app with three analog inputs as live sine waves"></a>
  <a href="https://live.daqifi.com/"><img src="https://raw.githubusercontent.com/daqifi/.github/main/profile/live.webp" width="49%" alt="DAQiFi Live in a browser, with the signals of the simulated board"></a>
</p>

*The DAQiFi app, and DAQiFi Live in a browser. Live has a simulated board, so you can try it without a Nyquist.*

## See and record signals

- **[DAQiFi App](https://github.com/daqifi/daqifi-app)**: see, record and analyze live signals on Windows, macOS, Linux, Android and iOS.
- **[DAQiFi Live](https://github.com/daqifi/daqifi-live)**: the same signals in a web page, with nothing to install, at [live.daqifi.com](https://live.daqifi.com/).
- **[DAQiFi Monitor](https://github.com/daqifi/daqifi-monitor)**: long recordings on the device, collected for you and readable from anywhere (beta).

## Write your own

```sh
pip install daqifi               # Python
dotnet add package Daqifi.Core   # .NET
```

- **[DAQiFi Python](https://github.com/daqifi/daqifi-python-core)**: the Python library, with notebooks, Home Assistant and Node-RED.
- **[DAQiFi Core](https://github.com/daqifi/daqifi-core)**: the .NET SDK, and an [MCP server](https://github.com/daqifi/daqifi-core/tree/main/src/Daqifi.Mcp) that lets an AI assistant work with a Nyquist.
- **[DAQiFi for LabVIEW](https://github.com/daqifi/daqifi-labview)**: a module for the Python Node, and VIs.
- **[DAQiFi for MATLAB](https://github.com/daqifi/daqifi-matlab)** (beta): read, record and stream in MATLAB, and open recordings.

Every Nyquist also speaks SCPI, the command language of lab instruments, so any program that can open a serial port or a TCP
socket can use it. The [SCPI reference](https://github.com/daqifi/daqifi-nyquist-firmware/wiki/01-SCPI-Interface) has the
commands.

## Look inside

- **[Nyquist Firmware](https://github.com/daqifi/daqifi-nyquist-firmware)**: the firmware that runs on every Nyquist.
- **[Nyquist Hardware](https://github.com/daqifi/daqifi-nyquist-hardware)**: open schematics.
