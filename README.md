# RC-controller

📡 Long-Range RC Link — NRF24 to CRSF Bridge

Stock RC transmitters are great — until you want to push your aircraft further than their range allows. This project solves that problem by turning a dirt-cheap NRF24L01+ radio module into a fully functional, long-range control link for any CRSF-compatible flight controller (Betaflight, ArduPilot, INAV, you name it) — no proprietary ecosystems, no vendor lock-in, just raw embedded C running on an STM32F4.
<p align="center">
  <img src="stm32 nucleo.webp" width="400" alt="Digilent Nexys 4 DDR FPGA board">
</p>
Here's what happens under the hood: raw joystick data comes in over the NRF24 radio and immediately hits a full signal-conditioning pipeline. First, a deadband filter kills the annoying stick jitter you get from cheap potentiometers sitting near center. Next, an exponential response curve is applied, giving you fine, precise control near center stick while still allowing full-throttle snap when you need it. Then a low-pass filter smooths out noisy transitions so your aircraft doesn't twitch every time your thumb trembles.

Once the signal is clean, it's time to talk to the flight controller. The processed channels — roll, pitch, yaw, throttle, plus arm state and flight mode, all packed in — are assembled into standard CRSF frames, complete with address byte, frame type, and a proper CRC8 checksum for data integrity. These frames are streamed straight into the flight controller over UART at CRSF's native baud rate, so from the FC's perspective, it's just talking to a normal CRSF receiver — except this one can reach as far as your NRF24 link allows.

The result? A transmitter that behaves exactly like a commercial long-range RC system, but one you built, understand, and can modify yourself. Whether you're flying FPV further than your stock radio allows or just want full control over your link's behavior, this gives you the building blocks to do it — hackable, transparent, and yours. 🚁⚡
