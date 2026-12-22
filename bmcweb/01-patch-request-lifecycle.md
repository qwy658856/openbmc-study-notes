# A PATCH Request's Journey Through bmcweb

> **Scope:** How bmcweb starts up, and what happens from the moment a client sends
> `PATCH /redfish/v1/Chassis/<id>` with `{"LocationIndicatorActive": true}`
> until the HTTP response goes back.
>
> **Source:** [openbmc/bmcweb @ `c4481bd`](https://github.com/openbmc/bmcweb/tree/c4481bd2fee52dd95695b570727f17723d26a985).
> All line numbers refer to this commit.

![Redfish to D-Bus call chain](../images/redfish-dbus-flow-en.png)

---

## Key takeaways

1. **Startup only registers; the event loop executes.**
   Routes, D-Bus signal matches and the listening socket are all *registered* during startup.
   Nothing runs until `io.run()` enters the event loop. Every request is handled through callbacks after that.

2. **`requestRoutesChassis()` does not run when a PATCH arrives.**
   It runs once at startup to store a rule (URL + method + privilege + handler) in the router.
   At request time, the router only *looks up* that rule and calls the stored handler.

3. **One PATCH returns control to the event loop three times.**
   - wait for ObjectMapper to find the chassis
   - wait for ObjectMapper to find the LED group (via association)
   - wait for the LED service to confirm the property write

4. **Nobody "sends" the response explicitly.**
   `AsyncResp` is held by `shared_ptr` in every lambda. When the last copy is released,
   `~AsyncResp()` calls `res.end()`, which writes the response back to the client.

5. **The Redfish ID is the last segment of the D-Bus object path.**
   `/redfish/v1/Chassis/chassis` matches `/xyz/openbmc_project/inventory/.../chassis`
   through `objPath.filename() == chassisId`.

---

## Full timeline

Notation: a file name is written only when the file changes; following line numbers belong to the same file.
`→` means "calls" or "jumps to".

### Startup phase (runs once at boot)

```text
s0  main() → runCLI() → runWebserver()                   webserver_cli.cpp L119
                                                         → webserver_run.cpp L51
s1  Get io_context, create App app                        L53, L54
     └ app holds an empty Router
s2  Connect to system D-Bus (sdbusplus::asio::connection) L56, L58
     └ stored in crow::connections::systemBus
       every getSubTree / setProperty in handlers uses this connection
s3  Expose bmcweb's own D-Bus interface (SetLogLevel)     L60, L66, L68
s4  Load persistent data (sessions, config)               L71
s5  Register routes                                       L76–124
     ├ RedfishService::getInstance(app)                    L88
     │   └ RedfishService constructor                       redfish.cpp L74
     │       └ requestRoutesChassis(app)                    L113
     │           └ BMCWEB_ROUTE(...)                        chassis.hpp L894, L901
     │             .privileges(patchChassis)
     │             .methods(patch)(bind_front(handleChassisPatch))
     │             → creates a rule in router.allRules (not searchable yet)
     └ other modules (KVM, login, REST...) register too    webserver_run.cpp L76–124
s6  Register D-Bus signal matches                         L129, L132, L133
     └ registerUserRemovedSignal / registerUserPropertiesChangedSignal
       (only the match is registered; no signal received yet)
s7  app.run()                                             L136 → app.hpp L186
     ├ validate()      build a per-method trie from allRules         L188 → routing.hpp L161
     │                 "/redfish/v1/Chassis/<str>/" becomes searchable here
     ├ setupSocket()   get the listening socket (usually 443)        app.hpp L190
     └ server->run()   arm async_accept (registered, not running yet) L193
                                                         → http_server.hpp L79, L151
s8  request_name("xyz.openbmc_project.bmcweb")            webserver_run.cpp L138
     └ claim bmcweb's well-known name on D-Bus
s9  io.run()                                              L140
     └ enter the event loop and block here; everything after this is a callback
```

### Request phase (runs once per PATCH)

```text
     ── everything below is a callback invoked by the event loop inside io.run() ──

r1  Client connects → async_accept callback fires         http_server.hpp L151
     → afterAccept() → connection->start()                L120, L144
r2  start(): TLS handshake, then read headers             http_connection.hpp L207, L203
     → doReadHeaders() → afterReadHeaders()               L677, L610
r3  authenticate(): username/password or session token    L649
r4  Read body → handle()                                  L674, L761, L758 → L386
r5  Create asyncResp, set completion handler              L447, L448
r6  handler->handle(req, asyncResp)                       L463
     → router.handle()                                    app.hpp L53
r7  findRoute(): look up PATCH + URL in the trie from s7  routing.hpp L298, L301
     └ "/redfish/v1/Chassis/chassis/" matches "<str>", params = ["chassis"]
r8  validatePrivilege()                                   L354
r9  rule.handle(*req, asyncResp, params)                  L357
     → calls bind_front(handleChassisPatch) stored in s5   chassis.hpp L904

t0  handleChassisPatch() starts                           L792
t1  readJsonPatch() → locationIndicatorActive = true      L808
t2  chassisId = param                                     L821
t3  getSubTree(...) sends a D-Bus method call; lambda is stored   L823 → dbus_utility.cpp L78
     └ capture [asyncResp, chassisId, locationIndicatorActive]   chassis.hpp L826
t4  handleChassisPatch() returns       ← response NOT sent yet (lambda still holds asyncResp)
     … event loop handles other events …

t5  ObjectMapper replies → lambda runs
     ├ ec set → 500 InternalError                         L831
     ├ match subtree by filename() != chassisId           L849
     └ check LED-capable interfaces                       L864
t6  setLocationIndicatorActive(asyncResp, path, bool)     L875
     (no matching interface → 400 PropertyUnknown         L880)
     → getLedGroupPath()                                  led.hpp L321, L326 → L182
t7  GetAssociatedSubTree(<chassis>/identifying): 2nd ObjectMapper query   L193
                                                         → dbus_utility.cpp L122
     … back to the event loop, waiting for ObjectMapper …
t8  handleLedGroupSubtree(): exactly one match required   led.hpp L199 → L143
t9  setLedState() → setDbusProperty(Asserted = true)      L331 → L283, L307
     → sdbusplus::asio::setProperty                        dbus_utils.hpp L53, L64
     … back to the event loop, waiting for the LED service …
t10 afterSetProperty(): success → 204, failure → mapped Redfish error   L70 → dbus_utils.cpp L27
t11 Last asyncResp released → ~AsyncResp()                async_resp.hpp L28, L30
     → res.end() → completeRequestHandler                  http_response.hpp L284, L296
     → completeRequest(): write response to client         http_connection.hpp L506
     … event loop waits for the next event …
```

---

## Flowcharts

### 1. Startup (runs once at boot)

Everything here is **registration**. Nothing is executed until `io.run()` starts the event loop.

```mermaid
flowchart TB
  subgraph A["Setup　webserver_run.cpp"]
    direction LR
    S0["s0 main → runWebserver()"] --> S1["s1 App app<br/>empty Router"] --> S2["s2 connect<br/>system D-Bus"] --> S3["s3 expose<br/>SetLogLevel"] --> S4["s4 load<br/>persistent data"]
  end

  subgraph B["Register　nothing runs yet"]
    direction LR
    S5["s5 requestRoutesChassis()<br/>BMCWEB_ROUTE → rule"] --> S6["s6 register D-Bus<br/>signal matches"]
  end

  subgraph C["app.run()　app.hpp"]
    direction LR
    S7a["validate()<br/>rules → per-method trie"] --> S7b["setupSocket()<br/>listen on 443"] --> S7c["server->run()<br/>arm async_accept"]
  end

  subgraph D["Go live"]
    direction LR
    S8["s8 request_name<br/>xyz.openbmc_project.bmcweb"] --> S9(["s9 io.run()<br/>event loop blocks here"])
  end

  A --> B
  B -->|"rules in allRules<br/>not searchable yet"| C
  C -->|"/redfish/v1/Chassis/#lt;str#gt;/<br/>now searchable"| D
```

### 2. PATCH request (runs once per request)

Every step is a callback from the event loop. The handler returns early and the work continues
across **three waits** (⏳) before the response is sent.

```mermaid
flowchart TB
  subgraph R["Connection　http_server.hpp / http_connection.hpp"]
    direction LR
    R1["r1 async_accept fires<br/>connection->start()"] --> R2["r2 TLS handshake<br/>read headers"] --> R3["r3 authenticate()"] --> R4["r4 read body<br/>handle()"] --> R5["r5 create asyncResp<br/>set completion handler"]
  end

  subgraph D["Dispatch　routing.hpp"]
    direction LR
    R7["r7 findRoute()<br/>PATCH + URL → trie"] --> R8["r8 validatePrivilege()"] --> R9["r9 rule.handle()<br/>params = chassis"]
  end

  subgraph H["handleChassisPatch　chassis.hpp"]
    direction LR
    T1["t1 readJsonPatch()<br/>bool = true"] --> T2["t2 chassisId = param"] --> T3["t3 getSubTree()<br/>capture asyncResp"] --> T4["t4 return<br/>response not sent"]
  end

  W1{{"⏳ wait #1<br/>ObjectMapper: find chassis"}}

  subgraph C1["Callback 1　chassis.hpp → led.hpp"]
    direction LR
    T5["t5 filename() == chassisId<br/>check interfaces"] --> T6["t6 setLocationIndicatorActive()"] --> T7["t7 GetAssociatedSubTree<br/>chassis/identifying"]
  end

  W2{{"⏳ wait #2<br/>ObjectMapper: find LED group"}}

  subgraph C2["Callback 2　led.hpp → dbus_utils.hpp"]
    direction LR
    T8["t8 handleLedGroupSubtree()<br/>exactly one?"] --> T9["t9 setDbusProperty<br/>Led.Group.Asserted = true"]
  end

  W3{{"⏳ wait #3<br/>LED service: set property"}}

  subgraph C3["Callback 3 and response"]
    direction LR
    T10["t10 afterSetProperty()<br/>204 or mapped error"] --> T11["t11 last asyncResp released<br/>~AsyncResp() → res.end()"] --> T12(["completeRequest()<br/>response to client"])
  end

  R --> D --> H --> W1 --> C1 --> W2 --> C2 --> W3 --> C3
```

---

## Code references

| Step | Location |
|---|---|
| Startup sequence | [`src/webserver_run.cpp` L51–L145](https://github.com/openbmc/bmcweb/blob/c4481bd2fee52dd95695b570727f17723d26a985/src/webserver_run.cpp#L51-L145) |
| Route registration | [`redfish-core/lib/chassis.hpp` L894–L905](https://github.com/openbmc/bmcweb/blob/c4481bd2fee52dd95695b570727f17723d26a985/redfish-core/lib/chassis.hpp#L894-L905) |
| `app.run()` / `validate()` | [`http/app.hpp` L186–L194](https://github.com/openbmc/bmcweb/blob/c4481bd2fee52dd95695b570727f17723d26a985/http/app.hpp#L186-L194) |
| Accept loop | [`http/http_server.hpp` L120–L160](https://github.com/openbmc/bmcweb/blob/c4481bd2fee52dd95695b570727f17723d26a985/http/http_server.hpp#L120-L160) |
| Create `asyncResp` | [`http/http_connection.hpp` L447–L463](https://github.com/openbmc/bmcweb/blob/c4481bd2fee52dd95695b570727f17723d26a985/http/http_connection.hpp#L447-L463) |
| Router dispatch | [`http/routing.hpp` L298–L358](https://github.com/openbmc/bmcweb/blob/c4481bd2fee52dd95695b570727f17723d26a985/http/routing.hpp#L298-L358) |
| PATCH handler | [`redfish-core/lib/chassis.hpp` L792–L887](https://github.com/openbmc/bmcweb/blob/c4481bd2fee52dd95695b570727f17723d26a985/redfish-core/lib/chassis.hpp#L792-L887) |
| LED group lookup | [`redfish-core/lib/led.hpp` L143–L201](https://github.com/openbmc/bmcweb/blob/c4481bd2fee52dd95695b570727f17723d26a985/redfish-core/lib/led.hpp#L143-L201) |
| LED write | [`redfish-core/lib/led.hpp` L283–L333](https://github.com/openbmc/bmcweb/blob/c4481bd2fee52dd95695b570727f17723d26a985/redfish-core/lib/led.hpp#L283-L333) |
| D-Bus → Redfish error mapping | [`redfish-core/src/utils/dbus_utils.cpp` L27](https://github.com/openbmc/bmcweb/blob/c4481bd2fee52dd95695b570727f17723d26a985/redfish-core/src/utils/dbus_utils.cpp#L27) |
| `AsyncResp` destructor | [`include/async_resp.hpp` L17–L34](https://github.com/openbmc/bmcweb/blob/c4481bd2fee52dd95695b570727f17723d26a985/include/async_resp.hpp#L17-L34) |
| `Response::end()` | [`http/http_response.hpp` L284–L298](https://github.com/openbmc/bmcweb/blob/c4481bd2fee52dd95695b570727f17723d26a985/http/http_response.hpp#L284-L298) |
