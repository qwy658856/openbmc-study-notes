# Debugging a Redfish PATCH in bmcweb, Layer by Layer

> **Scope:** When `PATCH /redfish/v1/Chassis/<id>` with `{"LocationIndicatorActive": true}`
> does not behave as expected, which layer failed, and where should you look?
>
> **Prerequisite:** [01 — A PATCH request's journey through bmcweb](01-patch-request-lifecycle.md)
> (step labels such as `s7`, `r3`, `t5` refer to that timeline).
>
> **Source:** [openbmc/bmcweb @ `c4481bd`](https://github.com/openbmc/bmcweb/tree/c4481bd2fee52dd95695b570727f17723d26a985).
> All line numbers refer to this commit.

---

## Key takeaways

1. **Every HTTP response tells you how far the request got.**
   A 401 never reached the router; a 403 never reached the handler; a 204 means bmcweb finished its job.

2. **Split 4xx errors into two groups first.**
   - **bmcweb decided** (L2–L5): routing, privilege, JSON, ObjectMapper lookups. Fix bmcweb or the configuration.
   - **The backend service refused** (L6): the D-Bus error is translated into a Redfish message. Fix or investigate that service.

3. **The same root cause looks different in GET and PATCH.**
   If the LED group cannot be found, GET silently **omits** `LocationIndicatorActive`,
   while PATCH returns **400 PropertyUnknown**.

4. **Timing is a clue.**
   A 500 that returns immediately usually means a D-Bus call failed;
   a 500 after about 25 seconds usually means a backend service hung until the D-Bus call timed out.

5. **A 204 with no visible effect is not a bmcweb bug.**
   If `Led.Group.Asserted` is already `true` on D-Bus, the problem is further down.

---

## The layers

```mermaid
flowchart TB
  subgraph L0["L0 Startup"]
    direction LR
    A0["bmcweb running,<br/>routes registered,<br/>socket listening"] -.-> F0["❌ connection refused<br/>TLS failure"]
  end
  subgraph L1["L1 Connection and auth"]
    direction LR
    A1["accept, TLS,<br/>authenticate()"] -.-> F1["❌ 401"]
  end
  subgraph L2["L2 Routing and privilege"]
    direction LR
    A2["findRoute()<br/>validatePrivilege()"] -.-> F2["❌ 404 / 405 / 403"]
  end
  subgraph L3["L3 Input parsing"]
    direction LR
    A3["readJsonPatch()"] -.-> F3["❌ 400 MalformedJSON<br/>PropertyValueTypeError<br/>PropertyUnknown"]
  end
  subgraph L4["L4 Find chassis"]
    direction LR
    A4["GetSubTree<br/>filename() == id<br/>interface check"] -.-> F4["❌ 404 ResourceNotFound<br/>400 PropertyUnknown<br/>500 InternalError"]
  end
  subgraph L5["L5 Find LED group"]
    direction LR
    A5["GetAssociatedSubTree<br/>chassis/identifying<br/>exactly one?"] -.-> F5["❌ 400 PropertyUnknown"]
  end
  subgraph L6["L6 Write and translate errors"]
    direction LR
    A6["setDbusProperty<br/>afterSetProperty()"] -.-> F6["❌ 400 / 503 / 500<br/>from the backend"]
  end
  subgraph L7["L7 Downstream"]
    direction LR
    A7["LED service<br/>Led.Physical<br/>driver / hardware"] -.-> F7["❌ 204 but<br/>no visible effect"]
  end
  L0 --> L1 --> L2 --> L3 --> L4 --> L5 --> L6 --> L7
```

---

### L0 — Startup

**What happens:** bmcweb connects to D-Bus, registers routes and signal matches, builds the route trie,
opens the listening socket and enters `io.run()`. (`s0`–`s9`)

| Symptom | Likely cause |
|---|---|
| `Connection refused`, TLS handshake failure, no answer at all | bmcweb is not running, keeps crashing, or failed during startup |

**Check:**
```bash
systemctl status bmcweb
journalctl -u bmcweb -b
```

**Code:** [`src/webserver_run.cpp` L51–L145](https://github.com/openbmc/bmcweb/blob/c4481bd2fee52dd95695b570727f17723d26a985/src/webserver_run.cpp#L51-L145)

---

### L1 — Connection and authentication

**What happens:** the connection is accepted, headers are read, and the user is authenticated
before the request reaches the router. (`r1`–`r5`)

| Symptom | Likely cause |
|---|---|
| `401 Unauthorized` | Wrong credentials, expired session token, or the auth method is disabled |

**Code:** [`http/http_connection.hpp` L649](https://github.com/openbmc/bmcweb/blob/c4481bd2fee52dd95695b570727f17723d26a985/http/http_connection.hpp#L649)

---

### L2 — Routing and privilege

**What happens:** the router looks up `PATCH` + URL in the trie built at startup,
then checks the user's privileges against the rule. (`r7`–`r9`)

| Symptom | Likely cause |
|---|---|
| `404` and **no** `Matched rule` line in the debug log | URL typo, missing trailing `/`, or the module was not compiled in |
| `405 Method Not Allowed` | The URL exists but this method is not registered; see the `Allow` header |
| `403 InsufficientPrivilege` | The account's role does not satisfy `privileges::patchChassis` |

**Check:** turn on debug logging and look for the router match.
```bash
busctl call xyz.openbmc_project.bmcweb /xyz/openbmc_project/bmcweb \
    xyz.openbmc_project.bmcweb SetLogLevel s DEBUG
journalctl -u bmcweb -f
# Present: Matched rule '/redfish/v1/Chassis/<str>/' PATCH  → L0–L2 are fine
# Absent:  the request never reached the handler            → stay in L0–L2
```

**Code:** [`http/routing.hpp` L298–L358](https://github.com/openbmc/bmcweb/blob/c4481bd2fee52dd95695b570727f17723d26a985/http/routing.hpp#L298-L358),
[`redfish-core/lib/chassis.hpp` L894–L905](https://github.com/openbmc/bmcweb/blob/c4481bd2fee52dd95695b570727f17723d26a985/redfish-core/lib/chassis.hpp#L894-L905)

---

### L3 — Input parsing

**What happens:** `readJsonPatch()` reads the request body into typed variables. (`t1`)

| Symptom | Likely cause |
|---|---|
| `400 MalformedJSON` | Invalid JSON syntax |
| `400 PropertyValueTypeError` | Wrong type, e.g. `"true"` (string) instead of `true` (boolean) |
| `400 PropertyUnknown` | Property name misspelled, or not supported by this resource |

**Check:** the request body against the Redfish schema.

**Code:** [`redfish-core/lib/chassis.hpp` L808](https://github.com/openbmc/bmcweb/blob/c4481bd2fee52dd95695b570727f17723d26a985/redfish-core/lib/chassis.hpp#L808)

---

### L4 — Find the chassis (1st ObjectMapper query)

**What happens:** bmcweb asks ObjectMapper for all chassis-type objects, picks the one whose
D-Bus path ends with the Redfish ID, and checks that it has an LED-capable interface. (`t3`–`t6`)

| Symptom | Likely cause |
|---|---|
| `500 InternalError` (fast) | The `GetSubTree` call itself failed; check `ec` in the journal |
| `404 ResourceNotFound` (Chassis) | No D-Bus path ends with this ID |
| `400 PropertyUnknown` (name is correct) | The chassis object lacks `Chassis`, `Panel` or `Board.Motherboard` interfaces |

**Check:**
```bash
busctl call xyz.openbmc_project.ObjectMapper /xyz/openbmc_project/object_mapper \
    xyz.openbmc_project.ObjectMapper GetSubTree sias \
    /xyz/openbmc_project/inventory 0 1 xyz.openbmc_project.Inventory.Item.Chassis
# Is there a path whose last segment equals <chassis_id>?
```

**Code:** [`redfish-core/lib/chassis.hpp` L823–L887](https://github.com/openbmc/bmcweb/blob/c4481bd2fee52dd95695b570727f17723d26a985/redfish-core/lib/chassis.hpp#L823-L887),
[interface list L55–L58](https://github.com/openbmc/bmcweb/blob/c4481bd2fee52dd95695b570727f17723d26a985/redfish-core/lib/chassis.hpp#L55-L58)

---

### L5 — Find the LED group (2nd ObjectMapper query)

**What happens:** bmcweb follows the `<chassis>/identifying` association to a
`xyz.openbmc_project.Led.Group` object. It must find **exactly one**. (`t7`–`t8`)

| Symptom | Likely cause |
|---|---|
| `400 PropertyUnknown` on PATCH | Zero **or more than one** LED group behind the association |
| `LocationIndicatorActive` missing from GET | Same root cause; GET omits the property instead of failing |

**Check:**
```bash
busctl get-property xyz.openbmc_project.ObjectMapper \
    <chassis_path>/identifying xyz.openbmc_project.Association endpoints
# Expect exactly one LED group path
```

> **Trap:** an extra association makes the LED disappear from Redfish entirely,
> and the reason is only logged at DEBUG level.

**Code:** [`redfish-core/lib/led.hpp` L143–L201](https://github.com/openbmc/bmcweb/blob/c4481bd2fee52dd95695b570727f17723d26a985/redfish-core/lib/led.hpp#L143-L201)
(GET path: [L222–L248](https://github.com/openbmc/bmcweb/blob/c4481bd2fee52dd95695b570727f17723d26a985/redfish-core/lib/led.hpp#L222-L248))

---

### L6 — Write the property and translate errors

**What happens:** bmcweb sets `Led.Group.Asserted` and `afterSetProperty()` maps the D-Bus
result to an HTTP response. (`t9`–`t11`)

| Symptom | D-Bus error from the backend |
|---|---|
| `204 No Content` | Success |
| `400 PropertyValueIncorrect` | `xyz.openbmc_project.Common.Error.InvalidArgument` |
| `400 PropertyNotWritable` | `xyz.openbmc_project.Common.Error.NotAllowed` |
| `400 PropertyValueExternalConflict` | `xyz.openbmc_project.Common.Error.Unavailable` |
| `503 ServiceTemporarilyUnavailable` | `xyz.openbmc_project.State.{Chassis,Host}.Error.BMCNotReady` |
| `404 ResourceNotFound` | `host_unreachable` (service or object not found) |
| `500 InternalError` (fast) | Any D-Bus error bmcweb does not recognise |
| `500 InternalError` (~25 s) | The backend did not answer before the D-Bus call timed out |

**Check:** these errors are raised by the **backend service**, not by bmcweb.
Look at that service's journal to see why it refused.
```bash
journalctl -u bmcweb | grep "D-Bus error setting Redfish Property"
journalctl -u <led_service_unit>
```

**Code:** [`redfish-core/src/utils/dbus_utils.cpp` L27](https://github.com/openbmc/bmcweb/blob/c4481bd2fee52dd95695b570727f17723d26a985/redfish-core/src/utils/dbus_utils.cpp#L27),
[`redfish-core/lib/led.hpp` L283–L309](https://github.com/openbmc/bmcweb/blob/c4481bd2fee52dd95695b570727f17723d26a985/redfish-core/lib/led.hpp#L283-L309)

---

### L7 — Downstream (outside bmcweb)

**What happens:** the LED service applies the group to physical LEDs, which go through a driver to hardware.

| Symptom | Likely cause |
|---|---|
| `204`, but the LED does not change | Group-to-physical mapping, the LED service, the driver, or hardware |

**Check:**
```bash
busctl get-property <led_service> <led_group_path> \
    xyz.openbmc_project.Led.Group Asserted
# true  → bmcweb did its job; continue with Led.Physical and the driver
# false → the write did not stick; go back to L6
```

---

## Cross-layer symptoms

| Symptom | Likely cause |
|---|---|
| Client hangs until timeout | An `asyncResp` copy is held somewhere long-lived, so the response is never sent |
| `200` with missing fields | A lambda did not capture `asyncResp`, so the response was sent before the D-Bus reply arrived |

See [`include/async_resp.hpp` L17–L34](https://github.com/openbmc/bmcweb/blob/c4481bd2fee52dd95695b570727f17723d26a985/include/async_resp.hpp#L17-L34)
for why the response is sent when the last `shared_ptr` is released.

---

## Quick reference

| What you see | Layer | First thing to check |
|---|---|---|
| Connection refused / TLS failure | L0 | `systemctl status bmcweb`, `journalctl -u bmcweb -b` |
| 401 | L1 | Credentials, session token |
| 404, no `Matched rule` in log | L2 | URL spelling, trailing `/`, module compiled in |
| 405 | L2 | `Allow` response header |
| 403 InsufficientPrivilege | L2 | Account role vs `privileges::patchChassis` |
| 400 MalformedJSON / TypeError / misspelled name | L3 | Request body vs schema |
| 404 ResourceNotFound (Chassis) | L4 | `GetSubTree`: does a path end with the ID? |
| 400 PropertyUnknown (name correct) | L4 / L5 | Chassis interfaces; `identifying` endpoints count |
| 500, fast | L4 / L6 | `DBUS response error` and `ec` in the journal |
| 500, ~25 s | L6 / L7 | Backend service hung |
| 400 PropertyValueIncorrect / NotWritable, 503 | L6 → L7 | Backend service journal |
| 204, no visible effect | L7 | `Led.Group.Asserted` on D-Bus |
| Hang / incomplete response | Cross-layer | `asyncResp` lifetime |

---

## Debug order: outside in

1. **Did the request reach the handler?** Turn on DEBUG and look for `Matched rule`.
   If not, stay in L0–L2.
2. **Inside the handler:** reproduce each D-Bus call with `busctl` in order —
   L4 `GetSubTree`, L5 association endpoints, L6 `set-property`.
   The first one that differs from what you expect is the failing layer.
3. **`busctl set-property` works but nothing changes:** it is not bmcweb. Go to L7.
4. **Restore the log level** when done:
   ```bash
   busctl call xyz.openbmc_project.bmcweb /xyz/openbmc_project/bmcweb \
       xyz.openbmc_project.bmcweb SetLogLevel s ERROR
   ```
