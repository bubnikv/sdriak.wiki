*Quick-Start Guide for Android Panadapter for QMX Series Transceivers*

Version: 1.0 Date last modified: 20 April 2026.

Compiled by Scott Schillereff VA7SNJ; reviewed by Vojtěch Bubník OK1IAK
and Peter Dittus HB9EBE.

***Purpose***

This guide provides basic instructions for configuring an Andoid device
(e.g., cell phone or table) as a panadaptor (panoramic adapter) to
graphically display signals and waterfall record over a chosen frequency
spectrum (typically part of an amateur radio band).

The main value of this is to utilize a common cell phone to show a ham
band waterfall and provide a speaker for your QMX/QMX+ transceiver (see
image below; from QRP Labs GroupsIO post #167889, from Ivars Ivansons,
13 April 2026). \[should we ask permission from Ivars to use his
image?\]

<img src="https://github.com/user-attachments/assets/1196185b-76f8-482c-94c6-212bb91dfa17" />
  alt="image"
  style="width:100%; height:auto;"
/>

This guide is not intended to support advanced settings or software
design, but simply to get you started. It will be stored here: \[link to
Wiki page\] and will be occasionally updated.

***Hardware Needed***

- Any Android device (new or old). Android versions: For android 7.1 and
  older, you will need to *enable developer mode* and then *disable USB
  audio routing in developer menu* to hear audio from your phone. \[do
  we need specific steps to find developer menu, or assume the user is
  savvy enough to find themselves?\]
- USB-C (male) to USB-C (male) *data* cable. Must use data cable, not
  just any charging cable. (Optional: it helps to have one end at
  right-angle to snug into side of QMX case).
- QRP Labs QMX (any band configuration) or QMX+ transceiver.

***Firmware/Software Needed***

- Update your QMX with latest firmware (see QMX Operating Manual for
  steps to do this).
- Enable QMX IQ mode (QMX Menu\> System Config\> IQ Mode\> ENABLED).
- Download the SDR panadapter app onto your Android device from here:
  **https://github.com/bubnikv/SDRPlusPlusiak/releases/download/nightly/sdrpp_arm_release.apk**
  .

