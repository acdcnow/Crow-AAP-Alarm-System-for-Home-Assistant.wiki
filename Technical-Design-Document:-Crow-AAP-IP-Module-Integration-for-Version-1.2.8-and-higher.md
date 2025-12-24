Here is a comprehensive **Technical Design Document** formatted for the GitHub Wiki. It details the architecture, protocol logic, class structure, and data flow of the integration.

---

# Technical Design Document: Crow/AAP IP Module Integration

## 1. Architectural Overview

This integration allows Home Assistant to interface directly with Crow Runner, AAP (Arrowhead Alarm Products), and compatible alarm systems via the IP Module (ESIM/TCP).

Unlike traditional integrations that rely on external Python libraries, this solution implements a **Monolithic Local Controller** pattern. The TCP communication logic, protocol parsing, and state management are embedded directly within the integration (`crow_service.py`).

### Design Goals

1. **Zero Dependencies:** Remove reliance on `pycrowipmodule` to allow for rapid bug fixing and custom protocol adaptation.
2. **Keypad Emulation:** Strictly emulate physical keypad sequences (Code + Command + Enter) rather than generic API calls.
3. **Robust Connectivity:** Handle "Socket Broken pipe" and "Connection Refused" errors gracefully with auto-reconnection.
4. **Local Push:** Instant state updates via persistent TCP connection.

---

## 2. System Architecture

The system follows an **Event-Driven Asyncio Architecture**.

```mermaid
graph TD
    subgraph "Home Assistant Loop"
        UI[Lovelace UI]
        Ent[HA Entities\nAlarmPanel, Sensor, Switch]
        Flow[Config Flow]
    end

    subgraph "Integration Logic"
        Init[__init__.py\nSetup & Unload]
        Dispatcher[Signal Dispatcher\nasync_dispatcher_send]
        Controller[CrowIPAlarmPanel\ncrow_service.py]
    end

    subgraph "Network Layer"
        TCP[Asyncio TCP Socket]
    end

    subgraph "Hardware"
        IPMod[Crow/AAP IP Module]
    end

    UI -->|Service Calls| Ent
    Ent -->|Action| Controller
    Controller -->|Command String| TCP
    TCP -->|ASCII Stream| IPMod
    
    IPMod -->|ASCII Response| TCP
    TCP -->|Read Line| Controller
    Controller -->|Parse & Update State| Controller
    Controller -->|Signal| Dispatcher
    Dispatcher -->|Update State| Ent
    Ent -->|State Change| UI

```

---

## 3. Core Component: `CrowIPAlarmPanel`

Located in: `crow_service.py`

This class acts as the "Brain" of the integration. It manages the TCP socket lifecycle and parses the raw data stream.

### 3.1 Connection Lifecycle (`_connect_loop`)

The connection is handled in a continuous `while self._running:` loop using `asyncio`.

1. **Connect:** `asyncio.open_connection(host, port)`.
2. **Handshake:** Immediately sends `STATUS\r\n` upon connection to synchronize state.
3. **Read Loop:** Uses `reader.readuntil(b'\n')` with a timeout set to `keepalive_interval + 10s`.
4. **Keep-Alive:** If the read times out (silence), a `STATUS` command is sent to check connectivity.
5. **Failure Recovery:** On `OSError`, `TimeoutError`, or `IncompleteRead`, the socket is forcefully closed, variables reset, and a 10s sleep is initiated before retrying.

### 3.2 Command Sequencing (`_send_sequence`)

To support the physical keypad requirement, commands are not sent atomically. They are queued with a delay.

* **Logic:** Iterate through a list of command strings.
* **Delay:** `await asyncio.sleep(0.5)` between chunks to ensure the panel buffer processes the input (simulating human typing).
* **Example (Arm Away):** `["1234", "ARM", "E"]` -> Sends `1234` -> Wait -> `ARM` -> Wait -> `E` (Enter).

### 3.3 State Storage

The class maintains local state dictionaries to decouple parsing from HA updates.

* `self.zone_state`: `{ zone_id: { 'open': bool, 'alarm': bool, 'tamper': bool } }`
* `self.output_state`: `{ output_id: { 'open': bool } }`
* `self.area_state`: `{ area_id: { 'armed': bool, 'stay': bool, 'exit_delay': bool, ... } }`
* `self.system_state`: `{ 'mains': bool, 'battery': bool }`

---

## 4. Protocol Specification

The integration communicates via **ASCII Strings** terminated by `\r\n`.

### 4.1 Parsing Logic (`_parse_line`)

