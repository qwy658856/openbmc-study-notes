# OpenBMC Study Notes

Personal notes from reading [OpenBMC](https://github.com/openbmc) source code as a BMC firmware engineer.
Each note follows one real request or signal end to end, with line references, diagrams, and debugging tips.

> These are my own learning notes based on **public upstream code only**.
> They are not affiliated with or endorsed by my employer or the OpenBMC project.

---

## Notes

| # | Topic | What it covers | Status |
|---|-------|----------------|--------|
| 1 | [D-Bus: the three roles, seen through LEDs](dbus/01-three-roles-led.md) | Providing, reading/writing, and watching D-Bus properties (sdbusplus, phosphor-led-manager, bmcweb) | 🚧 Draft |
| 2 | [A PATCH request's journey through bmcweb](bmcweb/01-patch-request-lifecycle.md) | From bmcweb startup to the HTTP response: routing, ObjectMapper lookups, async callbacks, `AsyncResp` | 🚧 Draft |
| 3 | [Debugging Redfish by layer](bmcweb/02-debug-by-layer.md) | Which layer to check for each Redfish error (401 / 403 / 404 / 400 / 500 / 204-but-nothing-happened) | 🚧 Draft |

Status: ✅ Done · 🚧 Draft · 📝 Planned

---

## Repository layout

```text
openbmc-study-notes/
├── README.md
├── bmcweb/      # Redfish server internals
├── dbus/        # D-Bus, sdbusplus, signal matching
└── images/      # Diagrams used in the notes
```

---

## Conventions

- **Pinned commits** – every note states the upstream commit it was written against, e.g.
  bmcweb [`c4481bd`](https://github.com/openbmc/bmcweb/tree/c4481bd2fee52dd95695b570727f17723d26a985).
  Line numbers refer to that commit, so links stay valid when upstream changes.
- **Line references** – written as `file.cpp L120, L144`. The file name appears once and is repeated only when the file changes.
- **Timelines** – `s*` = startup (runs once), `r*` = request dispatch, `t*` = inside the handler.
- **Diagrams** – Mermaid diagrams render directly on GitHub; static images are in `images/`.

---

## Repositories referenced

| Repo | Role |
|------|------|
| [bmcweb](https://github.com/openbmc/bmcweb) | Redfish / web server |
| [sdbusplus](https://github.com/openbmc/sdbusplus) | C++ D-Bus bindings and code generator |
| [phosphor-dbus-interfaces](https://github.com/openbmc/phosphor-dbus-interfaces) | YAML definitions of D-Bus interfaces |
| [phosphor-led-manager](https://github.com/openbmc/phosphor-led-manager) | LED group management and fault monitoring |
| [phosphor-dbus-monitor](https://github.com/openbmc/phosphor-dbus-monitor) | YAML-driven D-Bus property watcher |

---

## About

I'm a firmware engineer, working on BMC (Baseboard Management Controller) firmware for data center servers — the out-of-band controller that lets operators monitor, manage and recover hardware at scale.

My day-to-day sits where software meets hardware: building services on embedded Linux, exposing hardware state through D-Bus, implementing IPMI OEM commands, and debugging Redfish behaviour end to end — from the HTTP request down to the register that drives the hardware.

Before industry, I completed an MSc in Electronic Engineering at the University of Surrey. My dissertation applied Deep Q-Networks to intelligent base station management and reduced energy consumption by 15%. My background also spans embedded systems, FPGA and power electronics, which helps when firmware behaviour depends on what the hardware is actually doing.

I'm currently going deep on the OpenBMC stack and server manageability standards (Redfish, PLDM, MCTP), and this repo is where I share what I learn from the open-source side.

- LinkedIn: [linkedin.com/in/wanyinqiu](https://www.linkedin.com/in/wanyinqiu)

Corrections and suggestions are welcome — feel free to open an issue.
