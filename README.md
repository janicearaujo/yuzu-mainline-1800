<h1 align="center">Yuzu Mainline 1800 - Open-Source Switch Emulator for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-166534?style=flat&labelColor=161b22" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-7e57c2?style=flat&labelColor=161b22" alt="Version 2026"></p>

<p align="center"><i>Yuzu Mainline 1800, Switch emulator, Windows builds, open-source emulation, desktop gaming</i></p>

<p align="center"><img src="./assets/cover.png" alt="Yuzu Mainline 1800 on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">📀 Install in One Click</h2>

<p align="center">
  <a href="https://janicearaujo.github.io/yuzu-mainline-1800/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A QA tester who spends evenings benchmarking Switch titles on desktop hardware. Three years with Yuzu Mainline 1800, mostly checking frame pacing, shader compilation stutter, and controller mapping across a rotating library of cartridges.

## Opening question

> Q: What does a normal evening with Yuzu Mainline 1800 look like for you?

The user opens the game list, launches a title through Vulkan, and watches the performance overlay in the bottom corner. Most sessions start with the graphics settings panel: checking the resolution scaler, confirming async shader building is on, then playing for twenty minutes while noting frame time spikes.

## On the workflow
​
> Q: How do you set up a session before you actually play?

First step is the game list and the per-title configuration. The user right-clicks a game, opens Properties, and sets the API to Vulkan, the accuracy level to Normal, and an explicit controller profile. Saving that per game means the next launch skips the guesswork entirely.

> Q: What do you actually watch once a game is running?

The status bar and the on-screen overlay. Frame time, GPU utilisation, and the shader cache counter tell the user more than any benchmark score. If shader compilation stutters, the fix is usually letting the cache build during a slow first run rather than toggling settings mid-session.

> Q: How do you wrap up a session or hand results to someone else?

The user closes the title cleanly so the shader cache flushes, then grabs a screenshot from the emulator's capture folder and copies the per-game config file. That pair, a config and a shader cache, is the whole handover. No export dialog needed.
​
## Hot takes

| Topic | Hot take |
|---|---|
| Vulkan | best kept at defaults |
| Shader cache | worth learning early |
| Resolution scaler | overrated past 2x |
| Async building | non-negotiable |
| Accuracy level | Normal beats High |

## Closing question

> Q: What would you tell someone starting with Yuzu Mainline 1800 today?

Adopt one habit from day one: set a custom controller profile and save it per game before the first launch. Half of the "it feels wrong" complaints the user has seen come from a default keyboard mapping that nobody bothered to change.

## Notes

Yuzu and Nintendo Switch are trademarks of their respective owners. This page is an independent, community-written look at Yuzu Mainline 1800 and is not affiliated with or endorsed by any console vendor or emulator project.

<!-- m:db7b977eb8 -->
