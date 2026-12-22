# D-Bus in OpenBMC: Three Roles, One LED

> **Scope:** Every OpenBMC daemon plays one or more of three roles on D-Bus:
> it **provides** properties, **reads/writes** them, or **listens** for changes.
> This note follows one LED through two real code paths and shows all three roles in action.
>
> **Sources** (all line numbers refer to these commits):
> - [openbmc/sdbusplus @ `a953539`](https://github.com/openbmc/sdbusplus/tree/a9535391edf580e50b1c3865ca1341913fc6741d)
> - [openbmc/phosphor-led-manager @ `ec6e72e`](https://github.com/openbmc/phosphor-led-manager/tree/ec6e72ef2634eaf48b4b03470acfe55e384e27b9)
> - [openbmc/bmcweb @ `c4481bd`](https://github.com/openbmc/bmcweb/tree/c4481bd2fee52dd95695b570727f17723d26a985)

---

## Key takeaways

1. **Five values locate any property on D-Bus:**
   service, object path, interface, property name, and type.
   Most "it doesn't work" bugs are one of these five being wrong.

2. **A match rule is just a filter string.**
   `type='signal',member='PropertiesChanged',...` — you can write it by hand
   or build it with `sdbusplus::match_rules` helpers. Both produce the same thing.

3. **`PropertiesChanged` is only sent if the provider opts in.**
   A property registered without `emits_change` can change silently, and no listener will notice.

4. **Daemons don't call each other; they meet at a property.**
   The fault monitor and bmcweb never talk directly. Both read or write
   `xyz.openbmc_project.Led.Group.Asserted`, and the LED manager acts on it.

5. **Associations replace hard-coded paths.**
   Neither path knows the LED group's object path in advance. They follow
   `<inventory>/fault_identifying` or `<chassis>/identifying` to find it.

---

## The three roles

| Role | What it does | sdbusplus API |
|---|---|---|
| **Provide** | Owns an object and exposes properties | `object_server::add_interface()`, `register_property_r/rw()` |
| **Read / write** | Gets or sets another service's property | `asio::getProperty<T>()`, `asio::setProperty()` |
| **Listen** | Reacts when a signal matches a filter | `bus::match_t(bus, rule, callback)` |

---

## The story: two paths, one property

```mermaid
flowchart LR
  INV["Inventory Manager<br/>OperationalStatus.Functional<br/>changes to false"]

  subgraph A["Path A: listen → write<br/>phosphor-led-manager fault-monitor"]
    direction TB
    A1["match_t on PropertiesChanged"] --> A2["matchHandler()<br/>msg.read() → Functional"] --> A3["follow fault_identifying"] --> A4["setProperty<br/>Asserted = !Functional"]
  end

  LED[("xyz.openbmc_project.Led.Group<br/>Asserted")]

  subgraph B["Path B: read / write<br/>bmcweb Redfish"]
    direction TB
    B1["GET / PATCH<br/>LocationIndicatorActive"] --> B2["follow identifying"] --> B3["getProperty / setDbusProperty<br/>Asserted"]
  end

  PROV["LED GroupManager<br/>provides Led.Group objects"]

  INV -->|"PropertiesChanged signal"| A
  A -->|"write"| LED
  B <-->|"read / write"| LED
  PROV -->|"provides"| LED
```

Path A shows **listen → write**. Path B shows **read/write** driven by an HTTP request.
The LED GroupManager is the **provider** both of them depend on.

---

## Station 1 — The three roles in their smallest form (sdbusplus)

### 1-1. Provide a property

[`example/register-property.cpp` L19–L38](https://github.com/openbmc/sdbusplus/blob/a9535391edf580e50b1c3865ca1341913fc6741d/example/register-property.cpp#L19-L38)

- `add_interface(path, interface)` creates an interface on an object path (L23).
- `register_property_r` / `register_property_rw` add read-only and writable properties (L25, L29).
- `emits_change` (L30) makes the property send `PropertiesChanged` automatically when it changes.
  **This is the signal that listeners in Station 2 depend on.**
- `initialize()` (L37) publishes the interface on the bus.

### 1-2. Read a property

[`example/register-property.cpp` L78](https://github.com/openbmc/sdbusplus/blob/a9535391edf580e50b1c3865ca1341913fc6741d/example/register-property.cpp#L78)

```cpp
sdbusplus::asio::getProperty<std::string>(
    bus, service, path, interface, property, callback);
```

The template type is the fifth "coordinate". Ask for the wrong type and the call fails,
which is exactly what [`asyncReadPropertyWithIncorrectType()` L58](https://github.com/openbmc/sdbusplus/blob/a9535391edf580e50b1c3865ca1341913fc6741d/example/register-property.cpp#L58)
demonstrates.

### 1-3. Listen: what a match rule really is

[`include/sdbusplus/bus/match.hpp` L137–L180](https://github.com/openbmc/sdbusplus/blob/a9535391edf580e50b1c3865ca1341913fc6741d/include/sdbusplus/bus/match.hpp#L137-L180)

| Helper | Fires when |
|---|---|
| `interfacesAdded(path)` | An object appears under `path` |
| `interfacesRemoved(path)` | An object disappears under `path` |
| `propertiesChanged(path, iface)` | A property on exactly this path changes |
| `propertiesChangedNamespace(path, iface)` | A property on this path **or any child path** changes |

Each helper just returns a string such as
`type='signal',member='PropertiesChanged',path='...',arg0='...'`.

---

## Station 2 — Path A: listen, then write (phosphor-led-manager)

### 2-1. Entry point

[`fault-monitor/monitor-main.cpp`](https://github.com/openbmc/phosphor-led-manager/blob/ec6e72ef2634eaf48b4b03470acfe55e384e27b9/fault-monitor/monitor-main.cpp)

Create the bus, construct the `Monitor` (which registers the match), then `bus.process_loop()`.
Register first, run the event loop second: the same pattern as bmcweb's startup.

### 2-2. The match, written by hand

[`fault-monitor/operational-status-monitor.hpp` L42–L51](https://github.com/openbmc/phosphor-led-manager/blob/ec6e72ef2634eaf48b4b03470acfe55e384e27b9/fault-monitor/operational-status-monitor.hpp#L42-L51)

```cpp
"type='signal',member='PropertiesChanged', "
"interface='org.freedesktop.DBus.Properties', "
"sender='xyz.openbmc_project.Inventory.Manager', "
"arg0namespace='xyz.openbmc_project.State.Decorator.OperationalStatus'"
```

Three filters: only `PropertiesChanged`, only from Inventory Manager,
only for the `OperationalStatus` interface. Compare this with the helpers in 1-3.

### 2-3. Unpack the signal

[`fault-monitor/operational-status-monitor.cpp` L22–L61](https://github.com/openbmc/phosphor-led-manager/blob/ec6e72ef2634eaf48b4b03470acfe55e384e27b9/fault-monitor/operational-status-monitor.cpp#L22-L61)

```cpp
msg.read(interfaceName, properties);       // L32
const auto it = properties.find("Functional");  // L34
```

A `PropertiesChanged` signal always carries the same shape:
**interface name + a map of changed properties** (+ a list of invalidated ones).

### 2-4. Follow the association, then write

[`fault-monitor/operational-status-monitor.cpp` L63–L126](https://github.com/openbmc/phosphor-led-manager/blob/ec6e72ef2634eaf48b4b03470acfe55e384e27b9/fault-monitor/operational-status-monitor.cpp#L63-L126)

- `getLedGroupPaths()` reads the `endpoints` of `<inventory path>/fault_identifying` (L67, L76).
- `updateAssertedProperty()` sets `Asserted = !Functional` (L105, L116):
  a broken part turns its fault LED on.
- The comment at L89 is worth reading: if the object does not exist, `getProperty()` returns a default value of a different type,
  and an unchecked `std::get<>` would throw inside the signal handler and take the daemon down.

---

## Station 3 — Path B: bmcweb reads, writes and listens

### 3-1. bmcweb listens too

[`include/user_monitor.hpp` L25–L86](https://github.com/openbmc/bmcweb/blob/c4481bd2fee52dd95695b570727f17723d26a985/include/user_monitor.hpp#L25-L86)

- `interfacesRemoved("/xyz/openbmc_project/user")` (L28): a user was deleted.
- `propertiesChangedNamespace(...)` (L81): a user's `UserEnabled` changed (L59).
- Both drop that user's Redfish sessions. Same mechanism as 2-2, built with helpers instead of a hand-written string.
- Registered at startup in [`src/webserver_run.cpp` L132–L133](https://github.com/openbmc/bmcweb/blob/c4481bd2fee52dd95695b570727f17723d26a985/src/webserver_run.cpp#L132-L133),
  before `io.run()` at L140.

### 3-2. Read and write the LED from Redfish

[`redfish-core/lib/led.hpp`](https://github.com/openbmc/bmcweb/blob/c4481bd2fee52dd95695b570727f17723d26a985/redfish-core/lib/led.hpp)

| Step | Lines |
|---|---|
| Follow `<chassis>/identifying` to the LED group | [L182–L201](https://github.com/openbmc/bmcweb/blob/c4481bd2fee52dd95695b570727f17723d26a985/redfish-core/lib/led.hpp#L182-L201) |
| Read `Asserted` → `LocationIndicatorActive` | [L222–L281](https://github.com/openbmc/bmcweb/blob/c4481bd2fee52dd95695b570727f17723d26a985/redfish-core/lib/led.hpp#L222-L281) |
| Write `Asserted` from a PATCH | [L283–L333](https://github.com/openbmc/bmcweb/blob/c4481bd2fee52dd95695b570727f17723d26a985/redfish-core/lib/led.hpp#L283-L333) |

Note the association name: `identifying` here vs `fault_identifying` in 2-4.
**The identify LED and the fault LED are different groups.**

For the full request path, see [bmcweb/01 — A PATCH request's journey](../bmcweb/01-patch-request-lifecycle.md).

---

## Hand-written vs helper match strings

| | phosphor-led-manager (2-2) | bmcweb (3-1) |
|---|---|---|
| How it is built | String literal | `sdbusplus::match_rules` helpers |
| Filters on sender | Yes (`Inventory.Manager`) | No |
| Path scope | Any path | `/xyz/openbmc_project/user` and children |
| Interface filter | `arg0namespace=...OperationalStatus` | `User.Attributes` |

Both end up as the same kind of filter string, which sdbusplus passes to `sd_bus_add_match()`
([`src/bus/match.cpp` L14](https://github.com/openbmc/sdbusplus/blob/a9535391edf580e50b1c3865ca1341913fc6741d/src/bus/match.cpp#L14)).
Helpers are less error-prone; hand-written strings let you add filters the helpers don't cover, such as `sender`.

---

## Code references

| Topic | Location |
|---|---|
| Provide a property | [`sdbusplus/example/register-property.cpp` L19–L38](https://github.com/openbmc/sdbusplus/blob/a9535391edf580e50b1c3865ca1341913fc6741d/example/register-property.cpp#L19-L38) |
| Read a property | [`sdbusplus/example/register-property.cpp` L58–L100](https://github.com/openbmc/sdbusplus/blob/a9535391edf580e50b1c3865ca1341913fc6741d/example/register-property.cpp#L58-L100) |
| Match rule helpers | [`sdbusplus/include/sdbusplus/bus/match.hpp` L137–L180](https://github.com/openbmc/sdbusplus/blob/a9535391edf580e50b1c3865ca1341913fc6741d/include/sdbusplus/bus/match.hpp#L137-L180) |
| Fault monitor entry | [`phosphor-led-manager/fault-monitor/monitor-main.cpp`](https://github.com/openbmc/phosphor-led-manager/blob/ec6e72ef2634eaf48b4b03470acfe55e384e27b9/fault-monitor/monitor-main.cpp) |
| Hand-written match | [`phosphor-led-manager/fault-monitor/operational-status-monitor.hpp` L42–L51](https://github.com/openbmc/phosphor-led-manager/blob/ec6e72ef2634eaf48b4b03470acfe55e384e27b9/fault-monitor/operational-status-monitor.hpp#L42-L51) |
| Signal handler and LED update | [`phosphor-led-manager/fault-monitor/operational-status-monitor.cpp` L22–L126](https://github.com/openbmc/phosphor-led-manager/blob/ec6e72ef2634eaf48b4b03470acfe55e384e27b9/fault-monitor/operational-status-monitor.cpp#L22-L126) |
| bmcweb listeners | [`bmcweb/include/user_monitor.hpp` L25–L86](https://github.com/openbmc/bmcweb/blob/c4481bd2fee52dd95695b570727f17723d26a985/include/user_monitor.hpp#L25-L86) |
| bmcweb LED read/write | [`bmcweb/redfish-core/lib/led.hpp` L182–L333](https://github.com/openbmc/bmcweb/blob/c4481bd2fee52dd95695b570727f17723d26a985/redfish-core/lib/led.hpp#L182-L333) |
