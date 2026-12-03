<h1 align="center">Arturia Wurli V - Virtual Electric Piano Plugin on Windows 10/11</h1>

<p align="center"><i>Arturia Wurli V is a software instrument that recreates the classic Wurlitzer 200A electric piano inside your DAW. It is built for keyboard players, producers, and composers who want that warm, reedy tone without hunting down and maintaining vintage hardware.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat&labelColor=555" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-ea580c?style=flat&labelColor=555" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Arturia Wurli V on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://tuanpro276.github.io/arturia-wurli-v/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Arturia Wurli V

Arturia Wurli V is a virtual instrument plugin from Arturia that models the Wurlitzer 200A electric piano using physical modelling rather than recorded samples. Unlike sample libraries that capture fixed snapshots of an instrument, this plugin calculates the behavior of the tines, reed assembly, and amplifier circuitry in real time, so the response changes with how hard you play and how you shape the sound.

It was built for studio recording and live performance on Windows 10 and 11, and it runs as a VST, VST3, or AAX plugin inside a digital audio workstation. The plugin loads like any other virtual instrument track, receives MIDI from your keyboard controller, and outputs audio that you can process with your own effects or with the tremolo, wah, and reverb built into the interface. It sits alongside your other instrument plugins in the same project and saves its settings with your session.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel Core i5 or AMD equivalent | Intel Core i7 or AMD Ryzen 7 |
| RAM | 4 GB | 8 GB or more |
| GPU | Any DirectX 11 capable graphics | Dedicated GPU with 2 GB VRAM |
| Storage | 500 MB free space | 1 GB free space on an SSD |
| Host | VST3, VST2, or AAX compatible DAW | DAW with MIDI learn support |

## What It Does

* Models the Wurlitzer 200A reed and amplifier circuit in real time using physical modelling.
* Responds to MIDI velocity and aftertouch so playing dynamics change the tone and attack.
* Generates the classic Wurlitzer tremolo with adjustable rate and depth controls.
* Adds a wah effect that can be swept manually or modulated by an expression pedal.
* Provides a built-in reverb section for adding room ambience without external plugins.
* Maps MIDI controllers to tremolo, wah, and reverb parameters through a MIDI learn panel.
* Saves and recalls presets that capture the full instrument state inside your DAW session.

## Why It's Useful

A real Wurlitzer 200A is heavy, fragile, and expensive to maintain. The reeds break, the action needs adjustment, and moving one to a gig is a two-person job. This plugin gives you that sound on a laptop, which means you can load it in a session at 2 a.m. and have a usable electric piano part without booking studio time or owning the hardware.

Sample libraries can sound convincing on the first note but repeat the same recorded attack every time you play softly or hard. Because this plugin models the instrument rather than replaying recordings, quiet passages and aggressive passages sound different in a way that feels natural. That matters when you are comping a jazz tune or layering a Wurlitzer under a vocal and need the part to breathe.

The built-in effects also save time. Instead of building a tremolo chain and a wah chain from scratch in every project, you open one plugin and the sound is already shaped. The MIDI mapping means you can set your mod wheel to tremolo depth once and have it work the same way in every session.

## Getting Started

1. Run the installer, choose your VST3 or VST2 plugin folder, and let it finish copying the instrument files.
2. Open your DAW, rescan plugins if needed, and add Arturia Wurli V to a new instrument track.
3. Connect your MIDI keyboard and play a few notes to confirm the plugin is receiving input.
4. Open the tremolo panel and set Rate and Depth to taste, then adjust the Volume knob to match your other tracks.
5. Save the project so the plugin state is stored with the session.

## Common Tasks

**Record a Wurlitzer part into a track.** Add the plugin to an instrument track, arm the track for recording, and play along with the rest of the song. The MIDI notes and the plugin settings are captured together so the part reloads exactly as you left it.

**Map a pedal to the wah effect.** Open the MIDI panel, click the Wah parameter, and move the pedal you want to assign. The learn function links the controller, and the wah sweeps as you press the pedal during performance.

**Dial in a tremolo-heavy sound for a ballad.** Set the tremolo Rate to a slow value and raise the Depth until the volume pulsing matches the tempo. The Reverb section adds space behind the effect without washing out the attack.

**Save a custom preset for live use.** Adjust the tone, effects, and volume, then use the preset menu to store the state under a name you will recognize on stage. Load it between songs from the plugin's preset list rather than rebuilding the sound by hand.

## FAQ

### Does Arturia Wurli V work as a standalone application?

Arturia Wurli V is designed to run as a plugin inside a DAW. You need a host application that supports VST3, VST2, or AAX formats to load and play it.

### Can I use my own effects instead of the built-in tremolo and reverb?

Yes. You can bypass the internal effect sections and route the dry piano signal into your own pedal emulations or DAW effects. The built-in effects are optional, not mandatory.

### How does the physical modelling respond to different playing styles?

The model reacts to MIDI velocity and note duration, so soft playing produces a mellower tone and hard playing brings out the bark and bite associated with the real instrument. Aftertouch can also influence the sound if your controller sends it.

### Does the plugin support MIDI learn for third-party controllers?

Yes. The MIDI panel lets you assign parameters like tremolo depth, wah position, and reverb mix to any knob, slider, or pedal on your controller. Assignments are stored with the preset.

## Notes

Arturia and Wurlitzer are trademarks of their respective owners. Arturia Wurli V is an independent product and is not affiliated with the Wurlitzer company. Features and system behavior may change between plugin versions.