> Follow the prompts during download. This icon appear should appear on
> your device:
>
> <img src="Pictures/10000001000000460000003E1020DBA8.png"
> style="width:0.7291in;height:0.6457in" />
>
> All SDR++ iak app (IAK app) releases are stored here:
>
> [*https://github.com/bubnikv/SDRPlusPlus-iak/releases*](https://github.com/bubnikv/SDRPlusPlus-iak/releases)
>
> You can simply download the latest and greatest; it will automatically
> over-write the previous version. \[Vojtech, Is this true?\]

<img width="70" height="62" alt="image" src="https://github.com/user-attachments/assets/2334a6be-fe71-4cf8-8933-33db22063b55" />

***Connecting your Android Device to QMX***

1.  Turn Android device on, connect USB data cable between device and
    QMX USB ports, and click the IAK app icon on device.
2.  Turn QMX on. On Android device, give the IAK app the requested
    permission when the pop-up window appears. \[should we include a
    screen capture here?\]
3.  Within the IAK app, open menu (click horizontal lines symbol in
    upper left corner). Touch and pull the right side line of menu to
    make wider, if desired.

> Under Source, select **QMX** (from drop-down menu); click Sync VFO to
> **ON.** The Device line should show **QMX USB** (you are connected!).
> If it shows **Not connected** (in white font), this means your USB
> cable is not a data cable, or has a bad connection.

***Layout of IAK App Screen***

The image below shows screen elements of the IAK app when active, with
menu open.

<img
  src="https://github.com/user-attachments/assets/26e314a0-6047-4ef1-8df8-80a4ef99372a"
  alt="image"
  style="width:100%; height:auto;"
/>

Legend:

1.  **Menu icon** – touch to open/close menu. Note: to change width of
    menu, click and drag vertical boundary line (highlighted as vertical
    yellow line) left or right.
2.  **Menu row** – touch symbol to expand/shrink submenu rows
3.  **Menu row slider** - click and drag to show rows
4.  **Play/Stop button** – touch square to start play; touch triangle to
    pause/stop.
5.  **Speaker on/off** – touch to toggle IAK app audio on/off.
6.  **Volume control** – drag to right for louder audio from Android
    device. *Note*: QMX and IAK app audio circuits are completely
    separate. For example, where you want to listen silently, you could
    toggle the IAK audio off and listen to QMX with earbuds.
7.  **Frequency** – example shows 21.074090 MHz
8.  **Linkage icon to QMX**  - double arrow symbol means frequency of
    IAK app and QMX will exactly track together. The other symbol
    (bulls-eye) is not used at present in IAK app.
9.  **Signal strength indicator** – varies with strength of incoming
    signal; not calibrated as S units at present.
10. **SDR identification icon** – lists authors/contributors to SDR
    platform, for information.
11. **Frequency zoom slider** – changes frequency range of spectrum
    displayed (see 16).
12. **Max dB slider** – slide to adjust upper bound of spectrum dB range
    (see 19).
13. **Min dB slider** – slide to adjust lower bound of spectrum dB (see
    19). Easiest to move Min as high as possible (to give -150 dB lower
    bound), then adjust Max to about -120 dB to shows active signals.
    Play with max/min settings for desired amplitude of spectrum and
    “blueness” of the waterfall. *Optional*: can remove active signal
    traces by setting min to -120 dB; no “dancing traces” will be shown.
14. **Ham band spectrum range** – colour band shows name and extent of
    ham bands. Can be set to display at top or bottom of spectrum range
    (Menu\> Band Plan\> Position).
15. **Spectrum signal traces** – active signal traces for incoming
    signals.
16. **Frequency range** **bar** – shows frequency range selected.
    Adjustable by Zoom slider (11) and QMX frequency knob.
17. **Waterfall** – shows trailing record of received signals (this
    example during solar storm, so no signals showing; just cosmic
    hash). Useful to quickly find signals on a band. *Note*: balance of
    screen space between the upper spectrum and lower waterfall can be
    adjusted by clicking and dragging horizontal boundary line
    (highlighted as yellow horizontal line) up or down.
18. **Frequency indicator line** – red line showing current active
    frequency. Can move by touching area of interest on spectrum (red
    line will jump there). Can also touch and drag the frequency range
    bar (16) left or right to shift entire spectrum.
19. **dB range of signals** – adjust to -100 to -150 dB using max/min
    sliders to show traces.

***Menu Rows and Parameters***

The following summarizes *required* settings, *optional* choices, and
things you can *ignore* for *basic panadapter use* with QMX. Revised or
advanced settings may be noted in future versions of this guide.

*Source*

- Required: **QMX** source; Sync VFO turned **ON**.
- Optional: n/a
- Can ignore: all rest

*Radio*

- Required: \[not clear what the blue check mark means by “Radio”. Is
  this required?\]; pick a **mode** (e.g., CW)
- Optional: Bandwidth (can toggle value (Hz) up (+) or down (-) by
  touch, or edit by touching number and going into editor screen; Tone
  Frequency (audio Hz; adjust same way as for Bandwidth).
- Can ignore: all rest

*Frequency Manager*

- Required: none
- Optional: n/a
- Can ignore: all rest

*Band Plan*

- Required: none
- Optional: choose band plan based on where you operate, or choose
  “General”; Position (choose where you would like band bar to display
  on the screen (14 above)), touch to ENABLE
- Can ignore: all rest

*Display*

- Required: enable Show Waterfall
- Optional: Full Waterfall Update \[not sure what this means, but seems
  worthwhile 😊)
- Can ignore: all rest

*Module Manager*

- Required: none
- Optional: n/a
- Can ignore: all rest

*System*

- Required: none
- Optional: enable Restart Radio on Resume \[not sure what this does; is
  this required?\]; Keep Alive (choose preferred option); Dim Screen and
  Screen Off (choose preferred times)
- Can ignore: n/a

*Theme*

- Required: none
- Optional: choose preferred colour scheme
- Can ignore: all rest

*VFO Color* \[I have no idea what this does\]

- Required: none
- Optional: choose preferred colour scheme
- Can ignore: n/a

*Recorder*

- Required: none
- Optional: choose recording settings if desired
- Can ignore: all rest

*Sinks \[*I have no idea what this means\]

- Required: none
- Optional: n/a
- Can ignore: all rest

*Rigctl Server \[*I have no idea what this does\]

- Required: none
- Optional: n/a
- Can ignore: all rest

*Debug*

- Required: none
- Optional: n/a
- Can ignore: all rest.