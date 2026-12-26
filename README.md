<div align="center">

# Awesome GeaStack
[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of awesome GeaStack libraries, tools, extensions, and other resources.

</div>

## Contents
- [Official Resources](#official-resources)
- [Libraries and Plugins](#libraries-and-plugins)
- [Articles and Media](#articles-and-media)
- [Testing](#testing)
- [Templates](#templates)
- [Tools](#tools)
- [Showcases](#showcases)
- [Supported Hardware](#supported-hardware)

## Official Resources

### Web and Social
- [Website](https://geastack.com) - GeaStack website.
- [Documentation](https://geastack.com/docs) - Getting started, embedded tutorial, building applications, API references, packages, and more.
- [Blog](https://geastack.com/blog) - GeaStack blog.
- [Events](https://geastack.com/events) - Event notifications.
- [YouTube](https://www.youtube.com/@GeaStack) - GeaStack YouTube channel to watch demos, latest updates, and more.
- [Discord](https://discord.com/invite/jWbsujXjWw) - GeaStack Discord server to communicate with other GeaStack fans.
- [X](https://x.com/geastack) - GeaStack X Account.
- [LinkedIn](https://www.linkedin.com/company/geastack) - GeaStack LinkedIn account.

### Core and Tooling Repositories
- [GitHub](https://github.com/geastack) - GeaStack GitHub organization to contribute, read source code, and so on.
- [Core](https://github.com/geastack/core) - API, runtime, engine, reactivity and host abstractions for GeaStack applications.
- [Targets](https://github.com/geastack/targets) - Native embedded targets for GeaStack.
- [Simulator](https://github.com/geastack/simulator) - Web simulator and web target support for Gea applications.
- [Compiler](https://github.com/geastack/compiler) - GeaStack compiler from TypeScript to C++.
- [CLI](https://github.com/geastack/cli) - `gea` command line tool and `create-geastack`.
- [Skills](https://github.com/geastack/skills) - Agent skills for building GeaStack applications.

### Platform Targets
- [Apple](https://github.com/geastack/apple) - macOS and iOS native targets.
- [Windows](https://github.com/geastack/windows) - Native Windows target.
- [Android](https://github.com/geastack/android) - Native Android target.
- [Linux](https://github.com/geastack/linux) - Native Linux application target supporting Raspberry Pi OS and Sailfish OS.
- [Pebble](https://github.com/geastack/pebble) - Native target for Pebble Time 2.

### Learning and Examples
- [Examples](https://github.com/geastack/examples) - Todo app, weather app, counter app, and more examples.
- [Demos](https://github.com/geastack/demos) - Demonstration and showcase.
- [Tutorials](https://github.com/geastack/tutorials) - Step-by-step tutorial.
- [Yule](https://github.com/geastack/yule) - Snow globes example on ESP32-S3.
- [Lottie Demos](https://github.com/geastack/lottie-demos) - Application demos animated with Lottie.

### Standalone Projects and Demos
- [Node Compat](https://github.com/geastack/node-compat) - Compiler support of `node:http` and friends.
- [Gea3D](https://github.com/geastack/gea3d) - Native software 3D renderer.
- [Skytail](https://github.com/geastack/skytail) - Three.js game running natively on Xbox.
- [Amuse](https://github.com/geastack/amuse) - Real-time voice conversation app with animated AI characters for ESP32-S3.

### GeaJS
- [GeaJS Website](https://geajs.com) - Gea for web.
- [GeaJS Repository](https://github.com/dashersw/gea) - Browse the GeaJS source code.

## Libraries and Plugins
- [GeaStack Community Ecosystems](https://github.com/geastack-community/ecosystem) - Libraries and plugins managed by the GeaStack community.
    - [Utilities](https://github.com/geastack-community/ecosystem/tree/main/ecosystems/geajs/utils) - Helpful utilities for library developers.
    - [Typing](https://github.com/geastack-community/ecosystem/tree/main/ecosystems/geajs/typing) - Basic type library for using GeaJS.
    - [WebView](https://github.com/geastack-community/ecosystem/tree/main/ecosystems/geastack/desktop/webview) - Plugin for working with WebView on the desktop.

## Articles and Media
- [GeaStack builds native device interfaces in TypeScript, JSX and CSS](https://blog.adafruit.com/2026/12/07/geastack-builds-native-device-interfaces-in-typescript-jsx-and-css) - Feature article on Adafruit blog.

## Testing
- [GeaPBT](https://github.com/geastack-community/geapbt) - Property-Based Testing for Gea.

## Templates
- [Mixin Template](https://github.com/geastack-community/mixin-template) - GeaJS mixin library template (You can use this through [create-mixin-gea](https://github.com/geastack-community/create-mixin-gea)).
- [Plugin Template](https://github.com/geastack-community/gea-plugin-template) - GeaStack compiler plugin template.

## Tools
- [zodiachain](https://github.com/geastack-community/zodiachain) - GeaJS-to-GeaStack source compatibility plugin for the GeaStack compiler.
- [astro-island](https://github.com/geastack-community/astro-island) - Native Astro 7 renderer and compiler integration for GeaJS.

## Showcases
- [CoyoPedal](https://github.com/dashersw/coyopedal) by [@dashersw](https://github.com/dashersw) - Standalone guitar amp and effects pedal built on the Waveshare ESP32-S3-Touch-AMOLED-2.06.

## Supported Hardware
- [Supported Boards List](https://github.com/geastack/targets#supported-boards) - The table of supported hardware listed in the README for `geastack/targets`.

### Chips and SoCs
- [ESP32](https://www.espressif.com/en/products/socs/esp32) - Product resources for the dual-core Wi-Fi and Bluetooth SoC by Espressif.
- [ESP32-P4](https://www.espressif.com/en/products/socs/esp32-p4) - Product resources for the high-performance RISC-V SoC by Espressif.
- [ESP32-S3](https://www.espressif.com/en/products/socs/esp32-s3) - Product resources for the AIoT Wi-Fi and BLE 5 SoC by Espressif.
- [ESP32-S31](https://www.espressif.com/en/products/socs/esp32-s31) - Product resources for the dual-core RISC-V SoC by Espressif (see also the [Developer Platform](https://esp32-s31.espressif.com/en)).
- [RP2350](https://www.raspberrypi.com/products/rp2350) - Product resources for the dual-architecture microcontroller by Raspberry Pi.

### Development Boards
- [CrowPanel Advance 5.0-inch](https://www.elecrow.com/crowpanel-advance-5-0-hmi-esp32-ai-display-800x480-ips-artificial-intelligent-touch-screen.html) - 5.0-inch 800×480 IPS touch HMI display powered by ESP32-S3.
- [CrowPanel Advance 7.0-inch](https://www.elecrow.com/crowpanel-advance-7-hmi-esp32-ai-display-800x480-ai-ips-touch-screen.html) - 7.0-inch 800×480 IPS touch HMI display powered by ESP32-S3.
- [CrowPanel Rotary 1.46-inch](https://www.elecrow.com/crowpanel-1-46inch-hmi-esp32-rotary-display-360-360-ips-round-touch-knob-screen.html) - 1.46-inch 360×360 round IPS touch knob display powered by ESP32-S3.

## Contributing

Contributions are welcome! Please read the [contribution guidelines](CONTRIBUTING.md) first.
