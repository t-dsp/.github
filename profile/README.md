# T-DSP

**Open modular audio platform for musicians, engineers, and developers.**

T-DSP combines studio-quality audio with the [Teensy](https://www.pjrc.com/teensy/) microcontroller and the [Teensy Audio Library](https://www.pjrc.com/teensy/td_libs_Audio.html) in a flexible, hackable format. Build custom digital mixers, craft unique instruments, prototype audio products, or just experiment with DSP -- T-DSP gives you the tools to bring your ideas to life.

## Featured Projects

### [T-DSP Desktop Pro](https://github.com/t-dsp/t-dsp_desktop_pro)
Desktop audio backplane hosting Teensy 4.1, ESP32, and TAC5212 codec with USB Audio, MIDI, and S/PDIF. 8-layer stackup for maximum analog/digital isolation.

<a href="https://github.com/t-dsp/t-dsp_desktop_pro"><img src="https://raw.githubusercontent.com/t-dsp/t-dsp_desktop_pro/main/documentation/t-dsp-desktop-pro-3d-angle_front.png" width="500" alt="T-DSP Desktop Pro"></a>

### [T-DSP Core](https://github.com/t-dsp/t-dsp_core)
4-layer digital backplane hosting Teensy 4.1 and ESP32. USB Audio, MIDI, Ethernet, and TDM expansion headers for connecting T-DSP audio modules.

<a href="https://github.com/t-dsp/t-dsp_core"><img src="https://t-dsp.github.io/t-dsp_core/renders/t-dsp_core-3D_blender_th_top_iso.png" width="500" alt="T-DSP Core"></a>

### [T-DSP TAC5212 Pro Audio Module](https://github.com/t-dsp/t-dsp_tac5212_pro_audio_module)
Compact stereo audio codec module built around the TI TAC5212 -- the core building block of the platform.

<a href="https://github.com/t-dsp/t-dsp_tac5212_pro_audio_module"><img src="https://raw.githubusercontent.com/t-dsp/t-dsp_tac5212_pro_audio_module/main/documentation/t-dsp-tac5212-3d-top.png" width="500" alt="T-DSP TAC5212 Pro Audio Module"></a>

### [T-DSP IO 2x2 Combo](https://github.com/t-dsp/t-dsp_io_2x2_combo)
2-in / 2-out balanced audio I/O backplane with combo (XLR/TRS) inputs and XLR outputs.

<a href="https://github.com/t-dsp/t-dsp_io_2x2_combo"><img src="https://raw.githubusercontent.com/t-dsp/t-dsp_io_2x2_combo/main/documentation/t-dsp_io_2x2_combo-3d-top.png" width="500" alt="T-DSP IO 2x2 Combo"></a>

### [T-DSP TAC5212 Audio Shield Adaptor](https://github.com/t-dsp/t-dsp_tac5212_audio_shield_adaptor)
Compact carrier board that connects a TAC5212 audio module and Teensy 4.1 into a USB-powered audio shield with stereo line I/O, PDM MEMS mics, and USB Host.

<a href="https://github.com/t-dsp/t-dsp_tac5212_audio_shield_adaptor"><img src="https://t-dsp.github.io/t-dsp_tac5212_audio_shield_adaptor/renders/t-dsp_tac5212_audio_shield_adaptor-3D_blender_th_top_iso.png" width="500" alt="T-DSP TAC5212 Audio Shield Adaptor"></a>

### [T-DSP Software](https://github.com/t-dsp/t-dsp_software)
Firmware and software for the T-DSP hardware ecosystem. PlatformIO-based mono-repo with one project per board, plus shared libraries and applications. Currently includes a USB Audio class device for the TAC5212 Audio Shield Adaptor (stereo playback, PDM mic + line-in capture, host volume tracking, live monitoring), and a beginner-friendly setup guide for new contributors.

<a href="https://github.com/t-dsp/t-dsp_software"><img src="https://raw.githubusercontent.com/t-dsp/t-dsp_software/master/projects/t-dsp_tac5212_audio_shield_adaptor/docs/tac5212-audio-shield-top.jpg" width="500" alt="T-DSP TAC5212 Audio Shield Adaptor — assembled stack running the firmware"></a>

## Design Philosophy

- **Modular** -- Codec modules solder onto backplane PCBs like components. Design your own backplane with whatever jacks and connectors your application needs.
- **Open hardware** -- All designs are KiCad projects with schematics, PCB layouts, BOMs, and 3D models published here.
- **Standard interfaces** -- I2S audio, I2C control, 2.54mm headers. Works with Teensy, ESP32, or any compatible microcontroller.

## Get Started

Browse the [repositories](https://github.com/orgs/t-dsp/repositories) to explore the hardware designs. Each project includes online viewers, interactive BOMs, and documentation.

Learn more at [t-dsp.com](https://t-dsp.com). Join the conversation in [Discussions](https://github.com/orgs/t-dsp/discussions).
