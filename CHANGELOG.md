# 5.1.1 (2026-12-13)

## Breaking Changes

- Updated to Buttplug C# v5.1.1 (Buttplug v4 protocol).
  - Device control APIs moved to feature-based `OutputCmd`/`InputCmd`/`StopCmd` and composable
    command builders (e.g. `device.RunOutputAsync(DeviceOutput.Vibrate.Percent(intensity))`).
  - Requires a Buttplug v4 protocol server (Intiface Central / Intiface Engine v4+).
  - Removed obsolete v3 `StopDeviceCmd`/`StopAllDevices` message classes.
- Removed empty `Runtime/ButtplugUnity.asmdef` and `Editor/Editor.asmdef` assembly definitions.

## Features

- Declared `com.unity.nuget.newtonsoft-json` as a UPM package dependency in `package.json`.
- Updated example script (`StartServerProcessAndScan.cs`) for the Buttplug v5 API.
- Includes Buttplug C# v5.1.0/v5.1.1 features: feature-level `StopAsync()` and `inputs`/`outputs`
  stop overloads, `OutputTypes`/`InputTypes` snapshots, and removal of unused `Microsoft.CSharp`
  dependency.

## Bugfixes

- Fixed Unity warnings caused by empty assembly definition files (#21).
- Includes all Buttplug C# v5.0.1–v5.1.1 bugfixes: `Newtonsoft.Json` 13.0.2 ABI compatibility
  with Unity's `com.unity.nuget.newtonsoft-json`, WebSocket >2 KB frame reassembly and Unity
  main-thread disconnect/dispose deadlock fixes, connection session ownership consolidation,
  cancellation handling, `InputType.RSSI` `"Rssi"` serialization, negative rotate rounding,
  and deferring v4 `Disconnect` messages during `DisconnectAsync()` until Intiface Central ships
  schema support (buttplugio/buttplug#1015).

# 4.0.0 (2024-09-05)

## Breaking Changes

- Client device command tuple calls changed to requiring class structures. If you were actually
  using the tuple calls, PLEASE GET AHOLD OF ME, everyone I asked wasn't and I'm very curious if they were useful. I can't personally see how they were.
- Websockets are now included in this library, in the Buttplug.Client namespace.

## Features

- Update to Buttplug C# v4.0.0
  - Moves websockets to Buttplug.Client module
  - Removes extra dependencies for Websockets
  - Removes uses of System.ValueTuple

# 3.0.2 (2024-05-18)

## Bugfixes

- Remove Newtonsoft.Json.dll
  - Move to using unity's version, which should stop conflicts

# 3.0.1 (2024-05-18)

## Bugfixes

- Update to Buttplug C# v3.0.1
  - DLLs from .Net Standard 2.0 build, but work with .Net 4.7
  - Fixes memory leak issue
  - Removes dependency for DataFlow DLL

# 3.0.0 (2023-02-05)

## Breaking Changes

- Remove IntifaceCLI executable, expect that users will now connect to Intiface Central.

## Features

- Update to Buttplug C# v3.0
  - Returns to working with pure native C# libraries, no more architecture-specific Rust FFI
    required.
  - Basically make this a copy of the nuget package
  - Probably piss off devs but it's either do that or just drop this project completely

# v2.1.1 (2021-05-14)

## Features

- Update to Buttplug C# v2.0.2, fixes some crashes relating to the logging system

# 2.1.0 (2021-05-10)

## Features

- Add in binary files
- Reorganize files to support full Unity-compatible example project
- Improve example C# script with intensity slider and connected device list in Inspector

# 2.0.0 (2021-04-24)

## Features

- Allow choice of connector type: Internal/External Process or Embedded
- Allow using Raw Messages

## Bugfixes

- Update to Buttplug C# v2.0.1
  - Fixes issue with RawWriteCmd JSON Schema
  - Sorter now throws ButtplugConnectorException in live tasks on shutdown, similar to having a
    connector disconnect.

# 1.0.0 (2021-04-22)

## Features

- Move from using Buttplug C# to Buttplug Rust v3.x
  - Buttplug C# is dead anyways.
- Fix system to work with Mono and IL2CPP, support back to Unity 2018
  - Unity 2018-2019 will have slight delays in IL2CPP connections due to Mono weirdness, but should
    work fine otherwise.

# 0.1.0 (2020-06-19)

## Features

- Reduced version requirements to Unity 2018.2
- Added ButtplugUnityHelper for client bringup and server management
- Simplified and fixed example code

# 0.0.1 (2020-06-18)

## Features

- First release of Unity Package
- Current feature list:
  - Exposes executable and client API
  - Copies/updates executable to assets automatically
