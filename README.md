# Genset Control Trainer (web)

A browser version of the ESP32 genset controller trainer. It is one self-contained file, `index.html`, with no server, build step or internet libraries. It runs on phones, tablets, Chromebooks and PCs.

## Put it on GitHub Pages

1. Sign in to GitHub and create a new **public** repository, for example `genset-trainer`.
2. Click **Add file > Upload files**, drag in `index.html` and `README.md`, then click **Commit changes**.
3. Go to **Settings > Pages**. Under **Build and deployment**, set Source to **Deploy from a branch**, Branch to **main** and the folder to **/ (root)**, then click **Save**.
4. Wait a minute and refresh. The site will be at `https://<your-username>.github.io/genset-trainer/`.

To update it later, upload the new `index.html` over the old one. GitHub Pages republishes it automatically.

You can also open `index.html` straight from your computer by double-clicking it. Everything works except the clipboard Copy buttons in some browsers.

## Using it

- **RUN / AUTO / STOP** set the control mode. In AUTO, the engine runs when the instructor turns on the remote start signal.
- **ACK** acknowledges alarms. **RESET** clears latched shutdowns once their cause has gone. **LOG** opens the event log.
- **MENU** opens the menu tree (View, Control, Configure, Software Info, Preferences). Setpoints are under Configure > All Setpoints.
- Keyboard: arrow keys, Enter = OK, Esc = ESC, 1–4 = F1–F4.
- **Sound:** starter, engine, turbo and alarm horn sounds start with the first key press (browsers block sound until you tap something). The **Sound** button mutes them. Engine pitch follows engine speed, and load makes it work harder.
- The **Help** link on the panel lists all of this.

## Instructor panel

**Press and hold the display's title bar for 3 seconds.** From there you can:

- switch faults on and off (each one lists the code students should find)
- set the electrical load and the remote start signal
- arm a **delayed fault** that appears after the engine has run for a set time
- create a **student link**, which opens the trainer with a hidden fault already armed
- set a PIN, switch the engine sound, alarm horn and key clicks on or off, clear the event log, restore default setpoints
- read and copy the lesson log (every key press, fault and event, timestamped)

### Student links

Pick a fault and a delay, then click **Create link** and send the link to students. The fault is not visible in the link's text, and the page removes it from the address bar once it loads. If **Lock the instructor panel with my PIN** is ticked, students who find the instructor panel need your PIN to open it. Set a PIN under Settings first.

The lock is meant to keep students honest, not to be secure. Someone determined could read the page's code.

## What is saved

Setpoints, units, crank/start counters, engine hours, PIN and horn setting are saved in each browser (localStorage). Nothing is sent anywhere. Each student's browser keeps its own copy.

## Notes

Built for training Pantropic Power employees and MDCPS postsecondary students. Menu structure and key behaviour are modelled on the EMCP 4.3/4.4 Application and Installation Guide. Setpoint defaults are training values, not factory values.

The engine model, fault codes (SPN/FMI) and controller logic are the same as the ESP32 firmware, so a lesson on the web version carries over to the hardware boards.