Incoming lines are normalized to UPPERCASE and matched against known signatures.

**Zone Updates:**

* **Regex/Match:** `ZO` (Open), `ZC` (Close), `ZA` (Alarm).
* **Logic:** Extracts digits from the string (e.g., "ZO05" -> Zone 5). Updates `zone_state`.

**Output Updates:**

* **Regex/Match:** `OO` (Output On), `OF` (Output Off), `RL` (Relay).
* **Logic:** Extracts digits. Updates `output_state`.

**Area Status (Complex):**

* **Signatures:** `AR`, `DA`, `ST`, `EX`, `ARMED`, `DISARMED`, `EXIT`, `ALARM`, `RESTORE`.
* **Area Detection:** Checks for substring "A" or "1" vs "B" or "2". Default to Area 1.
* **Mapping:**
* `AR` / `ARMED` -> `armed=True, stay=False`
* `ST` / `STAY` -> `armed=True, stay=True` (Mapped to HA Armed Home)
* `DA` / `DISARMED` -> `armed=False`
* `EX` / `EXIT` -> `exit_delay=True` (Mapped to HA Pending)



**System Events:**

* `MAINS FAIL` / `MAINS RESTORE`: Updates power binary sensor.
* `LOW BATT` / `BATT RESTORE`: Updates battery binary sensor.

---

## 5. Home Assistant Entity Layer

### 5.1 Alarm Control Panel (`alarm_control_panel.py`)

* **Keypad:** The property `code_arm_required` is hardcoded to `True`. This forces the Lovelace UI to render the numeric keypad.
* **Button Mapping:**
* **Arm Away:** Calls `controller.arm_away(code)`.
* **Arm Home:** Calls `controller.arm_stay(code)`.
* **Disarm:** Calls `controller.disarm(code)`.


* **State Mapping:**
* `armed=True` -> `STATE_ARMED_AWAY`
* `stay=True` -> `STATE_ARMED_HOME`
* `exit_delay=True` -> `STATE_PENDING`
* `alarm=True` -> `STATE_TRIGGERED`



### 5.2 Configuration Flow (`config_flow.py`)

The config flow is a dynamic, multi-step process using `voluptuous` schemas.

1. **User Step:** Collects Area Names and Default Codes.
2. **Outputs Step:** Collects names for Relay 1 and Relay 2.
3. **Zone Count Step:** Asks for integer `N` (1-16).
4. **Zones Step:** Iterates `1..N` to generate schema fields `zone_X_name` and `zone_X_type`.
* *Localization:* Field keys match `translations/*.json` to provide native language prompts.



### 5.3 Switches (`switch.py`)

* **Constraints:** Logic explicitly limits creation to **Output 1** and **Output 2** based on user feedback.
* **Feedback Loop:** Toggling the switch sends `RLx`. The switch state in HA **only** updates when the panel echoes back `OOx` or `OFx`, ensuring true state representation.

---

## 6. Signal Dispatching

To ensure thread safety between the background TCP loop and the Home Assistant Main Loop, the integration uses `hass.helpers.dispatcher`.

**Signals:**

* `crowipmodule.zones_updated`: Carries `zone_id`.
* `crowipmodule.areas_updated`: Carries `area_id`.
* `crowipmodule.system_updated`: Carries the full system dict.
* `crowipmodule.output_updated`: Carries `output_id`.

**Implementation:**
In `__init__.py`, the callbacks provided to the controller wrap the dispatcher:

```python
def _thread_safe_send(signal, data):
    hass.loop.call_soon_threadsafe(async_dispatcher_send, hass, signal, data)

```

---

## 7. Reload & Unload Logic

Proper resource cleanup is critical to avoid `Errno 111 Connection Refused`.

**Unload Process (`async_unload_entry`):**

1. HA requests unload.
2. `controller.stop()` is called.
3. The controller cancels the asyncio task and calls `socket.close()`.
4. **Critical:** A `await asyncio.sleep(1)` is inserted to allow the OS to release the file descriptor before the new instance tries to bind.

---

## 8. Debugging Guide

Debug logging is implemented at the component level `custom_components.crowipmodule`.

**Key Log Messages:**

* `TX CMD: '...'`: Payload sent to the panel.
* `RX RAW: '...'`: Raw ASCII payload received.
* `Parsing Zone Update: ...`: confirmation that the regex matched.
* `Connection failed: ...`: TCP level errors.

**Configuration for Debugging:**

```yaml
logger:
  default: info
  logs:
    custom_components.crowipmodule: debug

```