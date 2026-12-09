# Home Automation – Architecture

> **Status:** Architecture documentation for the currently implemented PLC application.
>
> This document describes the code currently present on the `Dev` branch. Items listed under [Future Development](#future-development) are plans or possible extensions, not implemented functionality.

## 1. Overview

The project is a modular home-automation application implemented in TwinCAT 3 using Structured Text and object-oriented PLC constructs.

The application is organized around these responsibilities:

- **House orchestration** – coordinates room logic and execution of shared actuator devices.
- **Rooms** – interpret local input devices and decide which actions should be requested from actuators.
- **Devices** – encapsulate device behavior behind interfaces.
- **Global variable lists (GVLs)** – hold globally accessible actuator instances and their command structures.
- **Project placeholders** – the source tree also contains directories reserved for possible future expansion; their presence does not imply implemented functionality.

The design separates the decision *what should happen* from the implementation *how a device performs the action*.

## 2. Project structure

The PLC application is located in `HomeAutomation/MainPLC`.

The main application folders are:

| Path | Responsibility |
|---|---|
| `Application/House` | House-level orchestration (`FB_House`). |
| `Application/Rooms` | Room logic, currently including `FB_LivingRoom`. |
| `Application/Devices` | Device interfaces, data types and function blocks, grouped by device category. |
| `Application/GVLs` | Global actuator instances, command data and physical I/O mapping (`GVL_Hardware`). |
| `Application/Home` and `Application/Home/Rooms` | Placeholder structure for future home- and room-level organization; currently contains no implemented room logic. |
| `Application/Hardware` | Placeholder structure; no hardware abstraction implementation is currently present there. |
| `Application/Integrations` and `Application/Integrations/HomeAssistant` | Placeholder structure; no integration implementation is currently present there. |
| `Application/POUs` | Application entry point (`MAIN`). |
| `PlcTask.TcTTO` | PLC task configuration. |

Device categories currently represented in the source tree include Light, Relay, Switch and the initial Blind device implementation. Gate remains a structural placeholder.

## 3. Application execution and responsibilities

### 3.1 Entry point

The `MAIN` program creates and calls one `FB_House` instance. House-level coordination is therefore kept out of the PLC entry point.

Conceptually:

```iecst
PROGRAM MAIN
VAR
    fbHouse : FB_House;
END_VAR

fbHouse();
```

### 3.2 House orchestration

`FB_House` is responsible for coordinating the application scan. Its current execution order is:

1. Clear light and blind command structures.
2. Execute room logic (`FB_LivingRoom`).
3. Execute the blind command/device/relay chain through `ExecuteBlinds()`.
4. Execute the light-device chain through `ExecuteLights()`.

The order is intentional: room logic writes fresh commands after the previous scan's commands have been cleared, and the actuator controllers consume those commands later in the same scan.

`FB_House` also owns the light-controller instances. Each `FB_LightCtrl` instance is associated with exactly one light.

### 3.3 Room logic

Room function blocks are self-contained and are called by `FB_House`. They do not receive actuator references through `VAR_INPUT`.

The room owns its local input-device instances. Physical input signals are read from `GVL_Hardware`; the room decides which commands should be written to the global command GVL. For example, `FB_LivingRoom` reads its local switches and writes commands for the living-room ceiling, wall and ambient lights, as well as the R3 blind.

Room logic does not directly execute relay outputs. Physical input/output addresses are isolated in `GVL_Hardware`; the room reads mapped inputs, while `FB_House` copies relay output states to mapped physical outputs. Blind commissioning is the exception to the command path: the room may call `InitializePosition` when an explicit commissioning request is set, but normal movement is routed through `GVL_BlindCmds` and `FB_BlindCtrl`.

## 4. Device architecture

### 4.1 Common device identity

`ST_DeviceId` provides common metadata for devices:

| Field | Meaning |
|---|---|
| `sId` | Numeric device identifier. |
| `sName` | Human-readable device name. |
| `sRoom` | Room associated with the device. |
| `bEnabled` | Indicates whether the device is enabled; defaults to `TRUE`. |

The identifier is kept close to the device instance it describes. Consequently, identifiers for globally shared lights are declared in `GVL_Lights`, relay identifiers are declared in `GVL_Relays`, while switch identifiers are local to the room that owns those switches.

### 4.2 Interfaces

`I_Device` is the common device abstraction. Specialized interfaces extend it to expose capabilities specific to a device category.

The currently implemented device interfaces include:

- `I_Switch` – exposes the current pressed state and one-scan press/release events.
- `I_Relay` – exposes the logical on/off state and the `TurnOn`, `TurnOff` and `Toggle` operations.
- `I_Light` – exposes light state and light operations, including `SetBrightness`.

The interfaces describe capabilities, not a universal command or state enumeration. Commands remain specific to the device category.

### 4.3 Switch input and switch control

`FB_SwitchMonostable` implements `I_Switch`. It compares the current Boolean input with the previous scan to detect press and release edges.

Its public interface distinguishes:

- `IsPressed` – current input state.
- `Pressed` – one-scan pulse on the press edge.
- `Released` – one-scan pulse on the release edge.

The function block assumes that the input signal is already suitable for edge detection. Debouncing is not implemented in this block.

`FB_SwitchCtrl` interprets the switch events and produces `ST_SwitchControlData` for room logic. It recognizes short-click sequences, a longer click and a hold/release sequence. Its timing inputs currently have defaults of 250 ms (short-click threshold), 1000 ms (hold threshold) and 350 ms (multi-click sequence timeout); they can be overridden on an instance.

The controller reports events as data. It does not decide which light, blind or other actuator should respond.

### 4.4 Light and relay

`FB_Light` implements `I_Light` and delegates switching operations to an object implementing `I_Relay`.

The current `FB_Light` implementation is relay-backed:

- `TurnOn`, `TurnOff` and `Toggle` are delegated to the relay.
- `SetBrightness(0)` turns the relay off.
- `SetBrightness(1..100)` turns the relay on.

Therefore, the current relay-backed light does **not** provide physical dimming. The brightness command is expressed as a percentage, but actual intermediate brightness levels require a dimmer-capable implementation.

The relay function blocks represent different output behaviors:

- `FB_RelayMonostable`
- `FB_RelayBistableSetReset`
- `FB_RelayBistableToggle`

The relay state exposed by the current abstraction is logical/requested state. There is no output feedback in the current relay design, so this state must not be interpreted as confirmation that the physical load has switched successfully.

### 4.5 Blind

`I_Blind` and `FB_Blind` provide the initial implementation of a single blind driven by two monostable relays:

- `iOpenRelay` drives the opening direction.
- `iCloseRelay` drives the closing direction.
- The two relay commands are mutually exclusive; both are switched off while idle and during a direction-change delay.
- `Open`, `Close`, `Stop` and `SetPosition` are exposed through `I_Blind`.
- The estimated position is retained as an `LREAL` and exposed as a rounded `USINT` percentage from 0 (closed) to 100 (open).
- Opening and closing travel times are configured independently. A zero travel time prevents motion in that direction.
- Direction reversal uses a configurable dead time, defaulting to 500 ms.
- The position is an estimate based on elapsed PLC timer time, not measured physical feedback. Manual movement, a power interruption while the blind is moving, or mechanical slip can make it inaccurate.

The retained position is not assumed to be valid on a fresh installation. Motion is inhibited until `InitializePosition(nPosition)` succeeds while the blind is idle and both relays report off. The installer/operator must first place the blind at a known physical position and initialize the estimate to that value. After a restart, the retained estimate is reused and motion is not resumed automatically.

The blind command path is implemented with `FB_BlindCtrl`, `GVL_Blinds`, `GVL_BlindCmds` and house-level scan integration. `GVL_Blinds` currently contains the Living Room R3 instance. Its open and close travel times default to zero, which intentionally inhibits movement until measured values are configured.

### 4.6 Living Room R3 switch behavior

The R3 blind is controlled by two local switches, `R3Open` and `R3Close`. Each switch has its own retained preset position:

- One short click requests the corresponding end position (open or closed). If the blind is already moving, either switch's short click requests `Stop`.
- A long click recalls the preset associated with that switch using `SetPosition`.
- Three short clicks store the current estimated position in that switch's preset.

The two preset positions are independent and are initialized to 75% (`nR3PresetPosOpen`) and 25% (`nR3PresetPosClose`). These values are separate from the fixed end positions: `Open` always targets 100%, and `Close` always targets 0%. Three short clicks overwrite only the preset belonging to the switch used; a long click recalls that preset. Preset values are retained and represent estimated, not measured, physical positions.

## 5. Light command flow

### 5.1 Command data

Light commands are represented by `ST_LightCmd` and `E_LightAction`.

The action values are:

| Action | Meaning |
|---|---|
| `None` | No command for this scan. |
| `Toggle` | Invert the current logical light state. |
| `TurnOn` | Turn the light on. |
| `TurnOff` | Turn the light off. |
| `SetBrightness` | Apply a brightness value from 0 to 100. |

`nBrightness` is meaningful for `SetBrightness`. `FB_LightCtrl` clamps the supplied value to a maximum of 100 before calling the light interface.

### 5.2 Command lifecycle

The current command path is:

1. `FB_House.ClearLightCommands()` sets each light action to `None` and brightness to zero.
2. The room executes its local switch and switch-controller instances.
3. Room logic writes an action to the relevant structure in `GVL_LightCmds`.
4. `FB_House.ExecuteLights()` calls the light controllers.
5. Each `FB_LightCtrl` translates the command into a call on its `I_Light` reference.
6. `FB_Light` delegates the operation to its `I_Relay` reference.
7. The relay function block is called to update its output.

Commands are therefore scan-based pulses. The room must write a command in the scan in which the action is requested; the house clears it again at the start of the next scan.

### 5.3 Example: living-room light

A short-click event from the living-room ceiling switch is interpreted by `FB_LivingRoom`. Depending on the reported click count, the room writes a command for the ceiling light or requests that all three living-room lights turn off.

The room writes to `GVL_LightCmds`; it does not call `FB_LightCtrl` or the relay directly.

## 6. Global variable lists

### 6.1 GVL_Lights

`GVL_Lights` contains the globally shared living-room actuator objects currently used by the application:

- Light device identifiers and light function-block instances.

These are actuator-side objects. Input devices such as room switches remain local to their room function block.

### 6.2 GVL_Relays

`GVL_Relays` contains the globally shared relay identifiers and relay function-block instances currently used by the living-room lights and the R3 blind. Relays are kept in their own category-specific GVL because each relay is an independent actuator and may be reused by different devices.

### 6.3 GVL_Blinds and GVL_BlindCmds

`GVL_Blinds` contains the global R3 blind instance, its device identifier, independently configurable opening/closing travel times and explicit commissioning inputs. Travel times default to zero and must be configured from measured full-travel durations before the blind can move.

`GVL_BlindCmds` contains the scan-pulse command structure for R3. `FB_House` clears the action at the beginning of each scan, room logic writes a command, and `FB_BlindCtrl` translates it into a call on `I_Blind`.

### 6.4 GVL_Hardware

`GVL_Hardware` is the single PLC-side mapping point for physical digital I/O. It declares the physical switch inputs using `AT %I*` and relay outputs using `AT %Q*`. The `*` address placeholders must be assigned to actual terminal addresses in the TwinCAT I/O configuration (or replaced with explicit addresses where appropriate).

Room logic reads the mapped input variables when calling its local `FB_SwitchMonostable` instances. `FB_House` calls each relay instance once per scan and then copies its `bOutput` state to the corresponding `GVL_Hardware` output variable. Relay function blocks therefore remain independent of physical addresses, and no room or device function block contains an `AT` declaration.

The current mapping covers the five Living Room switch inputs and five relay outputs (three lights and the two R3 blind directions). The actual terminal/channel assignment is hardware-specific and must be completed in TwinCAT before commissioning.

### 6.5 GVL_LightCmds

`GVL_LightCmds` contains one `ST_LightCmd` structure for each currently configured living-room light:

- `stLivingRoomCeilingCmd`
- `stLivingRoomWallCmd`
- `stLivingRoomAmbientCmd`

The GVL is the communication point between room decision logic and house-level actuator execution. It stores command data, not device instances.

These GVLs use the `qualified_only` attribute, so their variables are accessed with the GVL name as a qualifier.

## 7. PLC scan and call order

The relevant call sequence in the current application is:

```text
MAIN
 └─ FB_House
     ├─ ClearLightCommands / ClearBlindCommands
     ├─ FB_LivingRoom
     │   ├─ FB_SwitchMonostable instances
     │   ├─ FB_SwitchCtrl instances
     │   ├─ Write GVL_LightCmds
     │   └─ Write GVL_BlindCmds
     ├─ ExecuteBlinds
     │   ├─ FB_BlindCtrl
     │   ├─ FB_Blind
     │   ├─ R3 open/close relay instances\n     │   └─ Copy relay states to GVL_Hardware outputs
     └─ ExecuteLights
         ├─ Initialize/call FB_Light instances with `GVL_Relays` relay references
         ├─ Call FB_LightCtrl instances
         ├─ Call relay instances from `GVL_Relays`\n         └─ Copy relay states to `GVL_Hardware` outputs
```

The house-level function block is the single orchestration point for these calls. Device and controller instances that depend on scan-to-scan state should be called once per PLC scan, in a consistent order.

## 8. Home Assistant and external integrations

The repository currently contains the directory `Application/Integrations/HomeAssistant`, but it is only a structural placeholder (its subdirectories contain `.gitkeep` files). It does not contain an implemented Home Assistant integration.

MQTT communication, entity discovery, topic mapping and a command bridge are not implemented. MQTT is a possible integration approach, not a finalized implementation decision. If the integration is developed, its intended architectural boundary is to translate external messages into application-level device operations or command data without embedding Home Assistant-specific behavior in room logic or basic device function blocks. The final placement and structure of that implementation can be decided when the integration is designed.

## 9. Current design principles and assumptions

The current architecture follows these principles:

- Room logic decides **what** should happen; device function blocks implement **how** it happens.
- Actuator instances are globally accessible through category-specific GVLs.\n- Physical I/O addresses are centralized in `GVL_Hardware`, separate from room and device logic.
- Input/event devices are owned locally by the room that uses them.
- Commands are device-category-specific structures rather than a universal command model.
- Interfaces expose device capabilities and allow implementations to be substituted.
- `FB_House` owns the execution order and calls shared actuator/controller instances once per scan.
- External integrations, if implemented, should be kept separate from core room and device behavior.
- The current separation of rooms, devices, GVLs and house orchestration is an architectural choice based on the present application scope; it can be revisited when concrete requirements justify a change.
- Logical device state is not treated as physical feedback unless feedback hardware is actually implemented.

## 10. Future Development

The following items are possible extensions. They are **not claims about functionality currently implemented**. Some corresponding directories already exist as empty placeholders; that does not mean the related features or abstractions have been designed or implemented.

### 10.1 Light control

- Extend `FB_LightCtrl` with smooth fade-in and fade-out behavior.
- Add schedules and timed lighting behavior.
- Add brightness memory, including restoring a previously selected brightness.
- Add dimmer-capable light implementations that support real intermediate brightness levels.
- Define how multiple command sources should be prioritized when they request actions in the same scan.

### 10.2 Additional devices

- Extend blind support to additional rooms and devices, and add hardware-specific I/O mapping.
- Implement gate control with sensor-based confirmation of open and closed states.
- Add further input devices, such as motion sensors and a weather station, using the existing device/interface separation.
- Add hardware-specific implementations while keeping room logic independent of the underlying I/O details.

### 10.3 Home Assistant integration

- Implement MQTT communication in the Home Assistant integration layer.
- Map application devices to Home Assistant entities.
- Translate incoming Home Assistant commands into the same application-level command path used by local room logic.
- Publish device state to Home Assistant, while distinguishing logical state from physically confirmed state.

### 10.4 Device metadata and configuration

- Consider a centralized device registry if external integrations need to enumerate metadata for all devices.
- Define a consistent configuration strategy for device identifiers, names, rooms and enable/disable behavior.
- Keep device metadata near its owning instance unless a real cross-application discovery requirement justifies centralization.

### 10.5 Reliability and diagnostics

- Add physical feedback where the hardware supports it.
- Define fault and communication-loss behavior for devices and integrations.
- Add diagnostics and logging for command execution and device faults.
- Review startup behavior, including the treatment of inputs that are already active when the PLC application starts.

## 11. Keeping this document current

When the implementation changes, update the relevant sections in the same change whenever practical.

Keep the distinction between:
- **Implemented** – behavior present in the PLC source.
- **Planned** – intended or considered future work.
- **Hardware-dependent** – behavior that requires a particular I/O module, sensor or actuator.

Do not document planned behavior as if it were already available in the running PLC application.
