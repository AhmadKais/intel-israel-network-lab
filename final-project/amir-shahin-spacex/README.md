# Amir Shahin – SpaceX Israel network project: build it from zero, device by device

> 🇮🇱 **גרסה בעברית (Hebrew version):** [README-he.md](README-he.md)

> **For Amir Shahin** (final project, questionnaire 735918). This is a **complete, click-by-click guide**: it tells you **what to click, what to drag, what to type, where to type it, and why**, one device after the other, until the whole SpaceX Israel network works.
> You don't need to know anything before you start. Just follow it **in order**.
>
> * **The structure** is taken from one of last year's best projects (3 branches; each branch has a MAIN + BACKUP router with HSRP, two distribution switches, four department switches, a server, and an EDGE router that speaks BGP with an ISP), with that project's mistakes fixed.
> * **The names** come from **your proposal**: SpaceX; Tel Aviv (HQ), Yokneam and Mitzpe Ramon; your departments.
> * **Everything here was built and tested** in Cisco Packet Tracer 9 before it was written. If you type exactly what is written, it will work.
> * **Screenshots for every step:** under the steps you will find blocks like **📷 Screenshots…**: click them to open the picture of exactly what your screen must look like (taken in Packet Tracer 9.0.1). They are closed by default so the text stays easy to read.
> * **Exam practice (section 10):** 30 questions with answers, 8 live "what happens if…" demos and 6 build missions. Every demo and mission was done on the tested network and has screenshots.
> * **Ready-made configurations:** the folder [`configs/`](configs/) has the full configuration of every router, switch and the ASA, one text file per device, so you can compare your work.

![The finished network](images/20-full-topology.png)

---

## Contents

* [0. Before you start](#0-before-you-start)
* [1. The big picture](#1-the-big-picture)
* [2. The plan (names, VLANs, addresses, passwords)](#2-the-plan-names-vlans-addresses-passwords)
* [3. Step A: place the 60 devices, one by one](#3-step-a-place-the-60-devices-one-by-one)
* [4. Step B: connect the 75 cables, one by one](#4-step-b-connect-the-75-cables-one-by-one)
* [5. Step C: how to type commands (CLI basics)](#5-step-c-how-to-type-commands-cli-basics)
* [6. Step D: configure the network devices, one by one](#6-step-d-configure-the-network-devices-one-by-one)
* [7. Step E: configure the 4 servers](#7-step-e-configure-the-4-servers)
* [8. Step F: configure the 27 PCs](#8-step-f-configure-the-27-pcs)
* [9. Step G: test everything](#9-step-g-test-everything)
* [10. Exam missions: practise what the examiner will ask](#10-exam-missions-practise-what-the-examiner-will-ask)
* [11. Troubleshooting](#11-troubleshooting)
* [12. What is covered from your proposal](#12-what-is-covered-from-your-proposal)
* [13. Appendix: configuration files](#13-appendix-configuration-files)

---

## 0. Before you start

**What you need:** Cisco Packet Tracer **9.x** (8.2 also works), a mouse, and about 10–15 hours. Do it over several days; it's fine to stop after any step.

**Golden rules**

1. **Do the steps in order.** Every step needs the previous ones.
2. **Save very often** with `Ctrl + S`. Packet Tracer can crash.
3. **Names must be exactly as written** (capital letters, `-`). Later commands use these names.
4. When a box says **✅ Check**, do the check. **Don't continue until it passes.**
5. `Text in this font` = something to **click** or to **type exactly**.
6. In the command window you may **copy-paste**: select the lines on this page → `Ctrl + C` → click inside the black CLI window → `Ctrl + V`. **Read the "why" before you paste**, because the examiner will ask you to explain every line. If pasting doesn't work, type the lines one by one and press `Enter` after each line.

**Basic mouse moves in Packet Tracer**

| To… | Do this |
|---|---|
| put a device on the screen | click its icon in the bottom-left palette, then click once on an empty place in the white area |
| open a device | click it once (a window with tabs opens: Physical / Config / CLI / Desktop / Services) |
| move a device | drag it with the left mouse button |
| drag ("drag and drop") | press the left mouse button on the item, **keep it pressed**, move the mouse to the target, release |
| close a device window | the `X` at the top-right of that window |
| zoom in / out | the magnifier icons in the top toolbar, or `Ctrl` + mouse wheel |
| delete a mistake | select it and press `Delete`, or the `X` (Delete) tool in the second toolbar row |
| undo | `Ctrl + Z` |

---

## 1. The big picture

SpaceX Israel has **3 branches**. Each branch has departments (management, sales, engineering…) and every department
gets its own **VLAN**, a separate "virtual network", so departments don't see each other's traffic unless a router lets them.

| Branch | Role (from your proposal) | Routing protocol inside the branch | Special things in this branch |
|---|---|---|---|
| **Tel Aviv (TLV)** | HQ: management, Starlink sales | **OSPF area 0** | main DNS/web/mail server `www.spacex.com` |
| **Yokneam (YOK)** | engineering center (north) | **EIGRP 20** | **ASA firewall** to the internet, **multilayer switch (3560)**, **static NAT** for the web server, **PAT** on the ASA |
| **Mitzpe Ramon (MR)** | ground station (south) | **OSPF area 1** | **PAT (NAT overload)** on the routers |

Between the branches there is an **ISP** (internet provider). Every branch has an **EDGE router** that talks
**BGP** with the ISP. BGP is the protocol that connects different companies/networks on the internet.
The ISP also has an **INTERNET-SRV** (address `8.8.8.8`, name `www.starlink.com`) that plays "the internet".

### What is inside ONE branch (all three are built the same way)

```
                       ISP (BGP)
                          |
                      [R-EDGE]            <- talks BGP to the ISP, OSPF/EIGRP to the branch
                     /        \   (serial cables)
               [R-MAIN]      [R-BKP]      <- two routers = redundancy (HSRP). PCs use a "virtual" gateway .254
                   |             |
             [SW-DIST1]=====[SW-DIST2]    <- distribution switches (trunks, VTP server, STP root)
               |  |  |  \   / |  |  |
           [SW-MGMT][SW-dept2][SW-dept3][SW-SRV]   <- one access switch per department/VLAN
             PCs      PCs       PCs      SERVER
```

* **Why two routers (MAIN + BKP)?** If MAIN breaks, BKP takes over automatically. This is **HSRP**:
  both routers share a "virtual" IP address (`.254`) that the PCs use as their gateway.
* **Why two distribution switches?** Same reason: every department switch has a cable to **both** of them.
  **STP** (Spanning Tree) blocks one path so there is no loop, and opens it if the other path breaks.
* **Why one router port for 4 VLANs?** It's called **router-on-a-stick**: one physical port (`G0/0`) is
  divided into 4 sub-interfaces (`G0/0.100`, `G0/0.120`…), one per VLAN.
* **Why a server in every branch?** It gives the PCs IP addresses (**DHCP**), translates names (**DNS**),
  checks admin passwords (**AAA/RADIUS**), gives the time (**NTP**), and stores logs (**Syslog**).

### Close-up of the Tel Aviv branch (what you will build first)

![Tel Aviv branch](images/21-branch-closeup-tlv.png)

---

## 2. The plan (names, VLANs, addresses, passwords)

> Engineers always **plan first, build second**. Print this section or keep it open next to Packet Tracer.

### 2.1 Device list (60 devices)

| Where | Device name | Model in Packet Tracer | What it does |
|---|---|---|---|
| Internet | `ISP` | Router **1941** + 2 × **HWIC-2T** | The internet provider, BGP AS 400 |
| Internet | `INTERNET-SRV` | **Server-PT** | "The internet": 8.8.8.8, www.starlink.com |
| each branch | `XXX-R-EDGE` | Router **1941** + 2 × **HWIC-2T** | Branch ↔ ISP (BGP) |
| each branch | `XXX-R-MAIN` | Router **1941** + 1 × **HWIC-2T** | Main gateway (HSRP active) |
| each branch | `XXX-R-BKP` | Router **1941** + 1 × **HWIC-2T** | Backup gateway (HSRP standby) |
| each branch | `XXX-SW-DIST1` | Switch **2960** (2960-24TT) | Distribution switch 1, VTP server |
| TLV, MR | `XXX-SW-DIST2` | Switch **2960** | Distribution switch 2 |
| Yokneam | `YOK-MLS-CORE` | Multilayer switch **3560-24PS** | Distribution switch 2 (and STP root) |
| each branch | 4 access switches (see table below) | Switch **2960** | One per department |
| each branch | `XXX-PC1` … `XXX-PC9` | **PC-PT** | 3 PCs per department |
| each branch | `XXX-SRV` | **Server-PT** | Branch server |
| Yokneam | `YOK-ASA` | Security → **5506-X** | Firewall between Yokneam and the internet |

`XXX` = `TLV`, `YOK` or `MR`.

### 2.2 VLANs and IP addresses per branch

Every VLAN is a `/24` network (`255.255.255.0`). In **every** VLAN the addresses are used like this:

| Address | Who |
|---|---|
| `.1` | the branch server (only in the SERVERS VLAN) |
| `.11` – `.110` | PCs (given automatically by DHCP) |
| `.241` – `.246` | the switches' management addresses (only in the MANAGEMENT VLAN) |
| `.252` | R-MAIN's real address |
| `.253` | R-BKP's real address |
| `.254` | **HSRP virtual gateway**: the PCs' "Default Gateway" |


**Tel Aviv (TLV)**: access switches `TLV-SW-MGMT`, `TLV-SW-SALES`, `TLV-SW-CS`, `TLV-SW-SRV`

| VLAN | Name | Network | Gateway (HSRP) | MAIN | BKP | Access switch |
|---|---|---|---|---|---|---|
| 100 | MANAGEMENT | 192.168.100.0/24 | 192.168.100.254 | .252 | .253 | `TLV-SW-MGMT` |
| 120 | STARLINK-SALES | 192.168.120.0/24 | 192.168.120.254 | .252 | .253 | `TLV-SW-SALES` |
| 140 | CUSTOMER-SERVICE | 192.168.140.0/24 | 192.168.140.254 | .252 | .253 | `TLV-SW-CS` |
| 160 | SERVERS | 192.168.160.0/24 | 192.168.160.254 | .252 | .253 | `TLV-SW-SRV` |

Server `TLV-SRV` = **192.168.160.1**. Switch management IPs (VLAN 100): DIST1 .241, TLV-SW-DIST2 .242, access switches .243–.246 (in the order above).


**Yokneam (YOK)**: access switches `YOK-SW-MGMT`, `YOK-SW-SOFT`, `YOK-SW-AVIO`, `YOK-SW-SRV`

| VLAN | Name | Network | Gateway (HSRP) | MAIN | BKP | Access switch |
|---|---|---|---|---|---|---|
| 10 | MANAGEMENT | 192.168.10.0/24 | 192.168.10.254 | .252 | .253 | `YOK-SW-MGMT` |
| 11 | SOFTWARE-ENG | 192.168.11.0/24 | 192.168.11.254 | .252 | .253 | `YOK-SW-SOFT` |
| 12 | AVIONICS | 192.168.12.0/24 | 192.168.12.254 | .252 | .253 | `YOK-SW-AVIO` |
| 13 | SERVERS | 192.168.13.0/24 | 192.168.13.254 | .252 | .253 | `YOK-SW-SRV` |

Server `YOK-SRV` = **192.168.13.1**. Switch management IPs (VLAN 10): DIST1 .241, YOK-MLS-CORE .242, access switches .243–.246 (in the order above).


**Mitzpe Ramon (MR)**: access switches `MR-SW-MGMT`, `MR-SW-GROUND`, `MR-SW-SAT`, `MR-SW-SRV`

| VLAN | Name | Network | Gateway (HSRP) | MAIN | BKP | Access switch |
|---|---|---|---|---|---|---|
| 180 | MANAGEMENT | 192.168.180.0/24 | 192.168.180.254 | .252 | .253 | `MR-SW-MGMT` |
| 190 | GROUND-STATION | 192.168.190.0/24 | 192.168.190.254 | .252 | .253 | `MR-SW-GROUND` |
| 200 | SATELLITE-CTRL | 192.168.200.0/24 | 192.168.200.254 | .252 | .253 | `MR-SW-SAT` |
| 210 | SERVERS | 192.168.210.0/24 | 192.168.210.254 | .252 | .253 | `MR-SW-SRV` |

Server `MR-SRV` = **192.168.210.1**. Switch management IPs (VLAN 180): DIST1 .241, MR-SW-DIST2 .242, access switches .243–.246 (in the order above).


### 2.3 WAN links (between routers)

| Link | Network | Addresses |
|---|---|---|
| `TLV-R-MAIN s0/0/0` ↔ `TLV-R-EDGE s0/0/0` | 200.1.0.0/24 | MAIN 200.1.0.1, EDGE 200.1.0.2 |
| `TLV-R-BKP s0/0/0` ↔ `TLV-R-EDGE s0/0/1` | 200.2.0.0/24 | BKP 200.2.0.1, EDGE 200.2.0.2 |
| `YOK-R-MAIN s0/0/0` ↔ `YOK-R-EDGE s0/0/0` | 200.5.0.0/24 | MAIN 200.5.0.1, EDGE 200.5.0.2 |
| `YOK-R-BKP s0/0/0` ↔ `YOK-R-EDGE s0/0/1` | 200.6.0.0/24 | BKP 200.6.0.1, EDGE 200.6.0.2 |
| `MR-R-MAIN s0/0/0` ↔ `MR-R-EDGE s0/0/0` | 200.8.0.0/24 | MAIN 200.8.0.1, EDGE 200.8.0.2 |
| `MR-R-BKP s0/0/0` ↔ `MR-R-EDGE s0/0/1` | 200.9.0.0/24 | BKP 200.9.0.1, EDGE 200.9.0.2 |
| `TLV-R-EDGE s0/1/0` ↔ `ISP s0/0/0` | 200.3.0.0/24 | EDGE 200.3.0.1, ISP 200.3.0.2 |
| `YOK-R-EDGE s0/1/0` ↔ `ISP s0/0/1` | 200.4.0.0/24 | EDGE 200.4.0.1, ISP 200.4.0.2 |
| `MR-R-EDGE s0/1/0` ↔ `ISP s0/1/0` | 200.7.0.0/24 | EDGE 200.7.0.1, ISP 200.7.0.2 |
| `ISP g0/0` ↔ `INTERNET-SRV` | 8.8.8.0/24 | ISP 8.8.8.1, server 8.8.8.8 |
| `ISP g0/1` ↔ `YOK-ASA g1/1` (outside) | 200.0.0.0/24 | ISP 200.0.0.1, ASA 200.0.0.2 (static NAT web = 200.0.0.10) |
| `YOK-ASA g1/2` (inside) ↔ `YOK-R-MAIN g0/1` | 10.10.10.0/24 | ASA 10.10.10.1, MAIN 10.10.10.2 |

### 2.4 Routing / BGP numbers

| Branch | Inside the branch | BGP AS of the EDGE router |
|---|---|---|
| Tel Aviv | OSPF process 1, **area 0** | **100** |
| Yokneam | EIGRP **20** | **200** |
| Mitzpe Ramon | OSPF process 1, **area 1** | **300** |
| ISP | – | **400** |

### 2.5 Passwords (use exactly these)

| What | Value |
|---|---|
| enable secret (all devices) | `spacexEN1` |
| console password (switches, EDGE, ISP) | `spacexCON1` |
| local user (all routers/switches) | `admin` / `spacexADM1` |
| VTP password | `spacexVTP` |
| RADIUS key (routers ↔ server) | `spacexRAD` |
| RADIUS user on the servers (for SSH) | `netadmin` / `spacexAAA1` |
| NTP key (number 1) | `spacexNTP` |
| mail users password | `spacexMAIL1` |

> In a real company you would never write passwords in a README. Here it's a lab, and the examiner needs them.

---

## 3. Step A: place the 60 devices, one by one

### A0. Create the file

1. Open **Cisco Packet Tracer**. If it asks you to log in, use your Netacad account (or *Guest*).
2. You see the empty white **workspace**:

   ![Empty workspace](images/01-empty-workspace.png)

3. Press `Ctrl + S`. In the **Save File** window choose your Documents folder, type `SpaceX-Amir` as the file name, click `Save`.

   ![Save](images/30-save-dialog.png)

### A1. Learn the moves once (with pictures)

**How to put a router 1941 on the screen:** bottom-left palette → **[1] Network Devices** (top row, first icon) → **[2] Routers** (bottom row, first icon) → **[3] 1941** → click once in the white area.

![Routers palette](images/02-routers-palette-1941.png)

![Router placed](images/03-router-placed.png)

**How to add the serial card HWIC-2T** (routers have no serial ports until you add this card):

1. Click the router → the **Physical** tab opens.
2. **[1]** Click the small **power switch** → the router turns **OFF** (the green light goes off). *Why? You can't insert a card into a running router, just like a real one.*
3. **[2]** In the **MODULES** list find `HWIC-2T`.
4. **Drag** `HWIC-2T` onto the **RIGHT empty slot [3]** (the one next to the network ports). This is **slot 0** → ports `Serial0/0/0` and `Serial0/0/1`.
5. If the guide says **2 cards**: drag a second `HWIC-2T` onto the **LEFT empty slot [4]** (slot 1 → ports `Serial0/1/0` and `Serial0/1/1`).
6. Click the power switch again → **ON**. Wait ~30 seconds while it boots.

![Physical tab](images/04-physical-tab-hwic2t.png)

A card in the **left** slot looks like this (slot 1):

![Card in slot 1](images/05-hwic2t-installed.png)

A router with the card in the **right** slot (slot 0), which is what MAIN and BKP need:

![Card in slot 0](images/16-router-slots-built.png)

> ⚠️ **Check the slot!** Click the **Config** tab: under INTERFACE you must see `Serial0/0/0`. If you see only `Serial0/1/0`, the card is in the wrong slot: power off, drag the card back to the MODULES list, put it in the right slot.

**How to rename a device:** click it → **Config** tab → **Display Name** → delete the old name → type the new name → `Enter` → close the window.

![Config tab](images/07-config-tab.png)

**Where are the other devices?**

| Device | Palette path |
|---|---|
| Switch 2960 | Network Devices → **Switches** (2nd icon, bottom row) → `2960` |
| Multilayer switch 3560 | Network Devices → Switches → `3560 24PS` |
| ASA 5506-X | Network Devices → **Security** (red icon, bottom row) → `5506` |
| PC | **End Devices** (2nd icon, top row) → `PC` |
| Server | End Devices → `Server` |

![Switches](images/11-switches-palette.png)

![Security](images/12-security-palette.png)

![End devices](images/13-end-devices-palette.png)

### A2. Now place every device

Arrange them like the picture at the top: **ISP at the top center, Tel Aviv on the left, Yokneam in the middle, Mitzpe Ramon on the right**; inside each branch from top to bottom: EDGE → MAIN, BKP → DIST1, DIST2 → 4 department switches → PCs/server.

This is how one branch should look when you finish it (Tel Aviv):

![Tel Aviv branch](images/21-branch-closeup-tlv.png)

> 💡 **Faster PCs:** after the first PC, click it, `Ctrl + C`, then `Ctrl + V` → a copy appears. Rename it.


#### ISP and internet

1. **`ISP`**: Network Devices → Routers → `1941` → click the workspace (top center) → open it → **Physical**: power OFF → drag `HWIC-2T` to the **RIGHT** slot **and** another `HWIC-2T` to the **LEFT** slot → power ON → **Config** → Display Name `ISP`.
2. **`INTERNET-SRV`**: End Devices → `Server` → click the workspace (top, right of the ISP) → **Config** → Display Name `INTERNET-SRV`.

#### Tel Aviv

3. **`TLV-R-EDGE`**: Network Devices → Routers → `1941` → click the workspace (Tel Aviv, top of the branch) → open it → **Physical**: power OFF → drag `HWIC-2T` to the **RIGHT** slot **and** another `HWIC-2T` to the **LEFT** slot → power ON → **Config** → Display Name `TLV-R-EDGE`.
4. **`TLV-R-MAIN`**: Network Devices → Routers → `1941` → click the workspace (Tel Aviv, under the EDGE on the left) → open it → **Physical**: power OFF → drag `HWIC-2T` to the **RIGHT** slot → power ON → **Config** → Display Name `TLV-R-MAIN`.
5. **`TLV-R-BKP`**: Network Devices → Routers → `1941` → click the workspace (Tel Aviv, under the EDGE on the right) → open it → **Physical**: power OFF → drag `HWIC-2T` to the **RIGHT** slot → power ON → **Config** → Display Name `TLV-R-BKP`.
6. **`TLV-SW-DIST1`**: Network Devices → Switches → `2960` → click the workspace (Tel Aviv, under MAIN) → **Config** → Display Name `TLV-SW-DIST1`.
7. **`TLV-SW-DIST2`**: Network Devices → Switches → `2960` → click the workspace (Tel Aviv, under BKP) → **Config** → Display Name `TLV-SW-DIST2`.
8. **`TLV-SW-MGMT`**: Network Devices → Switches → `2960` → click the workspace (Tel Aviv, row of department switches (1 of 4 from the left)) → **Config** → Display Name `TLV-SW-MGMT`.
9. **`TLV-SW-SALES`**: Network Devices → Switches → `2960` → click the workspace (Tel Aviv, row of department switches (2 of 4 from the left)) → **Config** → Display Name `TLV-SW-SALES`.
10. **`TLV-SW-CS`**: Network Devices → Switches → `2960` → click the workspace (Tel Aviv, row of department switches (3 of 4 from the left)) → **Config** → Display Name `TLV-SW-CS`.
11. **`TLV-SW-SRV`**: Network Devices → Switches → `2960` → click the workspace (Tel Aviv, row of department switches (4 of 4 from the left)) → **Config** → Display Name `TLV-SW-SRV`.
12. **`TLV-PC1`**: End Devices → `PC` → click the workspace (Tel Aviv, under TLV-SW-MGMT) → **Config** → Display Name `TLV-PC1`.
13. **`TLV-PC2`**: End Devices → `PC` → click the workspace (Tel Aviv, under TLV-SW-MGMT) → **Config** → Display Name `TLV-PC2`.
14. **`TLV-PC3`**: End Devices → `PC` → click the workspace (Tel Aviv, under TLV-SW-MGMT) → **Config** → Display Name `TLV-PC3`.
15. **`TLV-PC4`**: End Devices → `PC` → click the workspace (Tel Aviv, under TLV-SW-SALES) → **Config** → Display Name `TLV-PC4`.
16. **`TLV-PC5`**: End Devices → `PC` → click the workspace (Tel Aviv, under TLV-SW-SALES) → **Config** → Display Name `TLV-PC5`.
17. **`TLV-PC6`**: End Devices → `PC` → click the workspace (Tel Aviv, under TLV-SW-SALES) → **Config** → Display Name `TLV-PC6`.
18. **`TLV-PC7`**: End Devices → `PC` → click the workspace (Tel Aviv, under TLV-SW-CS) → **Config** → Display Name `TLV-PC7`.
19. **`TLV-PC8`**: End Devices → `PC` → click the workspace (Tel Aviv, under TLV-SW-CS) → **Config** → Display Name `TLV-PC8`.
20. **`TLV-PC9`**: End Devices → `PC` → click the workspace (Tel Aviv, under TLV-SW-CS) → **Config** → Display Name `TLV-PC9`.
21. **`TLV-SRV`**: End Devices → `Server` → click the workspace (Tel Aviv, under TLV-SW-SRV) → **Config** → Display Name `TLV-SRV`.

#### Yokneam

22. **`YOK-R-EDGE`**: Network Devices → Routers → `1941` → click the workspace (Yokneam, top of the branch) → open it → **Physical**: power OFF → drag `HWIC-2T` to the **RIGHT** slot **and** another `HWIC-2T` to the **LEFT** slot → power ON → **Config** → Display Name `YOK-R-EDGE`.
23. **`YOK-R-MAIN`**: Network Devices → Routers → `1941` → click the workspace (Yokneam, under the EDGE on the left) → open it → **Physical**: power OFF → drag `HWIC-2T` to the **RIGHT** slot → power ON → **Config** → Display Name `YOK-R-MAIN`.
24. **`YOK-R-BKP`**: Network Devices → Routers → `1941` → click the workspace (Yokneam, under the EDGE on the right) → open it → **Physical**: power OFF → drag `HWIC-2T` to the **RIGHT** slot → power ON → **Config** → Display Name `YOK-R-BKP`.
25. **`YOK-SW-DIST1`**: Network Devices → Switches → `2960` → click the workspace (Yokneam, under MAIN) → **Config** → Display Name `YOK-SW-DIST1`.
26. **`YOK-MLS-CORE`**: Network Devices → Switches → `3560 24PS` → click the workspace (Yokneam, under BKP) → **Config** → Display Name `YOK-MLS-CORE`.
27. **`YOK-SW-MGMT`**: Network Devices → Switches → `2960` → click the workspace (Yokneam, row of department switches (1 of 4 from the left)) → **Config** → Display Name `YOK-SW-MGMT`.
28. **`YOK-SW-SOFT`**: Network Devices → Switches → `2960` → click the workspace (Yokneam, row of department switches (2 of 4 from the left)) → **Config** → Display Name `YOK-SW-SOFT`.
29. **`YOK-SW-AVIO`**: Network Devices → Switches → `2960` → click the workspace (Yokneam, row of department switches (3 of 4 from the left)) → **Config** → Display Name `YOK-SW-AVIO`.
30. **`YOK-SW-SRV`**: Network Devices → Switches → `2960` → click the workspace (Yokneam, row of department switches (4 of 4 from the left)) → **Config** → Display Name `YOK-SW-SRV`.
31. **`YOK-PC1`**: End Devices → `PC` → click the workspace (Yokneam, under YOK-SW-MGMT) → **Config** → Display Name `YOK-PC1`.
32. **`YOK-PC2`**: End Devices → `PC` → click the workspace (Yokneam, under YOK-SW-MGMT) → **Config** → Display Name `YOK-PC2`.
33. **`YOK-PC3`**: End Devices → `PC` → click the workspace (Yokneam, under YOK-SW-MGMT) → **Config** → Display Name `YOK-PC3`.
34. **`YOK-PC4`**: End Devices → `PC` → click the workspace (Yokneam, under YOK-SW-SOFT) → **Config** → Display Name `YOK-PC4`.
35. **`YOK-PC5`**: End Devices → `PC` → click the workspace (Yokneam, under YOK-SW-SOFT) → **Config** → Display Name `YOK-PC5`.
36. **`YOK-PC6`**: End Devices → `PC` → click the workspace (Yokneam, under YOK-SW-SOFT) → **Config** → Display Name `YOK-PC6`.
37. **`YOK-PC7`**: End Devices → `PC` → click the workspace (Yokneam, under YOK-SW-AVIO) → **Config** → Display Name `YOK-PC7`.
38. **`YOK-PC8`**: End Devices → `PC` → click the workspace (Yokneam, under YOK-SW-AVIO) → **Config** → Display Name `YOK-PC8`.
39. **`YOK-PC9`**: End Devices → `PC` → click the workspace (Yokneam, under YOK-SW-AVIO) → **Config** → Display Name `YOK-PC9`.
40. **`YOK-SRV`**: End Devices → `Server` → click the workspace (Yokneam, under YOK-SW-SRV) → **Config** → Display Name `YOK-SRV`.
41. **`YOK-ASA`**: Network Devices → Security → `5506` → click the workspace (Yokneam, left of YOK-R-EDGE, between the ISP and YOK-R-MAIN) → **Config** → Display Name `YOK-ASA`.

#### Mitzpe Ramon

42. **`MR-R-EDGE`**: Network Devices → Routers → `1941` → click the workspace (Mitzpe Ramon, top of the branch) → open it → **Physical**: power OFF → drag `HWIC-2T` to the **RIGHT** slot **and** another `HWIC-2T` to the **LEFT** slot → power ON → **Config** → Display Name `MR-R-EDGE`.
43. **`MR-R-MAIN`**: Network Devices → Routers → `1941` → click the workspace (Mitzpe Ramon, under the EDGE on the left) → open it → **Physical**: power OFF → drag `HWIC-2T` to the **RIGHT** slot → power ON → **Config** → Display Name `MR-R-MAIN`.
44. **`MR-R-BKP`**: Network Devices → Routers → `1941` → click the workspace (Mitzpe Ramon, under the EDGE on the right) → open it → **Physical**: power OFF → drag `HWIC-2T` to the **RIGHT** slot → power ON → **Config** → Display Name `MR-R-BKP`.
45. **`MR-SW-DIST1`**: Network Devices → Switches → `2960` → click the workspace (Mitzpe Ramon, under MAIN) → **Config** → Display Name `MR-SW-DIST1`.
46. **`MR-SW-DIST2`**: Network Devices → Switches → `2960` → click the workspace (Mitzpe Ramon, under BKP) → **Config** → Display Name `MR-SW-DIST2`.
47. **`MR-SW-MGMT`**: Network Devices → Switches → `2960` → click the workspace (Mitzpe Ramon, row of department switches (1 of 4 from the left)) → **Config** → Display Name `MR-SW-MGMT`.
48. **`MR-SW-GROUND`**: Network Devices → Switches → `2960` → click the workspace (Mitzpe Ramon, row of department switches (2 of 4 from the left)) → **Config** → Display Name `MR-SW-GROUND`.
49. **`MR-SW-SAT`**: Network Devices → Switches → `2960` → click the workspace (Mitzpe Ramon, row of department switches (3 of 4 from the left)) → **Config** → Display Name `MR-SW-SAT`.
50. **`MR-SW-SRV`**: Network Devices → Switches → `2960` → click the workspace (Mitzpe Ramon, row of department switches (4 of 4 from the left)) → **Config** → Display Name `MR-SW-SRV`.
51. **`MR-PC1`**: End Devices → `PC` → click the workspace (Mitzpe Ramon, under MR-SW-MGMT) → **Config** → Display Name `MR-PC1`.
52. **`MR-PC2`**: End Devices → `PC` → click the workspace (Mitzpe Ramon, under MR-SW-MGMT) → **Config** → Display Name `MR-PC2`.
53. **`MR-PC3`**: End Devices → `PC` → click the workspace (Mitzpe Ramon, under MR-SW-MGMT) → **Config** → Display Name `MR-PC3`.
54. **`MR-PC4`**: End Devices → `PC` → click the workspace (Mitzpe Ramon, under MR-SW-GROUND) → **Config** → Display Name `MR-PC4`.
55. **`MR-PC5`**: End Devices → `PC` → click the workspace (Mitzpe Ramon, under MR-SW-GROUND) → **Config** → Display Name `MR-PC5`.
56. **`MR-PC6`**: End Devices → `PC` → click the workspace (Mitzpe Ramon, under MR-SW-GROUND) → **Config** → Display Name `MR-PC6`.
57. **`MR-PC7`**: End Devices → `PC` → click the workspace (Mitzpe Ramon, under MR-SW-SAT) → **Config** → Display Name `MR-PC7`.
58. **`MR-PC8`**: End Devices → `PC` → click the workspace (Mitzpe Ramon, under MR-SW-SAT) → **Config** → Display Name `MR-PC8`.
59. **`MR-PC9`**: End Devices → `PC` → click the workspace (Mitzpe Ramon, under MR-SW-SAT) → **Config** → Display Name `MR-PC9`.
60. **`MR-SRV`**: End Devices → `Server` → click the workspace (Mitzpe Ramon, under MR-SW-SRV) → **Config** → Display Name `MR-SRV`.

✅ **Check A:** count your devices: 10 routers, 1 ASA, 17 switches 2960, 1 switch 3560, 4 servers, 27 PCs = **60**. Every name is correct. `Ctrl + S`.

---

## 4. Step B: connect the 75 cables, one by one

### B0. Which cable and why

| Connection | Cable | Why |
|---|---|---|
| PC/Server ↔ switch, router ↔ switch | **Copper Straight-Through** (black, straight line) | different kinds of devices: the wires go straight through |
| switch ↔ switch, router ↔ ASA, router ↔ server | **Copper Cross-Over** (black, dashed) | same kind of devices: send/receive wires must be crossed |
| router ↔ router over the WAN | **Serial DCE** (red, with a clock) | serial WAN links; the DCE end gives the clock |

### B1. How to connect one cable

1. Click **[1] Connections** (orange lightning, bottom-left).
2. Click the cable type: **[2]** Copper Straight-Through, **[3]** Copper Cross-Over, **[4]** Serial DCE.

   ![Connections](images/14-connections-palette.png)

3. Click the **first device** → a list of its ports opens → click the port written in the step.

   ![Ports](images/15-cable-port-menu.png)

4. Click the **second device** → click its port. Done. (Choose the cable again for the next cable.)

**Why are the dots orange / red / green?**

* **orange** = the port is starting (Spanning Tree is checking for loops). After ~30 s most become **green**.
* An orange dot that **stays orange** on a department switch uplink = STP **blocked** it to stop a loop. That's correct!
* **red** on a serial cable = the router port is still off. It becomes green after you configure `no shutdown` in Step D.
* **red** on a router Ethernet port = same reason (router ports are off until `no shutdown`).

> 💡 Turn on port names: `Options` → `Preferences` → tick **Always Show Port Labels in Logical Workspace**.

### Cables: Tel Aviv

1. **Copper Cross-Over**: click `TLV-SW-MGMT` → port `GigabitEthernet0/1` → click `TLV-SW-DIST1` → port `FastEthernet0/1`.  
   *Why: switch ↔ switch = cross-over (department switch uplink to TLV-SW-DIST1).*
2. **Copper Cross-Over**: click `TLV-SW-MGMT` → port `GigabitEthernet0/2` → click `TLV-SW-DIST2` → port `FastEthernet0/1`.  
   *Why: switch ↔ switch = cross-over (department switch uplink to TLV-SW-DIST2).*
3. **Copper Straight-Through**: click `TLV-SW-MGMT` → port `FastEthernet0/1` → click `TLV-PC1` → port `FastEthernet0`.  
   *Why: end device ↔ switch = straight-through.*
4. **Copper Straight-Through**: click `TLV-SW-MGMT` → port `FastEthernet0/2` → click `TLV-PC2` → port `FastEthernet0`.  
   *Why: end device ↔ switch = straight-through.*
5. **Copper Straight-Through**: click `TLV-SW-MGMT` → port `FastEthernet0/3` → click `TLV-PC3` → port `FastEthernet0`.  
   *Why: end device ↔ switch = straight-through.*
6. **Copper Cross-Over**: click `TLV-SW-SALES` → port `GigabitEthernet0/1` → click `TLV-SW-DIST1` → port `FastEthernet0/2`.  
   *Why: switch ↔ switch = cross-over (department switch uplink to TLV-SW-DIST1).*
7. **Copper Cross-Over**: click `TLV-SW-SALES` → port `GigabitEthernet0/2` → click `TLV-SW-DIST2` → port `FastEthernet0/2`.  
   *Why: switch ↔ switch = cross-over (department switch uplink to TLV-SW-DIST2).*
8. **Copper Straight-Through**: click `TLV-SW-SALES` → port `FastEthernet0/1` → click `TLV-PC4` → port `FastEthernet0`.  
   *Why: end device ↔ switch = straight-through.*
9. **Copper Straight-Through**: click `TLV-SW-SALES` → port `FastEthernet0/2` → click `TLV-PC5` → port `FastEthernet0`.  
   *Why: end device ↔ switch = straight-through.*
10. **Copper Straight-Through**: click `TLV-SW-SALES` → port `FastEthernet0/3` → click `TLV-PC6` → port `FastEthernet0`.  
   *Why: end device ↔ switch = straight-through.*
11. **Copper Cross-Over**: click `TLV-SW-CS` → port `GigabitEthernet0/1` → click `TLV-SW-DIST1` → port `FastEthernet0/3`.  
   *Why: switch ↔ switch = cross-over (department switch uplink to TLV-SW-DIST1).*
12. **Copper Cross-Over**: click `TLV-SW-CS` → port `GigabitEthernet0/2` → click `TLV-SW-DIST2` → port `FastEthernet0/3`.  
   *Why: switch ↔ switch = cross-over (department switch uplink to TLV-SW-DIST2).*
13. **Copper Straight-Through**: click `TLV-SW-CS` → port `FastEthernet0/1` → click `TLV-PC7` → port `FastEthernet0`.  
   *Why: end device ↔ switch = straight-through.*
14. **Copper Straight-Through**: click `TLV-SW-CS` → port `FastEthernet0/2` → click `TLV-PC8` → port `FastEthernet0`.  
   *Why: end device ↔ switch = straight-through.*
15. **Copper Straight-Through**: click `TLV-SW-CS` → port `FastEthernet0/3` → click `TLV-PC9` → port `FastEthernet0`.  
   *Why: end device ↔ switch = straight-through.*
16. **Copper Cross-Over**: click `TLV-SW-SRV` → port `GigabitEthernet0/1` → click `TLV-SW-DIST1` → port `FastEthernet0/4`.  
   *Why: switch ↔ switch = cross-over (department switch uplink to TLV-SW-DIST1).*
17. **Copper Cross-Over**: click `TLV-SW-SRV` → port `GigabitEthernet0/2` → click `TLV-SW-DIST2` → port `FastEthernet0/4`.  
   *Why: switch ↔ switch = cross-over (department switch uplink to TLV-SW-DIST2).*
18. **Copper Straight-Through**: click `TLV-SW-SRV` → port `FastEthernet0/1` → click `TLV-SRV` → port `FastEthernet0`.  
   *Why: end device ↔ switch = straight-through.*
19. **Copper Cross-Over**: click `TLV-SW-DIST1` → port `FastEthernet0/24` → click `TLV-SW-DIST2` → port `FastEthernet0/24`.  
   *Why: switch ↔ switch = cross-over (link between the two distribution switches).*
20. **Copper Straight-Through**: click `TLV-SW-DIST1` → port `GigabitEthernet0/1` → click `TLV-R-MAIN` → port `GigabitEthernet0/0`.  
   *Why: router ↔ switch = straight-through (the router's port that carries all VLANs).*
21. **Copper Straight-Through**: click `TLV-SW-DIST2` → port `GigabitEthernet0/1` → click `TLV-R-BKP` → port `GigabitEthernet0/0`.  
   *Why: router ↔ switch = straight-through (the router's port that carries all VLANs).*
22. **Serial DCE**: click `TLV-R-EDGE` → port `Serial0/0/0` → click `TLV-R-MAIN` → port `Serial0/0/0`.  
   *Why: WAN serial link; the first device gets the DCE end (clock).*
23. **Serial DCE**: click `TLV-R-EDGE` → port `Serial0/0/1` → click `TLV-R-BKP` → port `Serial0/0/0`.  
   *Why: WAN serial link; the first device gets the DCE end (clock).*

### Cables: Yokneam

24. **Copper Cross-Over**: click `YOK-SW-MGMT` → port `GigabitEthernet0/1` → click `YOK-SW-DIST1` → port `FastEthernet0/1`.  
   *Why: switch ↔ switch = cross-over (department switch uplink to YOK-SW-DIST1).*
25. **Copper Cross-Over**: click `YOK-SW-MGMT` → port `GigabitEthernet0/2` → click `YOK-MLS-CORE` → port `FastEthernet0/1`.  
   *Why: switch ↔ switch = cross-over (department switch uplink to YOK-MLS-CORE).*
26. **Copper Straight-Through**: click `YOK-SW-MGMT` → port `FastEthernet0/1` → click `YOK-PC1` → port `FastEthernet0`.  
   *Why: end device ↔ switch = straight-through.*
27. **Copper Straight-Through**: click `YOK-SW-MGMT` → port `FastEthernet0/2` → click `YOK-PC2` → port `FastEthernet0`.  
   *Why: end device ↔ switch = straight-through.*
28. **Copper Straight-Through**: click `YOK-SW-MGMT` → port `FastEthernet0/3` → click `YOK-PC3` → port `FastEthernet0`.  
   *Why: end device ↔ switch = straight-through.*
29. **Copper Cross-Over**: click `YOK-SW-SOFT` → port `GigabitEthernet0/1` → click `YOK-SW-DIST1` → port `FastEthernet0/2`.  
   *Why: switch ↔ switch = cross-over (department switch uplink to YOK-SW-DIST1).*
30. **Copper Cross-Over**: click `YOK-SW-SOFT` → port `GigabitEthernet0/2` → click `YOK-MLS-CORE` → port `FastEthernet0/2`.  
   *Why: switch ↔ switch = cross-over (department switch uplink to YOK-MLS-CORE).*
31. **Copper Straight-Through**: click `YOK-SW-SOFT` → port `FastEthernet0/1` → click `YOK-PC4` → port `FastEthernet0`.  
   *Why: end device ↔ switch = straight-through.*
32. **Copper Straight-Through**: click `YOK-SW-SOFT` → port `FastEthernet0/2` → click `YOK-PC5` → port `FastEthernet0`.  
   *Why: end device ↔ switch = straight-through.*
33. **Copper Straight-Through**: click `YOK-SW-SOFT` → port `FastEthernet0/3` → click `YOK-PC6` → port `FastEthernet0`.  
   *Why: end device ↔ switch = straight-through.*
34. **Copper Cross-Over**: click `YOK-SW-AVIO` → port `GigabitEthernet0/1` → click `YOK-SW-DIST1` → port `FastEthernet0/3`.  
   *Why: switch ↔ switch = cross-over (department switch uplink to YOK-SW-DIST1).*
35. **Copper Cross-Over**: click `YOK-SW-AVIO` → port `GigabitEthernet0/2` → click `YOK-MLS-CORE` → port `FastEthernet0/3`.  
   *Why: switch ↔ switch = cross-over (department switch uplink to YOK-MLS-CORE).*
36. **Copper Straight-Through**: click `YOK-SW-AVIO` → port `FastEthernet0/1` → click `YOK-PC7` → port `FastEthernet0`.  
   *Why: end device ↔ switch = straight-through.*
37. **Copper Straight-Through**: click `YOK-SW-AVIO` → port `FastEthernet0/2` → click `YOK-PC8` → port `FastEthernet0`.  
   *Why: end device ↔ switch = straight-through.*
38. **Copper Straight-Through**: click `YOK-SW-AVIO` → port `FastEthernet0/3` → click `YOK-PC9` → port `FastEthernet0`.  
   *Why: end device ↔ switch = straight-through.*
39. **Copper Cross-Over**: click `YOK-SW-SRV` → port `GigabitEthernet0/1` → click `YOK-SW-DIST1` → port `FastEthernet0/4`.  
   *Why: switch ↔ switch = cross-over (department switch uplink to YOK-SW-DIST1).*
40. **Copper Cross-Over**: click `YOK-SW-SRV` → port `GigabitEthernet0/2` → click `YOK-MLS-CORE` → port `FastEthernet0/4`.  
   *Why: switch ↔ switch = cross-over (department switch uplink to YOK-MLS-CORE).*
41. **Copper Straight-Through**: click `YOK-SW-SRV` → port `FastEthernet0/1` → click `YOK-SRV` → port `FastEthernet0`.  
   *Why: end device ↔ switch = straight-through.*
42. **Copper Cross-Over**: click `YOK-SW-DIST1` → port `FastEthernet0/24` → click `YOK-MLS-CORE` → port `FastEthernet0/24`.  
   *Why: switch ↔ switch = cross-over (link between the two distribution switches).*
43. **Copper Straight-Through**: click `YOK-SW-DIST1` → port `GigabitEthernet0/1` → click `YOK-R-MAIN` → port `GigabitEthernet0/0`.  
   *Why: router ↔ switch = straight-through (the router's port that carries all VLANs).*
44. **Copper Straight-Through**: click `YOK-MLS-CORE` → port `GigabitEthernet0/1` → click `YOK-R-BKP` → port `GigabitEthernet0/0`.  
   *Why: router ↔ switch = straight-through (the router's port that carries all VLANs).*
45. **Serial DCE**: click `YOK-R-EDGE` → port `Serial0/0/0` → click `YOK-R-MAIN` → port `Serial0/0/0`.  
   *Why: WAN serial link; the first device gets the DCE end (clock).*
46. **Serial DCE**: click `YOK-R-EDGE` → port `Serial0/0/1` → click `YOK-R-BKP` → port `Serial0/0/0`.  
   *Why: WAN serial link; the first device gets the DCE end (clock).*

### Cables: Mitzpe Ramon

47. **Copper Cross-Over**: click `MR-SW-MGMT` → port `GigabitEthernet0/1` → click `MR-SW-DIST1` → port `FastEthernet0/1`.  
   *Why: switch ↔ switch = cross-over (department switch uplink to MR-SW-DIST1).*
48. **Copper Cross-Over**: click `MR-SW-MGMT` → port `GigabitEthernet0/2` → click `MR-SW-DIST2` → port `FastEthernet0/1`.  
   *Why: switch ↔ switch = cross-over (department switch uplink to MR-SW-DIST2).*
49. **Copper Straight-Through**: click `MR-SW-MGMT` → port `FastEthernet0/1` → click `MR-PC1` → port `FastEthernet0`.  
   *Why: end device ↔ switch = straight-through.*
50. **Copper Straight-Through**: click `MR-SW-MGMT` → port `FastEthernet0/2` → click `MR-PC2` → port `FastEthernet0`.  
   *Why: end device ↔ switch = straight-through.*
51. **Copper Straight-Through**: click `MR-SW-MGMT` → port `FastEthernet0/3` → click `MR-PC3` → port `FastEthernet0`.  
   *Why: end device ↔ switch = straight-through.*
52. **Copper Cross-Over**: click `MR-SW-GROUND` → port `GigabitEthernet0/1` → click `MR-SW-DIST1` → port `FastEthernet0/2`.  
   *Why: switch ↔ switch = cross-over (department switch uplink to MR-SW-DIST1).*
53. **Copper Cross-Over**: click `MR-SW-GROUND` → port `GigabitEthernet0/2` → click `MR-SW-DIST2` → port `FastEthernet0/2`.  
   *Why: switch ↔ switch = cross-over (department switch uplink to MR-SW-DIST2).*
54. **Copper Straight-Through**: click `MR-SW-GROUND` → port `FastEthernet0/1` → click `MR-PC4` → port `FastEthernet0`.  
   *Why: end device ↔ switch = straight-through.*
55. **Copper Straight-Through**: click `MR-SW-GROUND` → port `FastEthernet0/2` → click `MR-PC5` → port `FastEthernet0`.  
   *Why: end device ↔ switch = straight-through.*
56. **Copper Straight-Through**: click `MR-SW-GROUND` → port `FastEthernet0/3` → click `MR-PC6` → port `FastEthernet0`.  
   *Why: end device ↔ switch = straight-through.*
57. **Copper Cross-Over**: click `MR-SW-SAT` → port `GigabitEthernet0/1` → click `MR-SW-DIST1` → port `FastEthernet0/3`.  
   *Why: switch ↔ switch = cross-over (department switch uplink to MR-SW-DIST1).*
58. **Copper Cross-Over**: click `MR-SW-SAT` → port `GigabitEthernet0/2` → click `MR-SW-DIST2` → port `FastEthernet0/3`.  
   *Why: switch ↔ switch = cross-over (department switch uplink to MR-SW-DIST2).*
59. **Copper Straight-Through**: click `MR-SW-SAT` → port `FastEthernet0/1` → click `MR-PC7` → port `FastEthernet0`.  
   *Why: end device ↔ switch = straight-through.*
60. **Copper Straight-Through**: click `MR-SW-SAT` → port `FastEthernet0/2` → click `MR-PC8` → port `FastEthernet0`.  
   *Why: end device ↔ switch = straight-through.*
61. **Copper Straight-Through**: click `MR-SW-SAT` → port `FastEthernet0/3` → click `MR-PC9` → port `FastEthernet0`.  
   *Why: end device ↔ switch = straight-through.*
62. **Copper Cross-Over**: click `MR-SW-SRV` → port `GigabitEthernet0/1` → click `MR-SW-DIST1` → port `FastEthernet0/4`.  
   *Why: switch ↔ switch = cross-over (department switch uplink to MR-SW-DIST1).*
63. **Copper Cross-Over**: click `MR-SW-SRV` → port `GigabitEthernet0/2` → click `MR-SW-DIST2` → port `FastEthernet0/4`.  
   *Why: switch ↔ switch = cross-over (department switch uplink to MR-SW-DIST2).*
64. **Copper Straight-Through**: click `MR-SW-SRV` → port `FastEthernet0/1` → click `MR-SRV` → port `FastEthernet0`.  
   *Why: end device ↔ switch = straight-through.*
65. **Copper Cross-Over**: click `MR-SW-DIST1` → port `FastEthernet0/24` → click `MR-SW-DIST2` → port `FastEthernet0/24`.  
   *Why: switch ↔ switch = cross-over (link between the two distribution switches).*
66. **Copper Straight-Through**: click `MR-SW-DIST1` → port `GigabitEthernet0/1` → click `MR-R-MAIN` → port `GigabitEthernet0/0`.  
   *Why: router ↔ switch = straight-through (the router's port that carries all VLANs).*
67. **Copper Straight-Through**: click `MR-SW-DIST2` → port `GigabitEthernet0/1` → click `MR-R-BKP` → port `GigabitEthernet0/0`.  
   *Why: router ↔ switch = straight-through (the router's port that carries all VLANs).*
68. **Serial DCE**: click `MR-R-EDGE` → port `Serial0/0/0` → click `MR-R-MAIN` → port `Serial0/0/0`.  
   *Why: WAN serial link; the first device gets the DCE end (clock).*
69. **Serial DCE**: click `MR-R-EDGE` → port `Serial0/0/1` → click `MR-R-BKP` → port `Serial0/0/0`.  
   *Why: WAN serial link; the first device gets the DCE end (clock).*

### Cables: ISP, internet and ASA

70. **Serial DCE**: click `ISP` → port `Serial0/0/0` → click `TLV-R-EDGE` → port `Serial0/1/0`.  
   *Why: WAN serial link; the first device gets the DCE end (clock).*
71. **Serial DCE**: click `ISP` → port `Serial0/0/1` → click `YOK-R-EDGE` → port `Serial0/1/0`.  
   *Why: WAN serial link; the first device gets the DCE end (clock).*
72. **Serial DCE**: click `ISP` → port `Serial0/1/0` → click `MR-R-EDGE` → port `Serial0/1/0`.  
   *Why: WAN serial link; the first device gets the DCE end (clock).*
73. **Copper Cross-Over**: click `ISP` → port `GigabitEthernet0/0` → click `INTERNET-SRV` → port `FastEthernet0`.  
   *Why: router ↔ server = cross-over.*
74. **Copper Cross-Over**: click `ISP` → port `GigabitEthernet0/1` → click `YOK-ASA` → port `GigabitEthernet1/1`.  
   *Why: router ↔ ASA = cross-over.*
75. **Copper Cross-Over**: click `YOK-ASA` → port `GigabitEthernet1/2` → click `YOK-R-MAIN` → port `GigabitEthernet0/1`.  
   *Why: router ↔ ASA = cross-over.*

✅ **Check B:** 75 cables. Hover the mouse over a switch: every port in the list matches the steps. `Ctrl + S`.

---

## 5. Step C: how to type commands (CLI basics)

Click a router or switch → **CLI** tab. The first time you see:

![Initial dialog](images/08-cli-initial-dialog.png)

Type `no` and press `Enter`, then press `Enter` again. You get the prompt `Router>`.

### The modes (very important!)

| Prompt | Mode | How to get there | What you can do |
|---|---|---|---|
| `Router>` | user mode | start | almost nothing |
| `Router#` | privileged ("enable") mode | type `enable` | `show` commands, save |
| `Router(config)#` | global configuration | type `configure terminal` | change settings |
| `Router(config-if)#` | interface configuration | type `interface g0/0` | settings of one port |
| any `(config…)` | back one level | `exit` | |
| any | back to `#` | `end` | |

![Typing in the CLI](images/09-cli-typing.png)

**Rules:**
* `Tab` completes a command (`conf` + `Tab` → `configure`).
* `?` shows what you can type next.
* A wrong command shows `% Invalid input detected`. Just type it again correctly.
* To **delete** a command, type the same command with `no` in front (example: `no ip address`).
* `write memory` **saves** the configuration inside the device. **Always do it at the end!**
  (`Ctrl + S` saves the .pkt file; `write memory` saves the device's config. You need both.)
* Short names: `g0/0` = `GigabitEthernet0/0`, `fa0/1` = `FastEthernet0/1`, `s0/0/0` = `Serial0/0/0`.

Every configuration block in this guide starts with `enable` + `configure terminal` and ends with `end` + `write memory`.
You can paste the whole block at once.

**Normal messages that are NOT errors:**

| You see | Meaning |
|---|---|
| `%LINK-5-CHANGED: Interface …, changed state to up` | a port came up. Good! |
| `% Generating 1024 bit RSA keys …` | the SSH keys are being created. Good |
| `%HSRP-6-STATECHANGE: … Standby -> Active` | HSRP chose its active router. Good |
| `%OSPF-5-ADJCHG … from LOADING to FULL` / `%DUAL-5-NBRCHANGE … is up` / `%BGP-5-ADJCHANGE … Up` | routers became neighbors. Good |
| `% Access VLAN does not exist. Creating vlan …` (on VTP clients) | the VLAN wasn't learned yet. It's fine, VTP brings it a moment later |
| `Building configuration... [OK]` | `write memory` saved. Good |

**Real errors:** `% Invalid input detected at '^' marker` (a typo: retype the line), `% Incomplete command` (something is missing). Look at which line caused it, fix it, and continue. To remove a wrong line, type it again with `no ` in front.

---

## 6. Step D: configure the network devices, one by one

**The order is important** (each device needs the ones before it):

1. In every branch: **DIST1 first** (it creates the VLANs), then DIST2/MLS, then the 4 department switches.
2. MAIN and BKP of every branch.
3. The 3 EDGE routers and the ISP.
4. The ASA.

**For every device you do the same 5 moves:**

1. Click the device → click the **CLI** tab (top of the window) → click inside the black area.
2. Get to the `>` prompt (the guide tells you how).
3. Type `enable` → `Enter`, then `configure terminal` → `Enter`. The prompt ends with `(config)#`.
4. Type/paste each group of commands below, **in order**. Read the *why* first. Open **"Explain every line"** to see what each line does.
5. At the end type `end` → `Enter`, then `write memory` → `Enter` (you must see `[OK]`). Do the ✅ check. `Ctrl + S`.

### Tel Aviv switches

#### Device 1 of 29: `TLV-SW-DIST1` (switch 2960)

**What it is:** Tel Aviv distribution switch: trunks to all department switches and to R-MAIN.

**Its cables (check before you type):**

* `FastEthernet0/1` → `TLV-SW-MGMT` `GigabitEthernet0/1`
* `FastEthernet0/2` → `TLV-SW-SALES` `GigabitEthernet0/1`
* `FastEthernet0/3` → `TLV-SW-CS` `GigabitEthernet0/1`
* `FastEthernet0/4` → `TLV-SW-SRV` `GigabitEthernet0/1`
* `FastEthernet0/24` → `TLV-SW-DIST2` `FastEthernet0/24`
* `GigabitEthernet0/1` → `TLV-R-MAIN` `GigabitEthernet0/0`

**1. Open it:** click `TLV-SW-DIST1` → **CLI** tab → click in the black area. The first time you see *"Would you like to enter the initial configuration dialog? [yes/no]:"* → type `no` → `Enter`. Press `Enter` again until you see `Switch>`.

*What the CLI of a brand-new TLV-SW-DIST1 shows (boot messages; scroll down to the yes/no question)*:

![TLV-SW-DIST1 first boot](images/devices/TLV-SW-DIST1/00-boot.png)

*After you answer `no` and press `Enter`:*

![TLV-SW-DIST1 prompt](images/devices/TLV-SW-DIST1/01-prompt.png)

**2. Enter configuration mode:**

```
enable
configure terminal
```

![TLV-SW-DIST1 configuration mode](images/devices/TLV-SW-DIST1/02-config-mode.png)

The prompt is now `Switch(config)#`. (On the ASA, `enable` asks for a password: just press `Enter`.)

**3.1 Basic settings: name, passwords, warning banner**

*Why:* Every device gets a **name** (so you know where you are), an **enable password**, a **console password** and a **warning banner**. This is the first thing the examiner checks.

```
hostname TLV-SW-DIST1
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `hostname TLV-SW-DIST1` | Name the device `TLV-SW-DIST1`. The prompt changes to `TLV-SW-DIST1(config)#`, so you always know which device you are on. |
| `no ip domain-lookup` | If you mistype a command, the device would try to look it up as an internet name and freeze for ~30 seconds. This stops that. |
| `enable secret spacexEN1` | Password for the `enable` command. `secret` means it is stored encrypted. |
| `service password-encryption` | Encrypts all the other passwords in the configuration, so nobody can read them on the screen. |
| `banner motd # SpaceX Israel - Authorized access only! #` | Warning message shown to everyone who connects ("authorized access only"). The `#` signs mark the start and end of the text. |
| `line console 0` | Enter the settings of the **console** (the local CLI tab / blue console cable). |
| ` password spacexCON1` | Password needed to open the console. |
| ` login` | Ask for the console password above. |
| ` logging synchronous` | Device messages won't break the line you are typing. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-DIST1 step 3.1](images/devices/TLV-SW-DIST1/g01-basic.png)

**3.2 VTP: share the VLANs automatically**

*Why:* Instead of creating the VLANs on 6 switches by hand, we create them **once** on DIST1 (VTP server); every other switch with the same VTP domain + password learns them through the trunks.

```
vtp mode server
vtp domain TLV
vtp password spacexVTP
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `vtp mode server` | This switch is the VTP **server**: VLANs are created here and sent to all the other switches. |
| `vtp domain TLV` | VTP group name. Only switches with the **same** domain share VLANs. |
| `vtp password spacexVTP` | VTP password, so a foreign switch can't inject or delete VLANs. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-DIST1 step 3.2](images/devices/TLV-SW-DIST1/g02-vtp.png)

**3.3 Create the VLANs**

*Why:* Each department gets its own VLAN (100 MANAGEMENT, 120 STARLINK-SALES, 140 CUSTOMER-SERVICE, 160 SERVERS). Devices in different VLANs can only talk through a router, which gives security and less broadcast traffic.

```
vlan 100
 name MANAGEMENT
 exit
vlan 120
 name STARLINK-SALES
 exit
vlan 140
 name CUSTOMER-SERVICE
 exit
vlan 160
 name SERVERS
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `vlan 100` | Create VLAN 100 (MANAGEMENT). |
| ` name MANAGEMENT` | Give the VLAN a name. You will see it in `show vlan brief`. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `vlan 120` | Create VLAN 120 (STARLINK-SALES). |
| ` name STARLINK-SALES` | Give the VLAN a name. You will see it in `show vlan brief`. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `vlan 140` | Create VLAN 140 (CUSTOMER-SERVICE). |
| ` name CUSTOMER-SERVICE` | Give the VLAN a name. You will see it in `show vlan brief`. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `vlan 160` | Create VLAN 160 (SERVERS). |
| ` name SERVERS` | Give the VLAN a name. You will see it in `show vlan brief`. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-DIST1 step 3.3](images/devices/TLV-SW-DIST1/g03-vlans.png)

**3.4 Trunk ports (cables that carry all VLANs)**

*Why:* These ports connect to other switches or to the router. They must carry **all** VLANs, so they are trunks.

```
interface range fa0/1 - 4 , fa0/24 , gi0/1
 switchport mode trunk
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range fa0/1 - 4 , fa0/24 , gi0/1` | Select several ports at once (fa0/1 - 4 , fa0/24 , gi0/1). The next commands apply to all of them. |
| ` switchport mode trunk` | Make the port(s) a **trunk**: one cable that carries **all** VLANs, each frame marked with its VLAN number (802.1Q tag). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-DIST1 step 3.4](images/devices/TLV-SW-DIST1/g04-trunk.png)

**3.5 Shut down the unused ports**

*Why:* Ports that nobody uses are closed, so nobody can plug in a foreign device.

```
interface range fa0/5 - 23 , gi0/2
 shutdown
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range fa0/5 - 23 , gi0/2` | Select several ports at once (fa0/5 - 23 , gi0/2). The next commands apply to all of them. |
| ` shutdown` | Turn these ports **off**. Unused open ports are a security risk. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-DIST1 step 3.5](images/devices/TLV-SW-DIST1/g05-unused.png)

**3.6 Spanning Tree (no loops)**

*Why:* Every department switch has two uplinks (to DIST1 and DIST2) = a loop. Spanning Tree blocks one uplink and opens it automatically if the other one breaks. We choose the root ourselves so traffic flows towards the main router. **Why does one uplink stay orange?** That's STP blocking it, which is normal and correct.

```
spanning-tree mode rapid-pvst
spanning-tree vlan 100,120,140,160 root primary
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `spanning-tree mode rapid-pvst` | Use Rapid PVST+, the fast version of Spanning Tree (one tree per VLAN). It prevents loops between the redundant cables. |
| `spanning-tree vlan 100,120,140,160 root primary` | Make this switch the STP **root** (center of the tree) for these VLANs: it gets the lowest priority (24576). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-DIST1 step 3.6](images/devices/TLV-SW-DIST1/g06-stp.png)

**3.7 DHCP Snooping (block fake DHCP servers)**

*Why:* Only the real DHCP server (behind the trusted ports) may give addresses. A student who brings a home router can't give fake addresses.

```
ip dhcp snooping
ip dhcp snooping vlan 100,120,140
no ip dhcp snooping information option
interface range fa0/1 - 4 , fa0/24 , gi0/1
 ip dhcp snooping trust
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip dhcp snooping` | Turn on DHCP Snooping: the switch checks every DHCP message. |
| `ip dhcp snooping vlan 100,120,140` | Do the check in the department VLANs (100,120,140). |
| `no ip dhcp snooping information option` | Don't add "option 82" to DHCP requests. With it, the router relay drops the requests and DHCP fails. |
| `interface range fa0/1 - 4 , fa0/24 , gi0/1` | Select several ports at once (fa0/1 - 4 , fa0/24 , gi0/1). The next commands apply to all of them. |
| ` ip dhcp snooping trust` | These ports are **trusted**: DHCP answers may come from here (the uplinks towards the server, or the server itself). All other ports may only send DHCP requests. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-DIST1 step 3.7](images/devices/TLV-SW-DIST1/g07-snoop.png)

**3.8 Management address of the switch**

*Why:* The switch needs its own IP address so the admin can connect to it with SSH. It lives in the MANAGEMENT VLAN.

```
interface vlan 100
 ip address 192.168.100.241 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.100.254
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface vlan 100` | The switch's own virtual interface in VLAN 100 (MANAGEMENT): its "network card" for management. |
| ` ip address 192.168.100.241 255.255.255.0` | IP address `192.168.100.241`, mask `255.255.255.0`. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `ip default-gateway 192.168.100.254` | Where the switch sends traffic to other networks: the HSRP virtual gateway `192.168.100.254`. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-DIST1 step 3.8](images/devices/TLV-SW-DIST1/g08-mgmt.png)

**3.9 SSH (encrypted remote management)**

*Why:* SSH = encrypted remote login (Telnet sends passwords in clear text). SSH needs a domain name, a user and RSA keys.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 15
 transport input ssh
 login local
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip domain-name spacex.com` | A domain name is required to create the SSH encryption keys. |
| `username admin privilege 15 secret spacexADM1` | Local user `admin` with full rights (privilege 15). Used for SSH, and as backup if the RADIUS server is down. |
| `crypto key generate rsa general-keys modulus 1024` | Create the RSA encryption keys. Without them SSH can't work. You will see "% Generating 1024 bit RSA keys". That's normal. |
| `ip ssh version 2` | Use SSH version 2 (the secure one). |
| `line vty 0 15` | Enter the settings of the **virtual lines** (remote logins, 0 15). |
| ` transport input ssh` | Allow remote login **only with SSH** (encrypted). Telnet (not encrypted) is blocked. |
| ` login local` | Remote login checks the local user `admin`. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

*(The line `% You already have RSA keys…` in the picture appears only because this device had keys before. On a new device you see only `Generating 1024 bit RSA keys … [OK]`.)*

![TLV-SW-DIST1 step 3.9](images/devices/TLV-SW-DIST1/g09-ssh.png)

**4. Save:**

```
end
write memory
```

You must see `[OK]`. **Later, when you come back to this device:** it asks `Password:` → `spacexCON1` (console); then `enable` → `spacexEN1`.

![TLV-SW-DIST1 saved](images/devices/TLV-SW-DIST1/s-save.png)

**5. ✅ Check** (type in `#` mode):

| Type | You should see |
|---|---|
| `show vtp status` | `VTP Operating Mode : Server`, `VTP Domain Name : TLV` |
| `show vlan brief` | your 4 VLANs: 100 MANAGEMENT, 120 STARLINK-SALES, 140 CUSTOMER-SERVICE, 160 SERVERS |
| `show interfaces trunk` | Fa0/1-4, Fa0/24 and Gig0/1 trunking (only after the other side is configured too) |

<details><summary>📷 Screenshots of these checks (from the tested build)</summary>

![TLV-SW-DIST1 check](images/devices/TLV-SW-DIST1/c01-show_vtp_status.png)

![TLV-SW-DIST1 check](images/devices/TLV-SW-DIST1/c02-show_vlan_brief.png)

![TLV-SW-DIST1 check](images/devices/TLV-SW-DIST1/c03-show_interfaces_trunk.png)

</details>

Then `Ctrl + S`.

#### Device 2 of 29: `TLV-SW-DIST2` (switch 2960)

**What it is:** Tel Aviv distribution switch: trunks to all department switches and to R-BKP.

**Its cables (check before you type):**

* `FastEthernet0/1` → `TLV-SW-MGMT` `GigabitEthernet0/2`
* `FastEthernet0/2` → `TLV-SW-SALES` `GigabitEthernet0/2`
* `FastEthernet0/3` → `TLV-SW-CS` `GigabitEthernet0/2`
* `FastEthernet0/4` → `TLV-SW-SRV` `GigabitEthernet0/2`
* `FastEthernet0/24` → `TLV-SW-DIST1` `FastEthernet0/24`
* `GigabitEthernet0/1` → `TLV-R-BKP` `GigabitEthernet0/0`

**1. Open it:** click `TLV-SW-DIST2` → **CLI** tab → click in the black area. The first time you see *"Would you like to enter the initial configuration dialog? [yes/no]:"* → type `no` → `Enter`. Press `Enter` again until you see `Switch>`.

*What the CLI of a brand-new TLV-SW-DIST2 shows (boot messages; scroll down to the yes/no question)*:

![TLV-SW-DIST2 first boot](images/devices/TLV-SW-DIST2/00-boot.png)

*After you answer `no` and press `Enter`:*

![TLV-SW-DIST2 prompt](images/devices/TLV-SW-DIST2/01-prompt.png)

**2. Enter configuration mode:**

```
enable
configure terminal
```

![TLV-SW-DIST2 configuration mode](images/devices/TLV-SW-DIST2/02-config-mode.png)

The prompt is now `Switch(config)#`. (On the ASA, `enable` asks for a password: just press `Enter`.)

**3.1 Basic settings: name, passwords, warning banner**

*Why:* Every device gets a **name** (so you know where you are), an **enable password**, a **console password** and a **warning banner**. This is the first thing the examiner checks.

```
hostname TLV-SW-DIST2
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `hostname TLV-SW-DIST2` | Name the device `TLV-SW-DIST2`. The prompt changes to `TLV-SW-DIST2(config)#`, so you always know which device you are on. |
| `no ip domain-lookup` | If you mistype a command, the device would try to look it up as an internet name and freeze for ~30 seconds. This stops that. |
| `enable secret spacexEN1` | Password for the `enable` command. `secret` means it is stored encrypted. |
| `service password-encryption` | Encrypts all the other passwords in the configuration, so nobody can read them on the screen. |
| `banner motd # SpaceX Israel - Authorized access only! #` | Warning message shown to everyone who connects ("authorized access only"). The `#` signs mark the start and end of the text. |
| `line console 0` | Enter the settings of the **console** (the local CLI tab / blue console cable). |
| ` password spacexCON1` | Password needed to open the console. |
| ` login` | Ask for the console password above. |
| ` logging synchronous` | Device messages won't break the line you are typing. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-DIST2 step 3.1](images/devices/TLV-SW-DIST2/g01-basic.png)

**3.2 VTP: share the VLANs automatically**

*Why:* Instead of creating the VLANs on 6 switches by hand, we create them **once** on DIST1 (VTP server); every other switch with the same VTP domain + password learns them through the trunks.

```
vtp mode client
vtp domain TLV
vtp password spacexVTP
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `vtp mode client` | This switch is a VTP **client**: it does not create VLANs, it **learns** them from DIST1 through the trunk. |
| `vtp domain TLV` | VTP group name. Only switches with the **same** domain share VLANs. |
| `vtp password spacexVTP` | VTP password, so a foreign switch can't inject or delete VLANs. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-DIST2 step 3.2](images/devices/TLV-SW-DIST2/g02-vtp.png)

**3.3 Trunk ports (cables that carry all VLANs)**

*Why:* These ports connect to other switches or to the router. They must carry **all** VLANs, so they are trunks.

```
interface range fa0/1 - 4 , fa0/24 , gi0/1
 switchport mode trunk
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range fa0/1 - 4 , fa0/24 , gi0/1` | Select several ports at once (fa0/1 - 4 , fa0/24 , gi0/1). The next commands apply to all of them. |
| ` switchport mode trunk` | Make the port(s) a **trunk**: one cable that carries **all** VLANs, each frame marked with its VLAN number (802.1Q tag). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-DIST2 step 3.3](images/devices/TLV-SW-DIST2/g03-trunk.png)

**3.4 Shut down the unused ports**

*Why:* Ports that nobody uses are closed, so nobody can plug in a foreign device.

```
interface range fa0/5 - 23 , gi0/2
 shutdown
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range fa0/5 - 23 , gi0/2` | Select several ports at once (fa0/5 - 23 , gi0/2). The next commands apply to all of them. |
| ` shutdown` | Turn these ports **off**. Unused open ports are a security risk. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-DIST2 step 3.4](images/devices/TLV-SW-DIST2/g04-unused.png)

**3.5 Spanning Tree (no loops)**

*Why:* Every department switch has two uplinks (to DIST1 and DIST2) = a loop. Spanning Tree blocks one uplink and opens it automatically if the other one breaks. We choose the root ourselves so traffic flows towards the main router. **Why does one uplink stay orange?** That's STP blocking it, which is normal and correct.

```
spanning-tree mode rapid-pvst
spanning-tree vlan 100,120,140,160 root secondary
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `spanning-tree mode rapid-pvst` | Use Rapid PVST+, the fast version of Spanning Tree (one tree per VLAN). It prevents loops between the redundant cables. |
| `spanning-tree vlan 100,120,140,160 root secondary` | Make this switch the **backup root**: if the root fails, this switch becomes root (priority 28672). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-DIST2 step 3.5](images/devices/TLV-SW-DIST2/g05-stp.png)

**3.6 DHCP Snooping (block fake DHCP servers)**

*Why:* Only the real DHCP server (behind the trusted ports) may give addresses. A student who brings a home router can't give fake addresses.

```
ip dhcp snooping
ip dhcp snooping vlan 100,120,140
no ip dhcp snooping information option
interface range fa0/1 - 4 , fa0/24 , gi0/1
 ip dhcp snooping trust
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip dhcp snooping` | Turn on DHCP Snooping: the switch checks every DHCP message. |
| `ip dhcp snooping vlan 100,120,140` | Do the check in the department VLANs (100,120,140). |
| `no ip dhcp snooping information option` | Don't add "option 82" to DHCP requests. With it, the router relay drops the requests and DHCP fails. |
| `interface range fa0/1 - 4 , fa0/24 , gi0/1` | Select several ports at once (fa0/1 - 4 , fa0/24 , gi0/1). The next commands apply to all of them. |
| ` ip dhcp snooping trust` | These ports are **trusted**: DHCP answers may come from here (the uplinks towards the server, or the server itself). All other ports may only send DHCP requests. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-DIST2 step 3.6](images/devices/TLV-SW-DIST2/g06-snoop.png)

**3.7 Management address of the switch**

*Why:* The switch needs its own IP address so the admin can connect to it with SSH. It lives in the MANAGEMENT VLAN.

```
interface vlan 100
 ip address 192.168.100.242 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.100.254
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface vlan 100` | The switch's own virtual interface in VLAN 100 (MANAGEMENT): its "network card" for management. |
| ` ip address 192.168.100.242 255.255.255.0` | IP address `192.168.100.242`, mask `255.255.255.0`. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `ip default-gateway 192.168.100.254` | Where the switch sends traffic to other networks: the HSRP virtual gateway `192.168.100.254`. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-DIST2 step 3.7](images/devices/TLV-SW-DIST2/g07-mgmt.png)

**3.8 SSH (encrypted remote management)**

*Why:* SSH = encrypted remote login (Telnet sends passwords in clear text). SSH needs a domain name, a user and RSA keys.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 15
 transport input ssh
 login local
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip domain-name spacex.com` | A domain name is required to create the SSH encryption keys. |
| `username admin privilege 15 secret spacexADM1` | Local user `admin` with full rights (privilege 15). Used for SSH, and as backup if the RADIUS server is down. |
| `crypto key generate rsa general-keys modulus 1024` | Create the RSA encryption keys. Without them SSH can't work. You will see "% Generating 1024 bit RSA keys". That's normal. |
| `ip ssh version 2` | Use SSH version 2 (the secure one). |
| `line vty 0 15` | Enter the settings of the **virtual lines** (remote logins, 0 15). |
| ` transport input ssh` | Allow remote login **only with SSH** (encrypted). Telnet (not encrypted) is blocked. |
| ` login local` | Remote login checks the local user `admin`. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

*(The line `% You already have RSA keys…` in the picture appears only because this device had keys before. On a new device you see only `Generating 1024 bit RSA keys … [OK]`.)*

![TLV-SW-DIST2 step 3.8](images/devices/TLV-SW-DIST2/g08-ssh.png)

**4. Save:**

```
end
write memory
```

You must see `[OK]`. **Later, when you come back to this device:** it asks `Password:` → `spacexCON1` (console); then `enable` → `spacexEN1`.

![TLV-SW-DIST2 saved](images/devices/TLV-SW-DIST2/s-save.png)

**5. ✅ Check** (type in `#` mode):

| Type | You should see |
|---|---|
| `show vtp status` | `Client`, domain `TLV`, `Number of existing VLANs : 9` (the 5 default + your 4: learned from DIST1!) |
| `show spanning-tree vlan 120` | the Root ID is DIST1's (this switch is not root; it would become root if DIST1 fails) |

<details><summary>📷 Screenshots of these checks (from the tested build)</summary>

![TLV-SW-DIST2 check](images/devices/TLV-SW-DIST2/c01-show_vtp_status.png)

![TLV-SW-DIST2 check](images/devices/TLV-SW-DIST2/c02-show_spanning-tree_vlan_120.png)

</details>

Then `Ctrl + S`.

#### Device 3 of 29: `TLV-SW-MGMT` (switch 2960)

**What it is:** Tel Aviv department switch for VLAN 100 MANAGEMENT.

**Its cables (check before you type):**

* `GigabitEthernet0/1` → `TLV-SW-DIST1` `FastEthernet0/1`
* `GigabitEthernet0/2` → `TLV-SW-DIST2` `FastEthernet0/1`
* `FastEthernet0/1` → `TLV-PC1` `FastEthernet0`
* `FastEthernet0/2` → `TLV-PC2` `FastEthernet0`
* `FastEthernet0/3` → `TLV-PC3` `FastEthernet0`

**1. Open it:** click `TLV-SW-MGMT` → **CLI** tab → click in the black area. The first time you see *"Would you like to enter the initial configuration dialog? [yes/no]:"* → type `no` → `Enter`. Press `Enter` again until you see `Switch>`.

*What the CLI of a brand-new TLV-SW-MGMT shows (boot messages; scroll down to the yes/no question)*:

![TLV-SW-MGMT first boot](images/devices/TLV-SW-MGMT/00-boot.png)

*After you answer `no` and press `Enter`:*

![TLV-SW-MGMT prompt](images/devices/TLV-SW-MGMT/01-prompt.png)

**2. Enter configuration mode:**

```
enable
configure terminal
```

![TLV-SW-MGMT configuration mode](images/devices/TLV-SW-MGMT/02-config-mode.png)

The prompt is now `Switch(config)#`. (On the ASA, `enable` asks for a password: just press `Enter`.)

**3.1 Basic settings: name, passwords, warning banner**

*Why:* Every device gets a **name** (so you know where you are), an **enable password**, a **console password** and a **warning banner**. This is the first thing the examiner checks.

```
hostname TLV-SW-MGMT
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `hostname TLV-SW-MGMT` | Name the device `TLV-SW-MGMT`. The prompt changes to `TLV-SW-MGMT(config)#`, so you always know which device you are on. |
| `no ip domain-lookup` | If you mistype a command, the device would try to look it up as an internet name and freeze for ~30 seconds. This stops that. |
| `enable secret spacexEN1` | Password for the `enable` command. `secret` means it is stored encrypted. |
| `service password-encryption` | Encrypts all the other passwords in the configuration, so nobody can read them on the screen. |
| `banner motd # SpaceX Israel - Authorized access only! #` | Warning message shown to everyone who connects ("authorized access only"). The `#` signs mark the start and end of the text. |
| `line console 0` | Enter the settings of the **console** (the local CLI tab / blue console cable). |
| ` password spacexCON1` | Password needed to open the console. |
| ` login` | Ask for the console password above. |
| ` logging synchronous` | Device messages won't break the line you are typing. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-MGMT step 3.1](images/devices/TLV-SW-MGMT/g01-basic.png)

**3.2 VTP: share the VLANs automatically**

*Why:* Instead of creating the VLANs on 6 switches by hand, we create them **once** on DIST1 (VTP server); every other switch with the same VTP domain + password learns them through the trunks.

```
vtp mode client
vtp domain TLV
vtp password spacexVTP
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `vtp mode client` | This switch is a VTP **client**: it does not create VLANs, it **learns** them from DIST1 through the trunk. |
| `vtp domain TLV` | VTP group name. Only switches with the **same** domain share VLANs. |
| `vtp password spacexVTP` | VTP password, so a foreign switch can't inject or delete VLANs. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-MGMT step 3.2](images/devices/TLV-SW-MGMT/g02-vtp.png)

**3.3 Trunk ports (cables that carry all VLANs)**

*Why:* These ports connect to other switches or to the router. They must carry **all** VLANs, so they are trunks.

```
interface range gi0/1 - 2
 switchport mode trunk
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range gi0/1 - 2` | Select several ports at once (gi0/1 - 2). The next commands apply to all of them. |
| ` switchport mode trunk` | Make the port(s) a **trunk**: one cable that carries **all** VLANs, each frame marked with its VLAN number (802.1Q tag). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-MGMT step 3.3](images/devices/TLV-SW-MGMT/g03-trunk.png)

**3.4 Department ports + port security**

*Why:* These are the ports where the PCs (or the server) are connected. Each belongs to **one** VLAN. Port security, PortFast and BPDU Guard protect them.

```
interface range fa0/1 - 3
 switchport mode access
 switchport access vlan 100
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 spanning-tree portfast
 spanning-tree bpduguard enable
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range fa0/1 - 3` | Select several ports at once (fa0/1 - 3). The next commands apply to all of them. |
| ` switchport mode access` | Make the port(s) an **access** port: for one end device in one VLAN. |
| ` switchport access vlan 100` | Put the port(s) in VLAN 100 (MANAGEMENT). |
| ` switchport port-security` | Turn on port security for these ports. |
| ` switchport port-security maximum 2` | At most 2 different devices (MAC addresses) may use the port. |
| ` switchport port-security mac-address sticky` | The switch **learns** the MAC address of the connected PC by itself and remembers it. |
| ` switchport port-security violation shutdown` | If a different device is connected, the port shuts down (err-disabled). |
| ` spanning-tree portfast` | PortFast: the PC port starts working immediately instead of waiting ~30 seconds for STP. |
| ` spanning-tree bpduguard enable` | BPDU Guard: if someone connects a **switch** to this PC port, the port shuts down (protects against loops/attacks). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-MGMT step 3.4](images/devices/TLV-SW-MGMT/g04-access.png)

**3.5 Shut down the unused ports**

*Why:* Ports that nobody uses are closed, so nobody can plug in a foreign device.

```
interface range fa0/4 - 24
 shutdown
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range fa0/4 - 24` | Select several ports at once (fa0/4 - 24). The next commands apply to all of them. |
| ` shutdown` | Turn these ports **off**. Unused open ports are a security risk. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-MGMT step 3.5](images/devices/TLV-SW-MGMT/g05-unused.png)

**3.6 Spanning Tree (no loops)**

*Why:* Every department switch has two uplinks (to DIST1 and DIST2) = a loop. Spanning Tree blocks one uplink and opens it automatically if the other one breaks. We choose the root ourselves so traffic flows towards the main router. **Why does one uplink stay orange?** That's STP blocking it, which is normal and correct.

```
spanning-tree mode rapid-pvst
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `spanning-tree mode rapid-pvst` | Use Rapid PVST+, the fast version of Spanning Tree (one tree per VLAN). It prevents loops between the redundant cables. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-MGMT step 3.6](images/devices/TLV-SW-MGMT/g06-stp.png)

**3.7 DHCP Snooping (block fake DHCP servers)**

*Why:* Only the real DHCP server (behind the trusted ports) may give addresses. A student who brings a home router can't give fake addresses.

```
ip dhcp snooping
ip dhcp snooping vlan 100,120,140
no ip dhcp snooping information option
interface range gi0/1 - 2
 ip dhcp snooping trust
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip dhcp snooping` | Turn on DHCP Snooping: the switch checks every DHCP message. |
| `ip dhcp snooping vlan 100,120,140` | Do the check in the department VLANs (100,120,140). |
| `no ip dhcp snooping information option` | Don't add "option 82" to DHCP requests. With it, the router relay drops the requests and DHCP fails. |
| `interface range gi0/1 - 2` | Select several ports at once (gi0/1 - 2). The next commands apply to all of them. |
| ` ip dhcp snooping trust` | These ports are **trusted**: DHCP answers may come from here (the uplinks towards the server, or the server itself). All other ports may only send DHCP requests. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-MGMT step 3.7](images/devices/TLV-SW-MGMT/g07-snoop.png)

**3.8 Management address of the switch**

*Why:* The switch needs its own IP address so the admin can connect to it with SSH. It lives in the MANAGEMENT VLAN.

```
interface vlan 100
 ip address 192.168.100.243 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.100.254
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface vlan 100` | The switch's own virtual interface in VLAN 100 (MANAGEMENT): its "network card" for management. |
| ` ip address 192.168.100.243 255.255.255.0` | IP address `192.168.100.243`, mask `255.255.255.0`. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `ip default-gateway 192.168.100.254` | Where the switch sends traffic to other networks: the HSRP virtual gateway `192.168.100.254`. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-MGMT step 3.8](images/devices/TLV-SW-MGMT/g08-mgmt.png)

**3.9 SSH (encrypted remote management)**

*Why:* SSH = encrypted remote login (Telnet sends passwords in clear text). SSH needs a domain name, a user and RSA keys.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 15
 transport input ssh
 login local
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip domain-name spacex.com` | A domain name is required to create the SSH encryption keys. |
| `username admin privilege 15 secret spacexADM1` | Local user `admin` with full rights (privilege 15). Used for SSH, and as backup if the RADIUS server is down. |
| `crypto key generate rsa general-keys modulus 1024` | Create the RSA encryption keys. Without them SSH can't work. You will see "% Generating 1024 bit RSA keys". That's normal. |
| `ip ssh version 2` | Use SSH version 2 (the secure one). |
| `line vty 0 15` | Enter the settings of the **virtual lines** (remote logins, 0 15). |
| ` transport input ssh` | Allow remote login **only with SSH** (encrypted). Telnet (not encrypted) is blocked. |
| ` login local` | Remote login checks the local user `admin`. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

*(The line `% You already have RSA keys…` in the picture appears only because this device had keys before. On a new device you see only `Generating 1024 bit RSA keys … [OK]`.)*

![TLV-SW-MGMT step 3.9](images/devices/TLV-SW-MGMT/g09-ssh.png)

**4. Save:**

```
end
write memory
```

You must see `[OK]`. **Later, when you come back to this device:** it asks `Password:` → `spacexCON1` (console); then `enable` → `spacexEN1`.

![TLV-SW-MGMT saved](images/devices/TLV-SW-MGMT/s-save.png)

**5. ✅ Check** (type in `#` mode):

| Type | You should see |
|---|---|
| `show vlan brief` | ports Fa0/1-3 (or Fa0/1 on the server switch) in VLAN 100 |
| `show port-security` | the ports with `Shutdown` action, MaxSecureAddr 2 |

<details><summary>📷 Screenshots of these checks (from the tested build)</summary>

![TLV-SW-MGMT check](images/devices/TLV-SW-MGMT/c01-show_vlan_brief.png)

![TLV-SW-MGMT check](images/devices/TLV-SW-MGMT/c02-show_port-security.png)

</details>

Then `Ctrl + S`.

#### Device 4 of 29: `TLV-SW-SALES` (switch 2960)

**What it is:** Tel Aviv department switch for VLAN 120 STARLINK-SALES.

**Its cables (check before you type):**

* `GigabitEthernet0/1` → `TLV-SW-DIST1` `FastEthernet0/2`
* `GigabitEthernet0/2` → `TLV-SW-DIST2` `FastEthernet0/2`
* `FastEthernet0/1` → `TLV-PC4` `FastEthernet0`
* `FastEthernet0/2` → `TLV-PC5` `FastEthernet0`
* `FastEthernet0/3` → `TLV-PC6` `FastEthernet0`

**1. Open it:** click `TLV-SW-SALES` → **CLI** tab → click in the black area. The first time you see *"Would you like to enter the initial configuration dialog? [yes/no]:"* → type `no` → `Enter`. Press `Enter` again until you see `Switch>`.

*What the CLI of a brand-new TLV-SW-SALES shows (boot messages; scroll down to the yes/no question)*:

![TLV-SW-SALES first boot](images/devices/TLV-SW-SALES/00-boot.png)

*After you answer `no` and press `Enter`:*

![TLV-SW-SALES prompt](images/devices/TLV-SW-SALES/01-prompt.png)

**2. Enter configuration mode:**

```
enable
configure terminal
```

![TLV-SW-SALES configuration mode](images/devices/TLV-SW-SALES/02-config-mode.png)

The prompt is now `Switch(config)#`. (On the ASA, `enable` asks for a password: just press `Enter`.)

**3.1 Basic settings: name, passwords, warning banner**

*Why:* Every device gets a **name** (so you know where you are), an **enable password**, a **console password** and a **warning banner**. This is the first thing the examiner checks.

```
hostname TLV-SW-SALES
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `hostname TLV-SW-SALES` | Name the device `TLV-SW-SALES`. The prompt changes to `TLV-SW-SALES(config)#`, so you always know which device you are on. |
| `no ip domain-lookup` | If you mistype a command, the device would try to look it up as an internet name and freeze for ~30 seconds. This stops that. |
| `enable secret spacexEN1` | Password for the `enable` command. `secret` means it is stored encrypted. |
| `service password-encryption` | Encrypts all the other passwords in the configuration, so nobody can read them on the screen. |
| `banner motd # SpaceX Israel - Authorized access only! #` | Warning message shown to everyone who connects ("authorized access only"). The `#` signs mark the start and end of the text. |
| `line console 0` | Enter the settings of the **console** (the local CLI tab / blue console cable). |
| ` password spacexCON1` | Password needed to open the console. |
| ` login` | Ask for the console password above. |
| ` logging synchronous` | Device messages won't break the line you are typing. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-SALES step 3.1](images/devices/TLV-SW-SALES/g01-basic.png)

**3.2 VTP: share the VLANs automatically**

*Why:* Instead of creating the VLANs on 6 switches by hand, we create them **once** on DIST1 (VTP server); every other switch with the same VTP domain + password learns them through the trunks.

```
vtp mode client
vtp domain TLV
vtp password spacexVTP
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `vtp mode client` | This switch is a VTP **client**: it does not create VLANs, it **learns** them from DIST1 through the trunk. |
| `vtp domain TLV` | VTP group name. Only switches with the **same** domain share VLANs. |
| `vtp password spacexVTP` | VTP password, so a foreign switch can't inject or delete VLANs. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-SALES step 3.2](images/devices/TLV-SW-SALES/g02-vtp.png)

**3.3 Trunk ports (cables that carry all VLANs)**

*Why:* These ports connect to other switches or to the router. They must carry **all** VLANs, so they are trunks.

```
interface range gi0/1 - 2
 switchport mode trunk
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range gi0/1 - 2` | Select several ports at once (gi0/1 - 2). The next commands apply to all of them. |
| ` switchport mode trunk` | Make the port(s) a **trunk**: one cable that carries **all** VLANs, each frame marked with its VLAN number (802.1Q tag). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-SALES step 3.3](images/devices/TLV-SW-SALES/g03-trunk.png)

**3.4 Department ports + port security**

*Why:* These are the ports where the PCs (or the server) are connected. Each belongs to **one** VLAN. Port security, PortFast and BPDU Guard protect them.

```
interface range fa0/1 - 3
 switchport mode access
 switchport access vlan 120
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 spanning-tree portfast
 spanning-tree bpduguard enable
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range fa0/1 - 3` | Select several ports at once (fa0/1 - 3). The next commands apply to all of them. |
| ` switchport mode access` | Make the port(s) an **access** port: for one end device in one VLAN. |
| ` switchport access vlan 120` | Put the port(s) in VLAN 120 (STARLINK-SALES). |
| ` switchport port-security` | Turn on port security for these ports. |
| ` switchport port-security maximum 2` | At most 2 different devices (MAC addresses) may use the port. |
| ` switchport port-security mac-address sticky` | The switch **learns** the MAC address of the connected PC by itself and remembers it. |
| ` switchport port-security violation shutdown` | If a different device is connected, the port shuts down (err-disabled). |
| ` spanning-tree portfast` | PortFast: the PC port starts working immediately instead of waiting ~30 seconds for STP. |
| ` spanning-tree bpduguard enable` | BPDU Guard: if someone connects a **switch** to this PC port, the port shuts down (protects against loops/attacks). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-SALES step 3.4](images/devices/TLV-SW-SALES/g04-access.png)

**3.5 Shut down the unused ports**

*Why:* Ports that nobody uses are closed, so nobody can plug in a foreign device.

```
interface range fa0/4 - 24
 shutdown
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range fa0/4 - 24` | Select several ports at once (fa0/4 - 24). The next commands apply to all of them. |
| ` shutdown` | Turn these ports **off**. Unused open ports are a security risk. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-SALES step 3.5](images/devices/TLV-SW-SALES/g05-unused.png)

**3.6 Spanning Tree (no loops)**

*Why:* Every department switch has two uplinks (to DIST1 and DIST2) = a loop. Spanning Tree blocks one uplink and opens it automatically if the other one breaks. We choose the root ourselves so traffic flows towards the main router. **Why does one uplink stay orange?** That's STP blocking it, which is normal and correct.

```
spanning-tree mode rapid-pvst
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `spanning-tree mode rapid-pvst` | Use Rapid PVST+, the fast version of Spanning Tree (one tree per VLAN). It prevents loops between the redundant cables. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-SALES step 3.6](images/devices/TLV-SW-SALES/g06-stp.png)

**3.7 DHCP Snooping (block fake DHCP servers)**

*Why:* Only the real DHCP server (behind the trusted ports) may give addresses. A student who brings a home router can't give fake addresses.

```
ip dhcp snooping
ip dhcp snooping vlan 100,120,140
no ip dhcp snooping information option
interface range gi0/1 - 2
 ip dhcp snooping trust
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip dhcp snooping` | Turn on DHCP Snooping: the switch checks every DHCP message. |
| `ip dhcp snooping vlan 100,120,140` | Do the check in the department VLANs (100,120,140). |
| `no ip dhcp snooping information option` | Don't add "option 82" to DHCP requests. With it, the router relay drops the requests and DHCP fails. |
| `interface range gi0/1 - 2` | Select several ports at once (gi0/1 - 2). The next commands apply to all of them. |
| ` ip dhcp snooping trust` | These ports are **trusted**: DHCP answers may come from here (the uplinks towards the server, or the server itself). All other ports may only send DHCP requests. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-SALES step 3.7](images/devices/TLV-SW-SALES/g07-snoop.png)

**3.8 Management address of the switch**

*Why:* The switch needs its own IP address so the admin can connect to it with SSH. It lives in the MANAGEMENT VLAN.

```
interface vlan 100
 ip address 192.168.100.244 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.100.254
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface vlan 100` | The switch's own virtual interface in VLAN 100 (MANAGEMENT): its "network card" for management. |
| ` ip address 192.168.100.244 255.255.255.0` | IP address `192.168.100.244`, mask `255.255.255.0`. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `ip default-gateway 192.168.100.254` | Where the switch sends traffic to other networks: the HSRP virtual gateway `192.168.100.254`. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-SALES step 3.8](images/devices/TLV-SW-SALES/g08-mgmt.png)

**3.9 SSH (encrypted remote management)**

*Why:* SSH = encrypted remote login (Telnet sends passwords in clear text). SSH needs a domain name, a user and RSA keys.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 15
 transport input ssh
 login local
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip domain-name spacex.com` | A domain name is required to create the SSH encryption keys. |
| `username admin privilege 15 secret spacexADM1` | Local user `admin` with full rights (privilege 15). Used for SSH, and as backup if the RADIUS server is down. |
| `crypto key generate rsa general-keys modulus 1024` | Create the RSA encryption keys. Without them SSH can't work. You will see "% Generating 1024 bit RSA keys". That's normal. |
| `ip ssh version 2` | Use SSH version 2 (the secure one). |
| `line vty 0 15` | Enter the settings of the **virtual lines** (remote logins, 0 15). |
| ` transport input ssh` | Allow remote login **only with SSH** (encrypted). Telnet (not encrypted) is blocked. |
| ` login local` | Remote login checks the local user `admin`. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

*(The line `% You already have RSA keys…` in the picture appears only because this device had keys before. On a new device you see only `Generating 1024 bit RSA keys … [OK]`.)*

![TLV-SW-SALES step 3.9](images/devices/TLV-SW-SALES/g09-ssh.png)

**4. Save:**

```
end
write memory
```

You must see `[OK]`. **Later, when you come back to this device:** it asks `Password:` → `spacexCON1` (console); then `enable` → `spacexEN1`.

![TLV-SW-SALES saved](images/devices/TLV-SW-SALES/s-save.png)

**5. ✅ Check** (type in `#` mode):

| Type | You should see |
|---|---|
| `show vlan brief` | ports Fa0/1-3 (or Fa0/1 on the server switch) in VLAN 120 |
| `show port-security` | the ports with `Shutdown` action, MaxSecureAddr 2 |

<details><summary>📷 Screenshots of these checks (from the tested build)</summary>

![TLV-SW-SALES check](images/devices/TLV-SW-SALES/c01-show_vlan_brief.png)

![TLV-SW-SALES check](images/devices/TLV-SW-SALES/c02-show_port-security.png)

</details>

Then `Ctrl + S`.

#### Device 5 of 29: `TLV-SW-CS` (switch 2960)

**What it is:** Tel Aviv department switch for VLAN 140 CUSTOMER-SERVICE.

**Its cables (check before you type):**

* `GigabitEthernet0/1` → `TLV-SW-DIST1` `FastEthernet0/3`
* `GigabitEthernet0/2` → `TLV-SW-DIST2` `FastEthernet0/3`
* `FastEthernet0/1` → `TLV-PC7` `FastEthernet0`
* `FastEthernet0/2` → `TLV-PC8` `FastEthernet0`
* `FastEthernet0/3` → `TLV-PC9` `FastEthernet0`

**1. Open it:** click `TLV-SW-CS` → **CLI** tab → click in the black area. The first time you see *"Would you like to enter the initial configuration dialog? [yes/no]:"* → type `no` → `Enter`. Press `Enter` again until you see `Switch>`.

*What the CLI of a brand-new TLV-SW-CS shows (boot messages; scroll down to the yes/no question)*:

![TLV-SW-CS first boot](images/devices/TLV-SW-CS/00-boot.png)

*After you answer `no` and press `Enter`:*

![TLV-SW-CS prompt](images/devices/TLV-SW-CS/01-prompt.png)

**2. Enter configuration mode:**

```
enable
configure terminal
```

![TLV-SW-CS configuration mode](images/devices/TLV-SW-CS/02-config-mode.png)

The prompt is now `Switch(config)#`. (On the ASA, `enable` asks for a password: just press `Enter`.)

**3.1 Basic settings: name, passwords, warning banner**

*Why:* Every device gets a **name** (so you know where you are), an **enable password**, a **console password** and a **warning banner**. This is the first thing the examiner checks.

```
hostname TLV-SW-CS
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `hostname TLV-SW-CS` | Name the device `TLV-SW-CS`. The prompt changes to `TLV-SW-CS(config)#`, so you always know which device you are on. |
| `no ip domain-lookup` | If you mistype a command, the device would try to look it up as an internet name and freeze for ~30 seconds. This stops that. |
| `enable secret spacexEN1` | Password for the `enable` command. `secret` means it is stored encrypted. |
| `service password-encryption` | Encrypts all the other passwords in the configuration, so nobody can read them on the screen. |
| `banner motd # SpaceX Israel - Authorized access only! #` | Warning message shown to everyone who connects ("authorized access only"). The `#` signs mark the start and end of the text. |
| `line console 0` | Enter the settings of the **console** (the local CLI tab / blue console cable). |
| ` password spacexCON1` | Password needed to open the console. |
| ` login` | Ask for the console password above. |
| ` logging synchronous` | Device messages won't break the line you are typing. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-CS step 3.1](images/devices/TLV-SW-CS/g01-basic.png)

**3.2 VTP: share the VLANs automatically**

*Why:* Instead of creating the VLANs on 6 switches by hand, we create them **once** on DIST1 (VTP server); every other switch with the same VTP domain + password learns them through the trunks.

```
vtp mode client
vtp domain TLV
vtp password spacexVTP
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `vtp mode client` | This switch is a VTP **client**: it does not create VLANs, it **learns** them from DIST1 through the trunk. |
| `vtp domain TLV` | VTP group name. Only switches with the **same** domain share VLANs. |
| `vtp password spacexVTP` | VTP password, so a foreign switch can't inject or delete VLANs. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-CS step 3.2](images/devices/TLV-SW-CS/g02-vtp.png)

**3.3 Trunk ports (cables that carry all VLANs)**

*Why:* These ports connect to other switches or to the router. They must carry **all** VLANs, so they are trunks.

```
interface range gi0/1 - 2
 switchport mode trunk
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range gi0/1 - 2` | Select several ports at once (gi0/1 - 2). The next commands apply to all of them. |
| ` switchport mode trunk` | Make the port(s) a **trunk**: one cable that carries **all** VLANs, each frame marked with its VLAN number (802.1Q tag). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-CS step 3.3](images/devices/TLV-SW-CS/g03-trunk.png)

**3.4 Department ports + port security**

*Why:* These are the ports where the PCs (or the server) are connected. Each belongs to **one** VLAN. Port security, PortFast and BPDU Guard protect them.

```
interface range fa0/1 - 3
 switchport mode access
 switchport access vlan 140
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 spanning-tree portfast
 spanning-tree bpduguard enable
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range fa0/1 - 3` | Select several ports at once (fa0/1 - 3). The next commands apply to all of them. |
| ` switchport mode access` | Make the port(s) an **access** port: for one end device in one VLAN. |
| ` switchport access vlan 140` | Put the port(s) in VLAN 140 (CUSTOMER-SERVICE). |
| ` switchport port-security` | Turn on port security for these ports. |
| ` switchport port-security maximum 2` | At most 2 different devices (MAC addresses) may use the port. |
| ` switchport port-security mac-address sticky` | The switch **learns** the MAC address of the connected PC by itself and remembers it. |
| ` switchport port-security violation shutdown` | If a different device is connected, the port shuts down (err-disabled). |
| ` spanning-tree portfast` | PortFast: the PC port starts working immediately instead of waiting ~30 seconds for STP. |
| ` spanning-tree bpduguard enable` | BPDU Guard: if someone connects a **switch** to this PC port, the port shuts down (protects against loops/attacks). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-CS step 3.4](images/devices/TLV-SW-CS/g04-access.png)

**3.5 Shut down the unused ports**

*Why:* Ports that nobody uses are closed, so nobody can plug in a foreign device.

```
interface range fa0/4 - 24
 shutdown
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range fa0/4 - 24` | Select several ports at once (fa0/4 - 24). The next commands apply to all of them. |
| ` shutdown` | Turn these ports **off**. Unused open ports are a security risk. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-CS step 3.5](images/devices/TLV-SW-CS/g05-unused.png)

**3.6 Spanning Tree (no loops)**

*Why:* Every department switch has two uplinks (to DIST1 and DIST2) = a loop. Spanning Tree blocks one uplink and opens it automatically if the other one breaks. We choose the root ourselves so traffic flows towards the main router. **Why does one uplink stay orange?** That's STP blocking it, which is normal and correct.

```
spanning-tree mode rapid-pvst
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `spanning-tree mode rapid-pvst` | Use Rapid PVST+, the fast version of Spanning Tree (one tree per VLAN). It prevents loops between the redundant cables. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-CS step 3.6](images/devices/TLV-SW-CS/g06-stp.png)

**3.7 DHCP Snooping (block fake DHCP servers)**

*Why:* Only the real DHCP server (behind the trusted ports) may give addresses. A student who brings a home router can't give fake addresses.

```
ip dhcp snooping
ip dhcp snooping vlan 100,120,140
no ip dhcp snooping information option
interface range gi0/1 - 2
 ip dhcp snooping trust
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip dhcp snooping` | Turn on DHCP Snooping: the switch checks every DHCP message. |
| `ip dhcp snooping vlan 100,120,140` | Do the check in the department VLANs (100,120,140). |
| `no ip dhcp snooping information option` | Don't add "option 82" to DHCP requests. With it, the router relay drops the requests and DHCP fails. |
| `interface range gi0/1 - 2` | Select several ports at once (gi0/1 - 2). The next commands apply to all of them. |
| ` ip dhcp snooping trust` | These ports are **trusted**: DHCP answers may come from here (the uplinks towards the server, or the server itself). All other ports may only send DHCP requests. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-CS step 3.7](images/devices/TLV-SW-CS/g07-snoop.png)

**3.8 Management address of the switch**

*Why:* The switch needs its own IP address so the admin can connect to it with SSH. It lives in the MANAGEMENT VLAN.

```
interface vlan 100
 ip address 192.168.100.245 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.100.254
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface vlan 100` | The switch's own virtual interface in VLAN 100 (MANAGEMENT): its "network card" for management. |
| ` ip address 192.168.100.245 255.255.255.0` | IP address `192.168.100.245`, mask `255.255.255.0`. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `ip default-gateway 192.168.100.254` | Where the switch sends traffic to other networks: the HSRP virtual gateway `192.168.100.254`. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-CS step 3.8](images/devices/TLV-SW-CS/g08-mgmt.png)

**3.9 SSH (encrypted remote management)**

*Why:* SSH = encrypted remote login (Telnet sends passwords in clear text). SSH needs a domain name, a user and RSA keys.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 15
 transport input ssh
 login local
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip domain-name spacex.com` | A domain name is required to create the SSH encryption keys. |
| `username admin privilege 15 secret spacexADM1` | Local user `admin` with full rights (privilege 15). Used for SSH, and as backup if the RADIUS server is down. |
| `crypto key generate rsa general-keys modulus 1024` | Create the RSA encryption keys. Without them SSH can't work. You will see "% Generating 1024 bit RSA keys". That's normal. |
| `ip ssh version 2` | Use SSH version 2 (the secure one). |
| `line vty 0 15` | Enter the settings of the **virtual lines** (remote logins, 0 15). |
| ` transport input ssh` | Allow remote login **only with SSH** (encrypted). Telnet (not encrypted) is blocked. |
| ` login local` | Remote login checks the local user `admin`. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

*(The line `% You already have RSA keys…` in the picture appears only because this device had keys before. On a new device you see only `Generating 1024 bit RSA keys … [OK]`.)*

![TLV-SW-CS step 3.9](images/devices/TLV-SW-CS/g09-ssh.png)

**4. Save:**

```
end
write memory
```

You must see `[OK]`. **Later, when you come back to this device:** it asks `Password:` → `spacexCON1` (console); then `enable` → `spacexEN1`.

![TLV-SW-CS saved](images/devices/TLV-SW-CS/s-save.png)

**5. ✅ Check** (type in `#` mode):

| Type | You should see |
|---|---|
| `show vlan brief` | ports Fa0/1-3 (or Fa0/1 on the server switch) in VLAN 140 |
| `show port-security` | the ports with `Shutdown` action, MaxSecureAddr 2 |

<details><summary>📷 Screenshots of these checks (from the tested build)</summary>

![TLV-SW-CS check](images/devices/TLV-SW-CS/c01-show_vlan_brief.png)

![TLV-SW-CS check](images/devices/TLV-SW-CS/c02-show_port-security.png)

</details>

Then `Ctrl + S`.

#### Device 6 of 29: `TLV-SW-SRV` (switch 2960)

**What it is:** Tel Aviv department switch for VLAN 160 SERVERS.

**Its cables (check before you type):**

* `GigabitEthernet0/1` → `TLV-SW-DIST1` `FastEthernet0/4`
* `GigabitEthernet0/2` → `TLV-SW-DIST2` `FastEthernet0/4`
* `FastEthernet0/1` → `TLV-SRV` `FastEthernet0`

**1. Open it:** click `TLV-SW-SRV` → **CLI** tab → click in the black area. The first time you see *"Would you like to enter the initial configuration dialog? [yes/no]:"* → type `no` → `Enter`. Press `Enter` again until you see `Switch>`.

*What the CLI of a brand-new TLV-SW-SRV shows (boot messages; scroll down to the yes/no question)*:

![TLV-SW-SRV first boot](images/devices/TLV-SW-SRV/00-boot.png)

*After you answer `no` and press `Enter`:*

![TLV-SW-SRV prompt](images/devices/TLV-SW-SRV/01-prompt.png)

**2. Enter configuration mode:**

```
enable
configure terminal
```

![TLV-SW-SRV configuration mode](images/devices/TLV-SW-SRV/02-config-mode.png)

The prompt is now `Switch(config)#`. (On the ASA, `enable` asks for a password: just press `Enter`.)

**3.1 Basic settings: name, passwords, warning banner**

*Why:* Every device gets a **name** (so you know where you are), an **enable password**, a **console password** and a **warning banner**. This is the first thing the examiner checks.

```
hostname TLV-SW-SRV
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `hostname TLV-SW-SRV` | Name the device `TLV-SW-SRV`. The prompt changes to `TLV-SW-SRV(config)#`, so you always know which device you are on. |
| `no ip domain-lookup` | If you mistype a command, the device would try to look it up as an internet name and freeze for ~30 seconds. This stops that. |
| `enable secret spacexEN1` | Password for the `enable` command. `secret` means it is stored encrypted. |
| `service password-encryption` | Encrypts all the other passwords in the configuration, so nobody can read them on the screen. |
| `banner motd # SpaceX Israel - Authorized access only! #` | Warning message shown to everyone who connects ("authorized access only"). The `#` signs mark the start and end of the text. |
| `line console 0` | Enter the settings of the **console** (the local CLI tab / blue console cable). |
| ` password spacexCON1` | Password needed to open the console. |
| ` login` | Ask for the console password above. |
| ` logging synchronous` | Device messages won't break the line you are typing. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-SRV step 3.1](images/devices/TLV-SW-SRV/g01-basic.png)

**3.2 VTP: share the VLANs automatically**

*Why:* Instead of creating the VLANs on 6 switches by hand, we create them **once** on DIST1 (VTP server); every other switch with the same VTP domain + password learns them through the trunks.

```
vtp mode client
vtp domain TLV
vtp password spacexVTP
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `vtp mode client` | This switch is a VTP **client**: it does not create VLANs, it **learns** them from DIST1 through the trunk. |
| `vtp domain TLV` | VTP group name. Only switches with the **same** domain share VLANs. |
| `vtp password spacexVTP` | VTP password, so a foreign switch can't inject or delete VLANs. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-SRV step 3.2](images/devices/TLV-SW-SRV/g02-vtp.png)

**3.3 Trunk ports (cables that carry all VLANs)**

*Why:* These ports connect to other switches or to the router. They must carry **all** VLANs, so they are trunks.

```
interface range gi0/1 - 2
 switchport mode trunk
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range gi0/1 - 2` | Select several ports at once (gi0/1 - 2). The next commands apply to all of them. |
| ` switchport mode trunk` | Make the port(s) a **trunk**: one cable that carries **all** VLANs, each frame marked with its VLAN number (802.1Q tag). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-SRV step 3.3](images/devices/TLV-SW-SRV/g03-trunk.png)

**3.4 Department ports + port security**

*Why:* These are the ports where the PCs (or the server) are connected. Each belongs to **one** VLAN. Port security, PortFast and BPDU Guard protect them.

```
interface range fa0/1
 switchport mode access
 switchport access vlan 160
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 spanning-tree portfast
 spanning-tree bpduguard enable
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range fa0/1` | Select several ports at once (fa0/1). The next commands apply to all of them. |
| ` switchport mode access` | Make the port(s) an **access** port: for one end device in one VLAN. |
| ` switchport access vlan 160` | Put the port(s) in VLAN 160 (SERVERS). |
| ` switchport port-security` | Turn on port security for these ports. |
| ` switchport port-security maximum 2` | At most 2 different devices (MAC addresses) may use the port. |
| ` switchport port-security mac-address sticky` | The switch **learns** the MAC address of the connected PC by itself and remembers it. |
| ` switchport port-security violation shutdown` | If a different device is connected, the port shuts down (err-disabled). |
| ` spanning-tree portfast` | PortFast: the PC port starts working immediately instead of waiting ~30 seconds for STP. |
| ` spanning-tree bpduguard enable` | BPDU Guard: if someone connects a **switch** to this PC port, the port shuts down (protects against loops/attacks). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-SRV step 3.4](images/devices/TLV-SW-SRV/g04-access.png)

**3.5 Shut down the unused ports**

*Why:* Ports that nobody uses are closed, so nobody can plug in a foreign device.

```
interface range fa0/2 - 24
 shutdown
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range fa0/2 - 24` | Select several ports at once (fa0/2 - 24). The next commands apply to all of them. |
| ` shutdown` | Turn these ports **off**. Unused open ports are a security risk. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-SRV step 3.5](images/devices/TLV-SW-SRV/g05-unused.png)

**3.6 Spanning Tree (no loops)**

*Why:* Every department switch has two uplinks (to DIST1 and DIST2) = a loop. Spanning Tree blocks one uplink and opens it automatically if the other one breaks. We choose the root ourselves so traffic flows towards the main router. **Why does one uplink stay orange?** That's STP blocking it, which is normal and correct.

```
spanning-tree mode rapid-pvst
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `spanning-tree mode rapid-pvst` | Use Rapid PVST+, the fast version of Spanning Tree (one tree per VLAN). It prevents loops between the redundant cables. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-SRV step 3.6](images/devices/TLV-SW-SRV/g06-stp.png)

**3.7 DHCP Snooping (block fake DHCP servers)**

*Why:* Only the real DHCP server (behind the trusted ports) may give addresses. A student who brings a home router can't give fake addresses.

```
ip dhcp snooping
ip dhcp snooping vlan 100,120,140
no ip dhcp snooping information option
interface range gi0/1 - 2 , fa0/1
 ip dhcp snooping trust
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip dhcp snooping` | Turn on DHCP Snooping: the switch checks every DHCP message. |
| `ip dhcp snooping vlan 100,120,140` | Do the check in the department VLANs (100,120,140). |
| `no ip dhcp snooping information option` | Don't add "option 82" to DHCP requests. With it, the router relay drops the requests and DHCP fails. |
| `interface range gi0/1 - 2 , fa0/1` | Select several ports at once (gi0/1 - 2 , fa0/1). The next commands apply to all of them. |
| ` ip dhcp snooping trust` | These ports are **trusted**: DHCP answers may come from here (the uplinks towards the server, or the server itself). All other ports may only send DHCP requests. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-SRV step 3.7](images/devices/TLV-SW-SRV/g07-snoop.png)

**3.8 Management address of the switch**

*Why:* The switch needs its own IP address so the admin can connect to it with SSH. It lives in the MANAGEMENT VLAN.

```
interface vlan 100
 ip address 192.168.100.246 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.100.254
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface vlan 100` | The switch's own virtual interface in VLAN 100 (MANAGEMENT): its "network card" for management. |
| ` ip address 192.168.100.246 255.255.255.0` | IP address `192.168.100.246`, mask `255.255.255.0`. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `ip default-gateway 192.168.100.254` | Where the switch sends traffic to other networks: the HSRP virtual gateway `192.168.100.254`. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-SW-SRV step 3.8](images/devices/TLV-SW-SRV/g08-mgmt.png)

**3.9 SSH (encrypted remote management)**

*Why:* SSH = encrypted remote login (Telnet sends passwords in clear text). SSH needs a domain name, a user and RSA keys.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 15
 transport input ssh
 login local
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip domain-name spacex.com` | A domain name is required to create the SSH encryption keys. |
| `username admin privilege 15 secret spacexADM1` | Local user `admin` with full rights (privilege 15). Used for SSH, and as backup if the RADIUS server is down. |
| `crypto key generate rsa general-keys modulus 1024` | Create the RSA encryption keys. Without them SSH can't work. You will see "% Generating 1024 bit RSA keys". That's normal. |
| `ip ssh version 2` | Use SSH version 2 (the secure one). |
| `line vty 0 15` | Enter the settings of the **virtual lines** (remote logins, 0 15). |
| ` transport input ssh` | Allow remote login **only with SSH** (encrypted). Telnet (not encrypted) is blocked. |
| ` login local` | Remote login checks the local user `admin`. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

*(The line `% You already have RSA keys…` in the picture appears only because this device had keys before. On a new device you see only `Generating 1024 bit RSA keys … [OK]`.)*

![TLV-SW-SRV step 3.9](images/devices/TLV-SW-SRV/g09-ssh.png)

**4. Save:**

```
end
write memory
```

You must see `[OK]`. **Later, when you come back to this device:** it asks `Password:` → `spacexCON1` (console); then `enable` → `spacexEN1`.

![TLV-SW-SRV saved](images/devices/TLV-SW-SRV/s-save.png)

**5. ✅ Check** (type in `#` mode):

| Type | You should see |
|---|---|
| `show vlan brief` | ports Fa0/1-3 (or Fa0/1 on the server switch) in VLAN 160 |
| `show port-security` | the ports with `Shutdown` action, MaxSecureAddr 2 |

<details><summary>📷 Screenshots of these checks (from the tested build)</summary>

![TLV-SW-SRV check](images/devices/TLV-SW-SRV/c01-show_vlan_brief.png)

![TLV-SW-SRV check](images/devices/TLV-SW-SRV/c02-show_port-security.png)

</details>

Then `Ctrl + S`.

### Yokneam switches

#### Device 7 of 29: `YOK-SW-DIST1` (switch 2960)

**What it is:** Yokneam distribution switch: trunks to all department switches and to R-MAIN.

**Its cables (check before you type):**

* `FastEthernet0/1` → `YOK-SW-MGMT` `GigabitEthernet0/1`
* `FastEthernet0/2` → `YOK-SW-SOFT` `GigabitEthernet0/1`
* `FastEthernet0/3` → `YOK-SW-AVIO` `GigabitEthernet0/1`
* `FastEthernet0/4` → `YOK-SW-SRV` `GigabitEthernet0/1`
* `FastEthernet0/24` → `YOK-MLS-CORE` `FastEthernet0/24`
* `GigabitEthernet0/1` → `YOK-R-MAIN` `GigabitEthernet0/0`

**1. Open it:** click `YOK-SW-DIST1` → **CLI** tab → click in the black area. The first time you see *"Would you like to enter the initial configuration dialog? [yes/no]:"* → type `no` → `Enter`. Press `Enter` again until you see `Switch>`.

*What the CLI of a brand-new YOK-SW-DIST1 shows (boot messages; scroll down to the yes/no question)*:

![YOK-SW-DIST1 first boot](images/devices/YOK-SW-DIST1/00-boot.png)

*After you answer `no` and press `Enter`:*

![YOK-SW-DIST1 prompt](images/devices/YOK-SW-DIST1/01-prompt.png)

**2. Enter configuration mode:**

```
enable
configure terminal
```

![YOK-SW-DIST1 configuration mode](images/devices/YOK-SW-DIST1/02-config-mode.png)

The prompt is now `Switch(config)#`. (On the ASA, `enable` asks for a password: just press `Enter`.)

**3.1 Basic settings: name, passwords, warning banner**

*Why:* Every device gets a **name** (so you know where you are), an **enable password**, a **console password** and a **warning banner**. This is the first thing the examiner checks.

```
hostname YOK-SW-DIST1
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `hostname YOK-SW-DIST1` | Name the device `YOK-SW-DIST1`. The prompt changes to `YOK-SW-DIST1(config)#`, so you always know which device you are on. |
| `no ip domain-lookup` | If you mistype a command, the device would try to look it up as an internet name and freeze for ~30 seconds. This stops that. |
| `enable secret spacexEN1` | Password for the `enable` command. `secret` means it is stored encrypted. |
| `service password-encryption` | Encrypts all the other passwords in the configuration, so nobody can read them on the screen. |
| `banner motd # SpaceX Israel - Authorized access only! #` | Warning message shown to everyone who connects ("authorized access only"). The `#` signs mark the start and end of the text. |
| `line console 0` | Enter the settings of the **console** (the local CLI tab / blue console cable). |
| ` password spacexCON1` | Password needed to open the console. |
| ` login` | Ask for the console password above. |
| ` logging synchronous` | Device messages won't break the line you are typing. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-SW-DIST1 step 3.1](images/devices/YOK-SW-DIST1/g01-basic.png)

**3.2 VTP: share the VLANs automatically**

*Why:* Instead of creating the VLANs on 6 switches by hand, we create them **once** on DIST1 (VTP server); every other switch with the same VTP domain + password learns them through the trunks.

```
vtp mode server
vtp domain YOK
vtp password spacexVTP
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `vtp mode server` | This switch is the VTP **server**: VLANs are created here and sent to all the other switches. |
| `vtp domain YOK` | VTP group name. Only switches with the **same** domain share VLANs. |
| `vtp password spacexVTP` | VTP password, so a foreign switch can't inject or delete VLANs. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-SW-DIST1 step 3.2](images/devices/YOK-SW-DIST1/g02-vtp.png)

**3.3 Create the VLANs**

*Why:* Each department gets its own VLAN (10 MANAGEMENT, 11 SOFTWARE-ENG, 12 AVIONICS, 13 SERVERS). Devices in different VLANs can only talk through a router, which gives security and less broadcast traffic.

```
vlan 10
 name MANAGEMENT
 exit
vlan 11
 name SOFTWARE-ENG
 exit
vlan 12
 name AVIONICS
 exit
vlan 13
 name SERVERS
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `vlan 10` | Create VLAN 10 (MANAGEMENT). |
| ` name MANAGEMENT` | Give the VLAN a name. You will see it in `show vlan brief`. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `vlan 11` | Create VLAN 11 (SOFTWARE-ENG). |
| ` name SOFTWARE-ENG` | Give the VLAN a name. You will see it in `show vlan brief`. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `vlan 12` | Create VLAN 12 (AVIONICS). |
| ` name AVIONICS` | Give the VLAN a name. You will see it in `show vlan brief`. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `vlan 13` | Create VLAN 13 (SERVERS). |
| ` name SERVERS` | Give the VLAN a name. You will see it in `show vlan brief`. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-SW-DIST1 step 3.3](images/devices/YOK-SW-DIST1/g03-vlans.png)

**3.4 Trunk ports (cables that carry all VLANs)**

*Why:* These ports connect to other switches or to the router. They must carry **all** VLANs, so they are trunks.

```
interface range fa0/1 - 4 , fa0/24 , gi0/1
 switchport mode trunk
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range fa0/1 - 4 , fa0/24 , gi0/1` | Select several ports at once (fa0/1 - 4 , fa0/24 , gi0/1). The next commands apply to all of them. |
| ` switchport mode trunk` | Make the port(s) a **trunk**: one cable that carries **all** VLANs, each frame marked with its VLAN number (802.1Q tag). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-SW-DIST1 step 3.4](images/devices/YOK-SW-DIST1/g04-trunk.png)

**3.5 Shut down the unused ports**

*Why:* Ports that nobody uses are closed, so nobody can plug in a foreign device.

```
interface range fa0/5 - 23 , gi0/2
 shutdown
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range fa0/5 - 23 , gi0/2` | Select several ports at once (fa0/5 - 23 , gi0/2). The next commands apply to all of them. |
| ` shutdown` | Turn these ports **off**. Unused open ports are a security risk. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-SW-DIST1 step 3.5](images/devices/YOK-SW-DIST1/g05-unused.png)

**3.6 Spanning Tree (no loops)**

*Why:* Every department switch has two uplinks (to DIST1 and DIST2) = a loop. Spanning Tree blocks one uplink and opens it automatically if the other one breaks. We choose the root ourselves so traffic flows towards the main router. **Why does one uplink stay orange?** That's STP blocking it, which is normal and correct.

```
spanning-tree mode rapid-pvst
spanning-tree vlan 10,11,12,13 root secondary
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `spanning-tree mode rapid-pvst` | Use Rapid PVST+, the fast version of Spanning Tree (one tree per VLAN). It prevents loops between the redundant cables. |
| `spanning-tree vlan 10,11,12,13 root secondary` | Make this switch the **backup root**: if the root fails, this switch becomes root (priority 28672). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-SW-DIST1 step 3.6](images/devices/YOK-SW-DIST1/g06-stp.png)

**3.7 DHCP Snooping (block fake DHCP servers)**

*Why:* Only the real DHCP server (behind the trusted ports) may give addresses. A student who brings a home router can't give fake addresses.

```
ip dhcp snooping
ip dhcp snooping vlan 10,11,12
no ip dhcp snooping information option
interface range fa0/1 - 4 , fa0/24 , gi0/1
 ip dhcp snooping trust
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip dhcp snooping` | Turn on DHCP Snooping: the switch checks every DHCP message. |
| `ip dhcp snooping vlan 10,11,12` | Do the check in the department VLANs (10,11,12). |
| `no ip dhcp snooping information option` | Don't add "option 82" to DHCP requests. With it, the router relay drops the requests and DHCP fails. |
| `interface range fa0/1 - 4 , fa0/24 , gi0/1` | Select several ports at once (fa0/1 - 4 , fa0/24 , gi0/1). The next commands apply to all of them. |
| ` ip dhcp snooping trust` | These ports are **trusted**: DHCP answers may come from here (the uplinks towards the server, or the server itself). All other ports may only send DHCP requests. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-SW-DIST1 step 3.7](images/devices/YOK-SW-DIST1/g07-snoop.png)

**3.8 Management address of the switch**

*Why:* The switch needs its own IP address so the admin can connect to it with SSH. It lives in the MANAGEMENT VLAN.

```
interface vlan 10
 ip address 192.168.10.241 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.10.254
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface vlan 10` | The switch's own virtual interface in VLAN 10 (MANAGEMENT): its "network card" for management. |
| ` ip address 192.168.10.241 255.255.255.0` | IP address `192.168.10.241`, mask `255.255.255.0`. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `ip default-gateway 192.168.10.254` | Where the switch sends traffic to other networks: the HSRP virtual gateway `192.168.10.254`. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-SW-DIST1 step 3.8](images/devices/YOK-SW-DIST1/g08-mgmt.png)

**3.9 SSH (encrypted remote management)**

*Why:* SSH = encrypted remote login (Telnet sends passwords in clear text). SSH needs a domain name, a user and RSA keys.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 15
 transport input ssh
 login local
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip domain-name spacex.com` | A domain name is required to create the SSH encryption keys. |
| `username admin privilege 15 secret spacexADM1` | Local user `admin` with full rights (privilege 15). Used for SSH, and as backup if the RADIUS server is down. |
| `crypto key generate rsa general-keys modulus 1024` | Create the RSA encryption keys. Without them SSH can't work. You will see "% Generating 1024 bit RSA keys". That's normal. |
| `ip ssh version 2` | Use SSH version 2 (the secure one). |
| `line vty 0 15` | Enter the settings of the **virtual lines** (remote logins, 0 15). |
| ` transport input ssh` | Allow remote login **only with SSH** (encrypted). Telnet (not encrypted) is blocked. |
| ` login local` | Remote login checks the local user `admin`. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

*(The line `% You already have RSA keys…` in the picture appears only because this device had keys before. On a new device you see only `Generating 1024 bit RSA keys … [OK]`.)*

![YOK-SW-DIST1 step 3.9](images/devices/YOK-SW-DIST1/g09-ssh.png)

**4. Save:**

```
end
write memory
```

You must see `[OK]`. **Later, when you come back to this device:** it asks `Password:` → `spacexCON1` (console); then `enable` → `spacexEN1`.

![YOK-SW-DIST1 saved](images/devices/YOK-SW-DIST1/s-save.png)

**5. ✅ Check** (type in `#` mode):

| Type | You should see |
|---|---|
| `show vtp status` | `VTP Operating Mode : Server`, `VTP Domain Name : YOK` |
| `show vlan brief` | your 4 VLANs: 10 MANAGEMENT, 11 SOFTWARE-ENG, 12 AVIONICS, 13 SERVERS |
| `show interfaces trunk` | Fa0/1-4, Fa0/24 and Gig0/1 trunking (only after the other side is configured too) |

<details><summary>📷 Screenshots of these checks (from the tested build)</summary>

![YOK-SW-DIST1 check](images/devices/YOK-SW-DIST1/c01-show_vtp_status.png)

![YOK-SW-DIST1 check](images/devices/YOK-SW-DIST1/c02-show_vlan_brief.png)

![YOK-SW-DIST1 check](images/devices/YOK-SW-DIST1/c03-show_interfaces_trunk.png)

</details>

Then `Ctrl + S`.

#### Device 8 of 29: `YOK-MLS-CORE` (multilayer switch 3560)

**What it is:** Yokneam distribution switch: trunks to all department switches and to R-BKP.

**Its cables (check before you type):**

* `FastEthernet0/1` → `YOK-SW-MGMT` `GigabitEthernet0/2`
* `FastEthernet0/2` → `YOK-SW-SOFT` `GigabitEthernet0/2`
* `FastEthernet0/3` → `YOK-SW-AVIO` `GigabitEthernet0/2`
* `FastEthernet0/4` → `YOK-SW-SRV` `GigabitEthernet0/2`
* `FastEthernet0/24` → `YOK-SW-DIST1` `FastEthernet0/24`
* `GigabitEthernet0/1` → `YOK-R-BKP` `GigabitEthernet0/0`

**1. Open it:** click `YOK-MLS-CORE` → **CLI** tab → click in the black area. The first time you see *"Would you like to enter the initial configuration dialog? [yes/no]:"* → type `no` → `Enter`. Press `Enter` again until you see `Switch>`.

*What the CLI of a brand-new YOK-MLS-CORE shows (boot messages; scroll down to the yes/no question)*:

![YOK-MLS-CORE first boot](images/devices/YOK-MLS-CORE/00-boot.png)

*After you answer `no` and press `Enter`:*

![YOK-MLS-CORE prompt](images/devices/YOK-MLS-CORE/01-prompt.png)

**2. Enter configuration mode:**

```
enable
configure terminal
```

![YOK-MLS-CORE configuration mode](images/devices/YOK-MLS-CORE/02-config-mode.png)

The prompt is now `Switch(config)#`. (On the ASA, `enable` asks for a password: just press `Enter`.)

**3.1 Basic settings: name, passwords, warning banner**

*Why:* Every device gets a **name** (so you know where you are), an **enable password**, a **console password** and a **warning banner**. This is the first thing the examiner checks.

```
hostname YOK-MLS-CORE
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `hostname YOK-MLS-CORE` | Name the device `YOK-MLS-CORE`. The prompt changes to `YOK-MLS-CORE(config)#`, so you always know which device you are on. |
| `no ip domain-lookup` | If you mistype a command, the device would try to look it up as an internet name and freeze for ~30 seconds. This stops that. |
| `enable secret spacexEN1` | Password for the `enable` command. `secret` means it is stored encrypted. |
| `service password-encryption` | Encrypts all the other passwords in the configuration, so nobody can read them on the screen. |
| `banner motd # SpaceX Israel - Authorized access only! #` | Warning message shown to everyone who connects ("authorized access only"). The `#` signs mark the start and end of the text. |
| `line console 0` | Enter the settings of the **console** (the local CLI tab / blue console cable). |
| ` password spacexCON1` | Password needed to open the console. |
| ` login` | Ask for the console password above. |
| ` logging synchronous` | Device messages won't break the line you are typing. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-MLS-CORE step 3.1](images/devices/YOK-MLS-CORE/g01-basic.png)

**3.2 VTP: share the VLANs automatically**

*Why:* Instead of creating the VLANs on 6 switches by hand, we create them **once** on DIST1 (VTP server); every other switch with the same VTP domain + password learns them through the trunks.

```
vtp mode client
vtp domain YOK
vtp password spacexVTP
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `vtp mode client` | This switch is a VTP **client**: it does not create VLANs, it **learns** them from DIST1 through the trunk. |
| `vtp domain YOK` | VTP group name. Only switches with the **same** domain share VLANs. |
| `vtp password spacexVTP` | VTP password, so a foreign switch can't inject or delete VLANs. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-MLS-CORE step 3.2](images/devices/YOK-MLS-CORE/g02-vtp.png)

**3.3 Trunk ports (cables that carry all VLANs)**

*Why:* These ports connect to other switches or to the router. They must carry **all** VLANs, so they are trunks.

```
interface range fa0/1 - 4 , fa0/24 , gi0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range fa0/1 - 4 , fa0/24 , gi0/1` | Select several ports at once (fa0/1 - 4 , fa0/24 , gi0/1). The next commands apply to all of them. |
| ` switchport trunk encapsulation dot1q` | A 3560 multilayer switch must be told the trunk "language": 802.1Q. (2960 switches only know 802.1Q, so they don't need this line.) |
| ` switchport mode trunk` | Make the port(s) a **trunk**: one cable that carries **all** VLANs, each frame marked with its VLAN number (802.1Q tag). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-MLS-CORE step 3.3](images/devices/YOK-MLS-CORE/g03-trunk.png)

**3.4 Shut down the unused ports**

*Why:* Ports that nobody uses are closed, so nobody can plug in a foreign device.

```
interface range fa0/5 - 23 , gi0/2
 shutdown
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range fa0/5 - 23 , gi0/2` | Select several ports at once (fa0/5 - 23 , gi0/2). The next commands apply to all of them. |
| ` shutdown` | Turn these ports **off**. Unused open ports are a security risk. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-MLS-CORE step 3.4](images/devices/YOK-MLS-CORE/g04-unused.png)

**3.5 Spanning Tree (no loops)**

*Why:* Every department switch has two uplinks (to DIST1 and DIST2) = a loop. Spanning Tree blocks one uplink and opens it automatically if the other one breaks. We choose the root ourselves so traffic flows towards the main router. **Why does one uplink stay orange?** That's STP blocking it, which is normal and correct.

```
spanning-tree mode rapid-pvst
spanning-tree vlan 10,11,12,13 root primary
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `spanning-tree mode rapid-pvst` | Use Rapid PVST+, the fast version of Spanning Tree (one tree per VLAN). It prevents loops between the redundant cables. |
| `spanning-tree vlan 10,11,12,13 root primary` | Make this switch the STP **root** (center of the tree) for these VLANs: it gets the lowest priority (24576). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-MLS-CORE step 3.5](images/devices/YOK-MLS-CORE/g05-stp.png)

**3.6 DHCP Snooping (block fake DHCP servers)**

*Why:* Only the real DHCP server (behind the trusted ports) may give addresses. A student who brings a home router can't give fake addresses.

```
ip dhcp snooping
ip dhcp snooping vlan 10,11,12
no ip dhcp snooping information option
interface range fa0/1 - 4 , fa0/24 , gi0/1
 ip dhcp snooping trust
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip dhcp snooping` | Turn on DHCP Snooping: the switch checks every DHCP message. |
| `ip dhcp snooping vlan 10,11,12` | Do the check in the department VLANs (10,11,12). |
| `no ip dhcp snooping information option` | Don't add "option 82" to DHCP requests. With it, the router relay drops the requests and DHCP fails. |
| `interface range fa0/1 - 4 , fa0/24 , gi0/1` | Select several ports at once (fa0/1 - 4 , fa0/24 , gi0/1). The next commands apply to all of them. |
| ` ip dhcp snooping trust` | These ports are **trusted**: DHCP answers may come from here (the uplinks towards the server, or the server itself). All other ports may only send DHCP requests. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-MLS-CORE step 3.6](images/devices/YOK-MLS-CORE/g06-snoop.png)

**3.7 Management address of the switch**

*Why:* The switch needs its own IP address so the admin can connect to it with SSH. It lives in the MANAGEMENT VLAN.

```
interface vlan 10
 ip address 192.168.10.242 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.10.254
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface vlan 10` | The switch's own virtual interface in VLAN 10 (MANAGEMENT): its "network card" for management. |
| ` ip address 192.168.10.242 255.255.255.0` | IP address `192.168.10.242`, mask `255.255.255.0`. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `ip default-gateway 192.168.10.254` | Where the switch sends traffic to other networks: the HSRP virtual gateway `192.168.10.254`. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-MLS-CORE step 3.7](images/devices/YOK-MLS-CORE/g07-mgmt.png)

**3.8 SSH (encrypted remote management)**

*Why:* SSH = encrypted remote login (Telnet sends passwords in clear text). SSH needs a domain name, a user and RSA keys.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 15
 transport input ssh
 login local
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip domain-name spacex.com` | A domain name is required to create the SSH encryption keys. |
| `username admin privilege 15 secret spacexADM1` | Local user `admin` with full rights (privilege 15). Used for SSH, and as backup if the RADIUS server is down. |
| `crypto key generate rsa general-keys modulus 1024` | Create the RSA encryption keys. Without them SSH can't work. You will see "% Generating 1024 bit RSA keys". That's normal. |
| `ip ssh version 2` | Use SSH version 2 (the secure one). |
| `line vty 0 15` | Enter the settings of the **virtual lines** (remote logins, 0 15). |
| ` transport input ssh` | Allow remote login **only with SSH** (encrypted). Telnet (not encrypted) is blocked. |
| ` login local` | Remote login checks the local user `admin`. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

*(The line `% You already have RSA keys…` in the picture appears only because this device had keys before. On a new device you see only `Generating 1024 bit RSA keys … [OK]`.)*

![YOK-MLS-CORE step 3.8](images/devices/YOK-MLS-CORE/g08-ssh.png)

**4. Save:**

```
end
write memory
```

You must see `[OK]`. **Later, when you come back to this device:** it asks `Password:` → `spacexCON1` (console); then `enable` → `spacexEN1`.

![YOK-MLS-CORE saved](images/devices/YOK-MLS-CORE/s-save.png)

**5. ✅ Check** (type in `#` mode):

| Type | You should see |
|---|---|
| `show vtp status` | `Client`, domain `YOK`, `Number of existing VLANs : 9` (the 5 default + your 4: learned from DIST1!) |
| `show spanning-tree vlan 11` | `This bridge is the root` |

<details><summary>📷 Screenshots of these checks (from the tested build)</summary>

![YOK-MLS-CORE check](images/devices/YOK-MLS-CORE/c01-show_vtp_status.png)

![YOK-MLS-CORE check](images/devices/YOK-MLS-CORE/c02-show_spanning-tree_vlan_11.png)

</details>

Then `Ctrl + S`.

#### Device 9 of 29: `YOK-SW-MGMT` (switch 2960)

**What it is:** Yokneam department switch for VLAN 10 MANAGEMENT.

**Its cables (check before you type):**

* `GigabitEthernet0/1` → `YOK-SW-DIST1` `FastEthernet0/1`
* `GigabitEthernet0/2` → `YOK-MLS-CORE` `FastEthernet0/1`
* `FastEthernet0/1` → `YOK-PC1` `FastEthernet0`
* `FastEthernet0/2` → `YOK-PC2` `FastEthernet0`
* `FastEthernet0/3` → `YOK-PC3` `FastEthernet0`

**1. Open it:** click `YOK-SW-MGMT` → **CLI** tab → click in the black area. The first time you see *"Would you like to enter the initial configuration dialog? [yes/no]:"* → type `no` → `Enter`. Press `Enter` again until you see `Switch>`.

*What the CLI of a brand-new YOK-SW-MGMT shows (boot messages; scroll down to the yes/no question)*:

![YOK-SW-MGMT first boot](images/devices/YOK-SW-MGMT/00-boot.png)

*After you answer `no` and press `Enter`:*

![YOK-SW-MGMT prompt](images/devices/YOK-SW-MGMT/01-prompt.png)

**2. Enter configuration mode:**

```
enable
configure terminal
```

![YOK-SW-MGMT configuration mode](images/devices/YOK-SW-MGMT/02-config-mode.png)

The prompt is now `Switch(config)#`. (On the ASA, `enable` asks for a password: just press `Enter`.)

**3.1 Basic settings: name, passwords, warning banner**

*Why:* Every device gets a **name** (so you know where you are), an **enable password**, a **console password** and a **warning banner**. This is the first thing the examiner checks.

```
hostname YOK-SW-MGMT
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `hostname YOK-SW-MGMT` | Name the device `YOK-SW-MGMT`. The prompt changes to `YOK-SW-MGMT(config)#`, so you always know which device you are on. |
| `no ip domain-lookup` | If you mistype a command, the device would try to look it up as an internet name and freeze for ~30 seconds. This stops that. |
| `enable secret spacexEN1` | Password for the `enable` command. `secret` means it is stored encrypted. |
| `service password-encryption` | Encrypts all the other passwords in the configuration, so nobody can read them on the screen. |
| `banner motd # SpaceX Israel - Authorized access only! #` | Warning message shown to everyone who connects ("authorized access only"). The `#` signs mark the start and end of the text. |
| `line console 0` | Enter the settings of the **console** (the local CLI tab / blue console cable). |
| ` password spacexCON1` | Password needed to open the console. |
| ` login` | Ask for the console password above. |
| ` logging synchronous` | Device messages won't break the line you are typing. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-SW-MGMT step 3.1](images/devices/YOK-SW-MGMT/g01-basic.png)

**3.2 VTP: share the VLANs automatically**

*Why:* Instead of creating the VLANs on 6 switches by hand, we create them **once** on DIST1 (VTP server); every other switch with the same VTP domain + password learns them through the trunks.

```
vtp mode client
vtp domain YOK
vtp password spacexVTP
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `vtp mode client` | This switch is a VTP **client**: it does not create VLANs, it **learns** them from DIST1 through the trunk. |
| `vtp domain YOK` | VTP group name. Only switches with the **same** domain share VLANs. |
| `vtp password spacexVTP` | VTP password, so a foreign switch can't inject or delete VLANs. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-SW-MGMT step 3.2](images/devices/YOK-SW-MGMT/g02-vtp.png)

**3.3 Trunk ports (cables that carry all VLANs)**

*Why:* These ports connect to other switches or to the router. They must carry **all** VLANs, so they are trunks.

```
interface range gi0/1 - 2
 switchport mode trunk
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range gi0/1 - 2` | Select several ports at once (gi0/1 - 2). The next commands apply to all of them. |
| ` switchport mode trunk` | Make the port(s) a **trunk**: one cable that carries **all** VLANs, each frame marked with its VLAN number (802.1Q tag). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-SW-MGMT step 3.3](images/devices/YOK-SW-MGMT/g03-trunk.png)

**3.4 Department ports + port security**

*Why:* These are the ports where the PCs (or the server) are connected. Each belongs to **one** VLAN. Port security, PortFast and BPDU Guard protect them.

```
interface range fa0/1 - 3
 switchport mode access
 switchport access vlan 10
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 spanning-tree portfast
 spanning-tree bpduguard enable
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range fa0/1 - 3` | Select several ports at once (fa0/1 - 3). The next commands apply to all of them. |
| ` switchport mode access` | Make the port(s) an **access** port: for one end device in one VLAN. |
| ` switchport access vlan 10` | Put the port(s) in VLAN 10 (MANAGEMENT). |
| ` switchport port-security` | Turn on port security for these ports. |
| ` switchport port-security maximum 2` | At most 2 different devices (MAC addresses) may use the port. |
| ` switchport port-security mac-address sticky` | The switch **learns** the MAC address of the connected PC by itself and remembers it. |
| ` switchport port-security violation shutdown` | If a different device is connected, the port shuts down (err-disabled). |
| ` spanning-tree portfast` | PortFast: the PC port starts working immediately instead of waiting ~30 seconds for STP. |
| ` spanning-tree bpduguard enable` | BPDU Guard: if someone connects a **switch** to this PC port, the port shuts down (protects against loops/attacks). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-SW-MGMT step 3.4](images/devices/YOK-SW-MGMT/g04-access.png)

**3.5 Shut down the unused ports**

*Why:* Ports that nobody uses are closed, so nobody can plug in a foreign device.

```
interface range fa0/4 - 24
 shutdown
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range fa0/4 - 24` | Select several ports at once (fa0/4 - 24). The next commands apply to all of them. |
| ` shutdown` | Turn these ports **off**. Unused open ports are a security risk. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-SW-MGMT step 3.5](images/devices/YOK-SW-MGMT/g05-unused.png)

**3.6 Spanning Tree (no loops)**

*Why:* Every department switch has two uplinks (to DIST1 and DIST2) = a loop. Spanning Tree blocks one uplink and opens it automatically if the other one breaks. We choose the root ourselves so traffic flows towards the main router. **Why does one uplink stay orange?** That's STP blocking it, which is normal and correct.

```
spanning-tree mode rapid-pvst
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `spanning-tree mode rapid-pvst` | Use Rapid PVST+, the fast version of Spanning Tree (one tree per VLAN). It prevents loops between the redundant cables. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-SW-MGMT step 3.6](images/devices/YOK-SW-MGMT/g06-stp.png)

**3.7 DHCP Snooping (block fake DHCP servers)**

*Why:* Only the real DHCP server (behind the trusted ports) may give addresses. A student who brings a home router can't give fake addresses.

```
ip dhcp snooping
ip dhcp snooping vlan 10,11,12
no ip dhcp snooping information option
interface range gi0/1 - 2
 ip dhcp snooping trust
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip dhcp snooping` | Turn on DHCP Snooping: the switch checks every DHCP message. |
| `ip dhcp snooping vlan 10,11,12` | Do the check in the department VLANs (10,11,12). |
| `no ip dhcp snooping information option` | Don't add "option 82" to DHCP requests. With it, the router relay drops the requests and DHCP fails. |
| `interface range gi0/1 - 2` | Select several ports at once (gi0/1 - 2). The next commands apply to all of them. |
| ` ip dhcp snooping trust` | These ports are **trusted**: DHCP answers may come from here (the uplinks towards the server, or the server itself). All other ports may only send DHCP requests. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-SW-MGMT step 3.7](images/devices/YOK-SW-MGMT/g07-snoop.png)

**3.8 Management address of the switch**

*Why:* The switch needs its own IP address so the admin can connect to it with SSH. It lives in the MANAGEMENT VLAN.

```
interface vlan 10
 ip address 192.168.10.243 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.10.254
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface vlan 10` | The switch's own virtual interface in VLAN 10 (MANAGEMENT): its "network card" for management. |
| ` ip address 192.168.10.243 255.255.255.0` | IP address `192.168.10.243`, mask `255.255.255.0`. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `ip default-gateway 192.168.10.254` | Where the switch sends traffic to other networks: the HSRP virtual gateway `192.168.10.254`. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-SW-MGMT step 3.8](images/devices/YOK-SW-MGMT/g08-mgmt.png)

**3.9 SSH (encrypted remote management)**

*Why:* SSH = encrypted remote login (Telnet sends passwords in clear text). SSH needs a domain name, a user and RSA keys.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 15
 transport input ssh
 login local
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip domain-name spacex.com` | A domain name is required to create the SSH encryption keys. |
| `username admin privilege 15 secret spacexADM1` | Local user `admin` with full rights (privilege 15). Used for SSH, and as backup if the RADIUS server is down. |
| `crypto key generate rsa general-keys modulus 1024` | Create the RSA encryption keys. Without them SSH can't work. You will see "% Generating 1024 bit RSA keys". That's normal. |
| `ip ssh version 2` | Use SSH version 2 (the secure one). |
| `line vty 0 15` | Enter the settings of the **virtual lines** (remote logins, 0 15). |
| ` transport input ssh` | Allow remote login **only with SSH** (encrypted). Telnet (not encrypted) is blocked. |
| ` login local` | Remote login checks the local user `admin`. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

*(The line `% You already have RSA keys…` in the picture appears only because this device had keys before. On a new device you see only `Generating 1024 bit RSA keys … [OK]`.)*

![YOK-SW-MGMT step 3.9](images/devices/YOK-SW-MGMT/g09-ssh.png)

**4. Save:**

```
end
write memory
```

You must see `[OK]`. **Later, when you come back to this device:** it asks `Password:` → `spacexCON1` (console); then `enable` → `spacexEN1`.

![YOK-SW-MGMT saved](images/devices/YOK-SW-MGMT/s-save.png)

**5. ✅ Check** (type in `#` mode):

| Type | You should see |
|---|---|
| `show vlan brief` | ports Fa0/1-3 (or Fa0/1 on the server switch) in VLAN 10 |
| `show port-security` | the ports with `Shutdown` action, MaxSecureAddr 2 |

<details><summary>📷 Screenshots of these checks (from the tested build)</summary>

![YOK-SW-MGMT check](images/devices/YOK-SW-MGMT/c01-show_vlan_brief.png)

![YOK-SW-MGMT check](images/devices/YOK-SW-MGMT/c02-show_port-security.png)

</details>

Then `Ctrl + S`.

#### Device 10 of 29: `YOK-SW-SOFT` (switch 2960)

**What it is:** Yokneam department switch for VLAN 11 SOFTWARE-ENG.

**Its cables (check before you type):**

* `GigabitEthernet0/1` → `YOK-SW-DIST1` `FastEthernet0/2`
* `GigabitEthernet0/2` → `YOK-MLS-CORE` `FastEthernet0/2`
* `FastEthernet0/1` → `YOK-PC4` `FastEthernet0`
* `FastEthernet0/2` → `YOK-PC5` `FastEthernet0`
* `FastEthernet0/3` → `YOK-PC6` `FastEthernet0`

**1. Open it:** click `YOK-SW-SOFT` → **CLI** tab → click in the black area. The first time you see *"Would you like to enter the initial configuration dialog? [yes/no]:"* → type `no` → `Enter`. Press `Enter` again until you see `Switch>`.

*What the CLI of a brand-new YOK-SW-SOFT shows (boot messages; scroll down to the yes/no question)*:

![YOK-SW-SOFT first boot](images/devices/YOK-SW-SOFT/00-boot.png)

*After you answer `no` and press `Enter`:*

![YOK-SW-SOFT prompt](images/devices/YOK-SW-SOFT/01-prompt.png)

**2. Enter configuration mode:**

```
enable
configure terminal
```

![YOK-SW-SOFT configuration mode](images/devices/YOK-SW-SOFT/02-config-mode.png)

The prompt is now `Switch(config)#`. (On the ASA, `enable` asks for a password: just press `Enter`.)

**3.1 Basic settings: name, passwords, warning banner**

*Why:* Every device gets a **name** (so you know where you are), an **enable password**, a **console password** and a **warning banner**. This is the first thing the examiner checks.

```
hostname YOK-SW-SOFT
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `hostname YOK-SW-SOFT` | Name the device `YOK-SW-SOFT`. The prompt changes to `YOK-SW-SOFT(config)#`, so you always know which device you are on. |
| `no ip domain-lookup` | If you mistype a command, the device would try to look it up as an internet name and freeze for ~30 seconds. This stops that. |
| `enable secret spacexEN1` | Password for the `enable` command. `secret` means it is stored encrypted. |
| `service password-encryption` | Encrypts all the other passwords in the configuration, so nobody can read them on the screen. |
| `banner motd # SpaceX Israel - Authorized access only! #` | Warning message shown to everyone who connects ("authorized access only"). The `#` signs mark the start and end of the text. |
| `line console 0` | Enter the settings of the **console** (the local CLI tab / blue console cable). |
| ` password spacexCON1` | Password needed to open the console. |
| ` login` | Ask for the console password above. |
| ` logging synchronous` | Device messages won't break the line you are typing. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-SW-SOFT step 3.1](images/devices/YOK-SW-SOFT/g01-basic.png)

**3.2 VTP: share the VLANs automatically**

*Why:* Instead of creating the VLANs on 6 switches by hand, we create them **once** on DIST1 (VTP server); every other switch with the same VTP domain + password learns them through the trunks.

```
vtp mode client
vtp domain YOK
vtp password spacexVTP
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `vtp mode client` | This switch is a VTP **client**: it does not create VLANs, it **learns** them from DIST1 through the trunk. |
| `vtp domain YOK` | VTP group name. Only switches with the **same** domain share VLANs. |
| `vtp password spacexVTP` | VTP password, so a foreign switch can't inject or delete VLANs. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-SW-SOFT step 3.2](images/devices/YOK-SW-SOFT/g02-vtp.png)

**3.3 Trunk ports (cables that carry all VLANs)**

*Why:* These ports connect to other switches or to the router. They must carry **all** VLANs, so they are trunks.

```
interface range gi0/1 - 2
 switchport mode trunk
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range gi0/1 - 2` | Select several ports at once (gi0/1 - 2). The next commands apply to all of them. |
| ` switchport mode trunk` | Make the port(s) a **trunk**: one cable that carries **all** VLANs, each frame marked with its VLAN number (802.1Q tag). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-SW-SOFT step 3.3](images/devices/YOK-SW-SOFT/g03-trunk.png)

**3.4 Department ports + port security**

*Why:* These are the ports where the PCs (or the server) are connected. Each belongs to **one** VLAN. Port security, PortFast and BPDU Guard protect them.

```
interface range fa0/1 - 3
 switchport mode access
 switchport access vlan 11
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 spanning-tree portfast
 spanning-tree bpduguard enable
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range fa0/1 - 3` | Select several ports at once (fa0/1 - 3). The next commands apply to all of them. |
| ` switchport mode access` | Make the port(s) an **access** port: for one end device in one VLAN. |
| ` switchport access vlan 11` | Put the port(s) in VLAN 11 (SOFTWARE-ENG). |
| ` switchport port-security` | Turn on port security for these ports. |
| ` switchport port-security maximum 2` | At most 2 different devices (MAC addresses) may use the port. |
| ` switchport port-security mac-address sticky` | The switch **learns** the MAC address of the connected PC by itself and remembers it. |
| ` switchport port-security violation shutdown` | If a different device is connected, the port shuts down (err-disabled). |
| ` spanning-tree portfast` | PortFast: the PC port starts working immediately instead of waiting ~30 seconds for STP. |
| ` spanning-tree bpduguard enable` | BPDU Guard: if someone connects a **switch** to this PC port, the port shuts down (protects against loops/attacks). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-SW-SOFT step 3.4](images/devices/YOK-SW-SOFT/g04-access.png)

**3.5 Shut down the unused ports**

*Why:* Ports that nobody uses are closed, so nobody can plug in a foreign device.

```
interface range fa0/4 - 24
 shutdown
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range fa0/4 - 24` | Select several ports at once (fa0/4 - 24). The next commands apply to all of them. |
| ` shutdown` | Turn these ports **off**. Unused open ports are a security risk. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-SW-SOFT step 3.5](images/devices/YOK-SW-SOFT/g05-unused.png)

**3.6 Spanning Tree (no loops)**

*Why:* Every department switch has two uplinks (to DIST1 and DIST2) = a loop. Spanning Tree blocks one uplink and opens it automatically if the other one breaks. We choose the root ourselves so traffic flows towards the main router. **Why does one uplink stay orange?** That's STP blocking it, which is normal and correct.

```
spanning-tree mode rapid-pvst
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `spanning-tree mode rapid-pvst` | Use Rapid PVST+, the fast version of Spanning Tree (one tree per VLAN). It prevents loops between the redundant cables. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-SW-SOFT step 3.6](images/devices/YOK-SW-SOFT/g06-stp.png)

**3.7 DHCP Snooping (block fake DHCP servers)**

*Why:* Only the real DHCP server (behind the trusted ports) may give addresses. A student who brings a home router can't give fake addresses.

```
ip dhcp snooping
ip dhcp snooping vlan 10,11,12
no ip dhcp snooping information option
interface range gi0/1 - 2
 ip dhcp snooping trust
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip dhcp snooping` | Turn on DHCP Snooping: the switch checks every DHCP message. |
| `ip dhcp snooping vlan 10,11,12` | Do the check in the department VLANs (10,11,12). |
| `no ip dhcp snooping information option` | Don't add "option 82" to DHCP requests. With it, the router relay drops the requests and DHCP fails. |
| `interface range gi0/1 - 2` | Select several ports at once (gi0/1 - 2). The next commands apply to all of them. |
| ` ip dhcp snooping trust` | These ports are **trusted**: DHCP answers may come from here (the uplinks towards the server, or the server itself). All other ports may only send DHCP requests. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-SW-SOFT step 3.7](images/devices/YOK-SW-SOFT/g07-snoop.png)

**3.8 Management address of the switch**

*Why:* The switch needs its own IP address so the admin can connect to it with SSH. It lives in the MANAGEMENT VLAN.

```
interface vlan 10
 ip address 192.168.10.244 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.10.254
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface vlan 10` | The switch's own virtual interface in VLAN 10 (MANAGEMENT): its "network card" for management. |
| ` ip address 192.168.10.244 255.255.255.0` | IP address `192.168.10.244`, mask `255.255.255.0`. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `ip default-gateway 192.168.10.254` | Where the switch sends traffic to other networks: the HSRP virtual gateway `192.168.10.254`. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-SW-SOFT step 3.8](images/devices/YOK-SW-SOFT/g08-mgmt.png)

**3.9 SSH (encrypted remote management)**

*Why:* SSH = encrypted remote login (Telnet sends passwords in clear text). SSH needs a domain name, a user and RSA keys.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 15
 transport input ssh
 login local
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip domain-name spacex.com` | A domain name is required to create the SSH encryption keys. |
| `username admin privilege 15 secret spacexADM1` | Local user `admin` with full rights (privilege 15). Used for SSH, and as backup if the RADIUS server is down. |
| `crypto key generate rsa general-keys modulus 1024` | Create the RSA encryption keys. Without them SSH can't work. You will see "% Generating 1024 bit RSA keys". That's normal. |
| `ip ssh version 2` | Use SSH version 2 (the secure one). |
| `line vty 0 15` | Enter the settings of the **virtual lines** (remote logins, 0 15). |
| ` transport input ssh` | Allow remote login **only with SSH** (encrypted). Telnet (not encrypted) is blocked. |
| ` login local` | Remote login checks the local user `admin`. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

*(The line `% You already have RSA keys…` in the picture appears only because this device had keys before. On a new device you see only `Generating 1024 bit RSA keys … [OK]`.)*

![YOK-SW-SOFT step 3.9](images/devices/YOK-SW-SOFT/g09-ssh.png)

**4. Save:**

```
end
write memory
```

You must see `[OK]`. **Later, when you come back to this device:** it asks `Password:` → `spacexCON1` (console); then `enable` → `spacexEN1`.

![YOK-SW-SOFT saved](images/devices/YOK-SW-SOFT/s-save.png)

**5. ✅ Check** (type in `#` mode):

| Type | You should see |
|---|---|
| `show vlan brief` | ports Fa0/1-3 (or Fa0/1 on the server switch) in VLAN 11 |
| `show port-security` | the ports with `Shutdown` action, MaxSecureAddr 2 |

<details><summary>📷 Screenshots of these checks (from the tested build)</summary>

![YOK-SW-SOFT check](images/devices/YOK-SW-SOFT/c01-show_vlan_brief.png)

![YOK-SW-SOFT check](images/devices/YOK-SW-SOFT/c02-show_port-security.png)

</details>

Then `Ctrl + S`.

#### Device 11 of 29: `YOK-SW-AVIO` (switch 2960)

**What it is:** Yokneam department switch for VLAN 12 AVIONICS.

**Its cables (check before you type):**

* `GigabitEthernet0/1` → `YOK-SW-DIST1` `FastEthernet0/3`
* `GigabitEthernet0/2` → `YOK-MLS-CORE` `FastEthernet0/3`
* `FastEthernet0/1` → `YOK-PC7` `FastEthernet0`
* `FastEthernet0/2` → `YOK-PC8` `FastEthernet0`
* `FastEthernet0/3` → `YOK-PC9` `FastEthernet0`

**1. Open it:** click `YOK-SW-AVIO` → **CLI** tab → click in the black area. The first time you see *"Would you like to enter the initial configuration dialog? [yes/no]:"* → type `no` → `Enter`. Press `Enter` again until you see `Switch>`.

*What the CLI of a brand-new YOK-SW-AVIO shows (boot messages; scroll down to the yes/no question)*:

![YOK-SW-AVIO first boot](images/devices/YOK-SW-AVIO/00-boot.png)

*After you answer `no` and press `Enter`:*

![YOK-SW-AVIO prompt](images/devices/YOK-SW-AVIO/01-prompt.png)

**2. Enter configuration mode:**

```
enable
configure terminal
```

![YOK-SW-AVIO configuration mode](images/devices/YOK-SW-AVIO/02-config-mode.png)

The prompt is now `Switch(config)#`. (On the ASA, `enable` asks for a password: just press `Enter`.)

**3.1 Basic settings: name, passwords, warning banner**

*Why:* Every device gets a **name** (so you know where you are), an **enable password**, a **console password** and a **warning banner**. This is the first thing the examiner checks.

```
hostname YOK-SW-AVIO
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `hostname YOK-SW-AVIO` | Name the device `YOK-SW-AVIO`. The prompt changes to `YOK-SW-AVIO(config)#`, so you always know which device you are on. |
| `no ip domain-lookup` | If you mistype a command, the device would try to look it up as an internet name and freeze for ~30 seconds. This stops that. |
| `enable secret spacexEN1` | Password for the `enable` command. `secret` means it is stored encrypted. |
| `service password-encryption` | Encrypts all the other passwords in the configuration, so nobody can read them on the screen. |
| `banner motd # SpaceX Israel - Authorized access only! #` | Warning message shown to everyone who connects ("authorized access only"). The `#` signs mark the start and end of the text. |
| `line console 0` | Enter the settings of the **console** (the local CLI tab / blue console cable). |
| ` password spacexCON1` | Password needed to open the console. |
| ` login` | Ask for the console password above. |
| ` logging synchronous` | Device messages won't break the line you are typing. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-SW-AVIO step 3.1](images/devices/YOK-SW-AVIO/g01-basic.png)

**3.2 VTP: share the VLANs automatically**

*Why:* Instead of creating the VLANs on 6 switches by hand, we create them **once** on DIST1 (VTP server); every other switch with the same VTP domain + password learns them through the trunks.

```
vtp mode client
vtp domain YOK
vtp password spacexVTP
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `vtp mode client` | This switch is a VTP **client**: it does not create VLANs, it **learns** them from DIST1 through the trunk. |
| `vtp domain YOK` | VTP group name. Only switches with the **same** domain share VLANs. |
| `vtp password spacexVTP` | VTP password, so a foreign switch can't inject or delete VLANs. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-SW-AVIO step 3.2](images/devices/YOK-SW-AVIO/g02-vtp.png)

**3.3 Trunk ports (cables that carry all VLANs)**

*Why:* These ports connect to other switches or to the router. They must carry **all** VLANs, so they are trunks.

```
interface range gi0/1 - 2
 switchport mode trunk
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range gi0/1 - 2` | Select several ports at once (gi0/1 - 2). The next commands apply to all of them. |
| ` switchport mode trunk` | Make the port(s) a **trunk**: one cable that carries **all** VLANs, each frame marked with its VLAN number (802.1Q tag). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-SW-AVIO step 3.3](images/devices/YOK-SW-AVIO/g03-trunk.png)

**3.4 Department ports + port security**

*Why:* These are the ports where the PCs (or the server) are connected. Each belongs to **one** VLAN. Port security, PortFast and BPDU Guard protect them.

```
interface range fa0/1 - 3
 switchport mode access
 switchport access vlan 12
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 spanning-tree portfast
 spanning-tree bpduguard enable
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range fa0/1 - 3` | Select several ports at once (fa0/1 - 3). The next commands apply to all of them. |
| ` switchport mode access` | Make the port(s) an **access** port: for one end device in one VLAN. |
| ` switchport access vlan 12` | Put the port(s) in VLAN 12 (AVIONICS). |
| ` switchport port-security` | Turn on port security for these ports. |
| ` switchport port-security maximum 2` | At most 2 different devices (MAC addresses) may use the port. |
| ` switchport port-security mac-address sticky` | The switch **learns** the MAC address of the connected PC by itself and remembers it. |
| ` switchport port-security violation shutdown` | If a different device is connected, the port shuts down (err-disabled). |
| ` spanning-tree portfast` | PortFast: the PC port starts working immediately instead of waiting ~30 seconds for STP. |
| ` spanning-tree bpduguard enable` | BPDU Guard: if someone connects a **switch** to this PC port, the port shuts down (protects against loops/attacks). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-SW-AVIO step 3.4](images/devices/YOK-SW-AVIO/g04-access.png)

**3.5 Shut down the unused ports**

*Why:* Ports that nobody uses are closed, so nobody can plug in a foreign device.

```
interface range fa0/4 - 24
 shutdown
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range fa0/4 - 24` | Select several ports at once (fa0/4 - 24). The next commands apply to all of them. |
| ` shutdown` | Turn these ports **off**. Unused open ports are a security risk. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-SW-AVIO step 3.5](images/devices/YOK-SW-AVIO/g05-unused.png)

**3.6 Spanning Tree (no loops)**

*Why:* Every department switch has two uplinks (to DIST1 and DIST2) = a loop. Spanning Tree blocks one uplink and opens it automatically if the other one breaks. We choose the root ourselves so traffic flows towards the main router. **Why does one uplink stay orange?** That's STP blocking it, which is normal and correct.

```
spanning-tree mode rapid-pvst
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `spanning-tree mode rapid-pvst` | Use Rapid PVST+, the fast version of Spanning Tree (one tree per VLAN). It prevents loops between the redundant cables. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-SW-AVIO step 3.6](images/devices/YOK-SW-AVIO/g06-stp.png)

**3.7 DHCP Snooping (block fake DHCP servers)**

*Why:* Only the real DHCP server (behind the trusted ports) may give addresses. A student who brings a home router can't give fake addresses.

```
ip dhcp snooping
ip dhcp snooping vlan 10,11,12
no ip dhcp snooping information option
interface range gi0/1 - 2
 ip dhcp snooping trust
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip dhcp snooping` | Turn on DHCP Snooping: the switch checks every DHCP message. |
| `ip dhcp snooping vlan 10,11,12` | Do the check in the department VLANs (10,11,12). |
| `no ip dhcp snooping information option` | Don't add "option 82" to DHCP requests. With it, the router relay drops the requests and DHCP fails. |
| `interface range gi0/1 - 2` | Select several ports at once (gi0/1 - 2). The next commands apply to all of them. |
| ` ip dhcp snooping trust` | These ports are **trusted**: DHCP answers may come from here (the uplinks towards the server, or the server itself). All other ports may only send DHCP requests. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-SW-AVIO step 3.7](images/devices/YOK-SW-AVIO/g07-snoop.png)

**3.8 Management address of the switch**

*Why:* The switch needs its own IP address so the admin can connect to it with SSH. It lives in the MANAGEMENT VLAN.

```
interface vlan 10
 ip address 192.168.10.245 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.10.254
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface vlan 10` | The switch's own virtual interface in VLAN 10 (MANAGEMENT): its "network card" for management. |
| ` ip address 192.168.10.245 255.255.255.0` | IP address `192.168.10.245`, mask `255.255.255.0`. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `ip default-gateway 192.168.10.254` | Where the switch sends traffic to other networks: the HSRP virtual gateway `192.168.10.254`. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-SW-AVIO step 3.8](images/devices/YOK-SW-AVIO/g08-mgmt.png)

**3.9 SSH (encrypted remote management)**

*Why:* SSH = encrypted remote login (Telnet sends passwords in clear text). SSH needs a domain name, a user and RSA keys.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 15
 transport input ssh
 login local
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip domain-name spacex.com` | A domain name is required to create the SSH encryption keys. |
| `username admin privilege 15 secret spacexADM1` | Local user `admin` with full rights (privilege 15). Used for SSH, and as backup if the RADIUS server is down. |
| `crypto key generate rsa general-keys modulus 1024` | Create the RSA encryption keys. Without them SSH can't work. You will see "% Generating 1024 bit RSA keys". That's normal. |
| `ip ssh version 2` | Use SSH version 2 (the secure one). |
| `line vty 0 15` | Enter the settings of the **virtual lines** (remote logins, 0 15). |
| ` transport input ssh` | Allow remote login **only with SSH** (encrypted). Telnet (not encrypted) is blocked. |
| ` login local` | Remote login checks the local user `admin`. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

*(The line `% You already have RSA keys…` in the picture appears only because this device had keys before. On a new device you see only `Generating 1024 bit RSA keys … [OK]`.)*

![YOK-SW-AVIO step 3.9](images/devices/YOK-SW-AVIO/g09-ssh.png)

**4. Save:**

```
end
write memory
```

You must see `[OK]`. **Later, when you come back to this device:** it asks `Password:` → `spacexCON1` (console); then `enable` → `spacexEN1`.

![YOK-SW-AVIO saved](images/devices/YOK-SW-AVIO/s-save.png)

**5. ✅ Check** (type in `#` mode):

| Type | You should see |
|---|---|
| `show vlan brief` | ports Fa0/1-3 (or Fa0/1 on the server switch) in VLAN 12 |
| `show port-security` | the ports with `Shutdown` action, MaxSecureAddr 2 |

<details><summary>📷 Screenshots of these checks (from the tested build)</summary>

![YOK-SW-AVIO check](images/devices/YOK-SW-AVIO/c01-show_vlan_brief.png)

![YOK-SW-AVIO check](images/devices/YOK-SW-AVIO/c02-show_port-security.png)

</details>

Then `Ctrl + S`.

#### Device 12 of 29: `YOK-SW-SRV` (switch 2960)

**What it is:** Yokneam department switch for VLAN 13 SERVERS.

**Its cables (check before you type):**

* `GigabitEthernet0/1` → `YOK-SW-DIST1` `FastEthernet0/4`
* `GigabitEthernet0/2` → `YOK-MLS-CORE` `FastEthernet0/4`
* `FastEthernet0/1` → `YOK-SRV` `FastEthernet0`

**1. Open it:** click `YOK-SW-SRV` → **CLI** tab → click in the black area. The first time you see *"Would you like to enter the initial configuration dialog? [yes/no]:"* → type `no` → `Enter`. Press `Enter` again until you see `Switch>`.

*What the CLI of a brand-new YOK-SW-SRV shows (boot messages; scroll down to the yes/no question)*:

![YOK-SW-SRV first boot](images/devices/YOK-SW-SRV/00-boot.png)

*After you answer `no` and press `Enter`:*

![YOK-SW-SRV prompt](images/devices/YOK-SW-SRV/01-prompt.png)

**2. Enter configuration mode:**

```
enable
configure terminal
```

![YOK-SW-SRV configuration mode](images/devices/YOK-SW-SRV/02-config-mode.png)

The prompt is now `Switch(config)#`. (On the ASA, `enable` asks for a password: just press `Enter`.)

**3.1 Basic settings: name, passwords, warning banner**

*Why:* Every device gets a **name** (so you know where you are), an **enable password**, a **console password** and a **warning banner**. This is the first thing the examiner checks.

```
hostname YOK-SW-SRV
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `hostname YOK-SW-SRV` | Name the device `YOK-SW-SRV`. The prompt changes to `YOK-SW-SRV(config)#`, so you always know which device you are on. |
| `no ip domain-lookup` | If you mistype a command, the device would try to look it up as an internet name and freeze for ~30 seconds. This stops that. |
| `enable secret spacexEN1` | Password for the `enable` command. `secret` means it is stored encrypted. |
| `service password-encryption` | Encrypts all the other passwords in the configuration, so nobody can read them on the screen. |
| `banner motd # SpaceX Israel - Authorized access only! #` | Warning message shown to everyone who connects ("authorized access only"). The `#` signs mark the start and end of the text. |
| `line console 0` | Enter the settings of the **console** (the local CLI tab / blue console cable). |
| ` password spacexCON1` | Password needed to open the console. |
| ` login` | Ask for the console password above. |
| ` logging synchronous` | Device messages won't break the line you are typing. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-SW-SRV step 3.1](images/devices/YOK-SW-SRV/g01-basic.png)

**3.2 VTP: share the VLANs automatically**

*Why:* Instead of creating the VLANs on 6 switches by hand, we create them **once** on DIST1 (VTP server); every other switch with the same VTP domain + password learns them through the trunks.

```
vtp mode client
vtp domain YOK
vtp password spacexVTP
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `vtp mode client` | This switch is a VTP **client**: it does not create VLANs, it **learns** them from DIST1 through the trunk. |
| `vtp domain YOK` | VTP group name. Only switches with the **same** domain share VLANs. |
| `vtp password spacexVTP` | VTP password, so a foreign switch can't inject or delete VLANs. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-SW-SRV step 3.2](images/devices/YOK-SW-SRV/g02-vtp.png)

**3.3 Trunk ports (cables that carry all VLANs)**

*Why:* These ports connect to other switches or to the router. They must carry **all** VLANs, so they are trunks.

```
interface range gi0/1 - 2
 switchport mode trunk
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range gi0/1 - 2` | Select several ports at once (gi0/1 - 2). The next commands apply to all of them. |
| ` switchport mode trunk` | Make the port(s) a **trunk**: one cable that carries **all** VLANs, each frame marked with its VLAN number (802.1Q tag). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-SW-SRV step 3.3](images/devices/YOK-SW-SRV/g03-trunk.png)

**3.4 Department ports + port security**

*Why:* These are the ports where the PCs (or the server) are connected. Each belongs to **one** VLAN. Port security, PortFast and BPDU Guard protect them.

```
interface range fa0/1
 switchport mode access
 switchport access vlan 13
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 spanning-tree portfast
 spanning-tree bpduguard enable
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range fa0/1` | Select several ports at once (fa0/1). The next commands apply to all of them. |
| ` switchport mode access` | Make the port(s) an **access** port: for one end device in one VLAN. |
| ` switchport access vlan 13` | Put the port(s) in VLAN 13 (SERVERS). |
| ` switchport port-security` | Turn on port security for these ports. |
| ` switchport port-security maximum 2` | At most 2 different devices (MAC addresses) may use the port. |
| ` switchport port-security mac-address sticky` | The switch **learns** the MAC address of the connected PC by itself and remembers it. |
| ` switchport port-security violation shutdown` | If a different device is connected, the port shuts down (err-disabled). |
| ` spanning-tree portfast` | PortFast: the PC port starts working immediately instead of waiting ~30 seconds for STP. |
| ` spanning-tree bpduguard enable` | BPDU Guard: if someone connects a **switch** to this PC port, the port shuts down (protects against loops/attacks). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-SW-SRV step 3.4](images/devices/YOK-SW-SRV/g04-access.png)

**3.5 Shut down the unused ports**

*Why:* Ports that nobody uses are closed, so nobody can plug in a foreign device.

```
interface range fa0/2 - 24
 shutdown
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range fa0/2 - 24` | Select several ports at once (fa0/2 - 24). The next commands apply to all of them. |
| ` shutdown` | Turn these ports **off**. Unused open ports are a security risk. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-SW-SRV step 3.5](images/devices/YOK-SW-SRV/g05-unused.png)

**3.6 Spanning Tree (no loops)**

*Why:* Every department switch has two uplinks (to DIST1 and DIST2) = a loop. Spanning Tree blocks one uplink and opens it automatically if the other one breaks. We choose the root ourselves so traffic flows towards the main router. **Why does one uplink stay orange?** That's STP blocking it, which is normal and correct.

```
spanning-tree mode rapid-pvst
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `spanning-tree mode rapid-pvst` | Use Rapid PVST+, the fast version of Spanning Tree (one tree per VLAN). It prevents loops between the redundant cables. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-SW-SRV step 3.6](images/devices/YOK-SW-SRV/g06-stp.png)

**3.7 DHCP Snooping (block fake DHCP servers)**

*Why:* Only the real DHCP server (behind the trusted ports) may give addresses. A student who brings a home router can't give fake addresses.

```
ip dhcp snooping
ip dhcp snooping vlan 10,11,12
no ip dhcp snooping information option
interface range gi0/1 - 2 , fa0/1
 ip dhcp snooping trust
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip dhcp snooping` | Turn on DHCP Snooping: the switch checks every DHCP message. |
| `ip dhcp snooping vlan 10,11,12` | Do the check in the department VLANs (10,11,12). |
| `no ip dhcp snooping information option` | Don't add "option 82" to DHCP requests. With it, the router relay drops the requests and DHCP fails. |
| `interface range gi0/1 - 2 , fa0/1` | Select several ports at once (gi0/1 - 2 , fa0/1). The next commands apply to all of them. |
| ` ip dhcp snooping trust` | These ports are **trusted**: DHCP answers may come from here (the uplinks towards the server, or the server itself). All other ports may only send DHCP requests. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-SW-SRV step 3.7](images/devices/YOK-SW-SRV/g07-snoop.png)

**3.8 Management address of the switch**

*Why:* The switch needs its own IP address so the admin can connect to it with SSH. It lives in the MANAGEMENT VLAN.

```
interface vlan 10
 ip address 192.168.10.246 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.10.254
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface vlan 10` | The switch's own virtual interface in VLAN 10 (MANAGEMENT): its "network card" for management. |
| ` ip address 192.168.10.246 255.255.255.0` | IP address `192.168.10.246`, mask `255.255.255.0`. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `ip default-gateway 192.168.10.254` | Where the switch sends traffic to other networks: the HSRP virtual gateway `192.168.10.254`. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-SW-SRV step 3.8](images/devices/YOK-SW-SRV/g08-mgmt.png)

**3.9 SSH (encrypted remote management)**

*Why:* SSH = encrypted remote login (Telnet sends passwords in clear text). SSH needs a domain name, a user and RSA keys.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 15
 transport input ssh
 login local
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip domain-name spacex.com` | A domain name is required to create the SSH encryption keys. |
| `username admin privilege 15 secret spacexADM1` | Local user `admin` with full rights (privilege 15). Used for SSH, and as backup if the RADIUS server is down. |
| `crypto key generate rsa general-keys modulus 1024` | Create the RSA encryption keys. Without them SSH can't work. You will see "% Generating 1024 bit RSA keys". That's normal. |
| `ip ssh version 2` | Use SSH version 2 (the secure one). |
| `line vty 0 15` | Enter the settings of the **virtual lines** (remote logins, 0 15). |
| ` transport input ssh` | Allow remote login **only with SSH** (encrypted). Telnet (not encrypted) is blocked. |
| ` login local` | Remote login checks the local user `admin`. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

*(The line `% You already have RSA keys…` in the picture appears only because this device had keys before. On a new device you see only `Generating 1024 bit RSA keys … [OK]`.)*

![YOK-SW-SRV step 3.9](images/devices/YOK-SW-SRV/g09-ssh.png)

**4. Save:**

```
end
write memory
```

You must see `[OK]`. **Later, when you come back to this device:** it asks `Password:` → `spacexCON1` (console); then `enable` → `spacexEN1`.

![YOK-SW-SRV saved](images/devices/YOK-SW-SRV/s-save.png)

**5. ✅ Check** (type in `#` mode):

| Type | You should see |
|---|---|
| `show vlan brief` | ports Fa0/1-3 (or Fa0/1 on the server switch) in VLAN 13 |
| `show port-security` | the ports with `Shutdown` action, MaxSecureAddr 2 |

<details><summary>📷 Screenshots of these checks (from the tested build)</summary>

![YOK-SW-SRV check](images/devices/YOK-SW-SRV/c01-show_vlan_brief.png)

![YOK-SW-SRV check](images/devices/YOK-SW-SRV/c02-show_port-security.png)

</details>

Then `Ctrl + S`.

### Mitzpe Ramon switches

#### Device 13 of 29: `MR-SW-DIST1` (switch 2960)

**What it is:** Mitzpe Ramon distribution switch: trunks to all department switches and to R-MAIN.

**Its cables (check before you type):**

* `FastEthernet0/1` → `MR-SW-MGMT` `GigabitEthernet0/1`
* `FastEthernet0/2` → `MR-SW-GROUND` `GigabitEthernet0/1`
* `FastEthernet0/3` → `MR-SW-SAT` `GigabitEthernet0/1`
* `FastEthernet0/4` → `MR-SW-SRV` `GigabitEthernet0/1`
* `FastEthernet0/24` → `MR-SW-DIST2` `FastEthernet0/24`
* `GigabitEthernet0/1` → `MR-R-MAIN` `GigabitEthernet0/0`

**1. Open it:** click `MR-SW-DIST1` → **CLI** tab → click in the black area. The first time you see *"Would you like to enter the initial configuration dialog? [yes/no]:"* → type `no` → `Enter`. Press `Enter` again until you see `Switch>`.

*What the CLI of a brand-new MR-SW-DIST1 shows (boot messages; scroll down to the yes/no question)*:

![MR-SW-DIST1 first boot](images/devices/MR-SW-DIST1/00-boot.png)

*After you answer `no` and press `Enter`:*

![MR-SW-DIST1 prompt](images/devices/MR-SW-DIST1/01-prompt.png)

**2. Enter configuration mode:**

```
enable
configure terminal
```

![MR-SW-DIST1 configuration mode](images/devices/MR-SW-DIST1/02-config-mode.png)

The prompt is now `Switch(config)#`. (On the ASA, `enable` asks for a password: just press `Enter`.)

**3.1 Basic settings: name, passwords, warning banner**

*Why:* Every device gets a **name** (so you know where you are), an **enable password**, a **console password** and a **warning banner**. This is the first thing the examiner checks.

```
hostname MR-SW-DIST1
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `hostname MR-SW-DIST1` | Name the device `MR-SW-DIST1`. The prompt changes to `MR-SW-DIST1(config)#`, so you always know which device you are on. |
| `no ip domain-lookup` | If you mistype a command, the device would try to look it up as an internet name and freeze for ~30 seconds. This stops that. |
| `enable secret spacexEN1` | Password for the `enable` command. `secret` means it is stored encrypted. |
| `service password-encryption` | Encrypts all the other passwords in the configuration, so nobody can read them on the screen. |
| `banner motd # SpaceX Israel - Authorized access only! #` | Warning message shown to everyone who connects ("authorized access only"). The `#` signs mark the start and end of the text. |
| `line console 0` | Enter the settings of the **console** (the local CLI tab / blue console cable). |
| ` password spacexCON1` | Password needed to open the console. |
| ` login` | Ask for the console password above. |
| ` logging synchronous` | Device messages won't break the line you are typing. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-DIST1 step 3.1](images/devices/MR-SW-DIST1/g01-basic.png)

**3.2 VTP: share the VLANs automatically**

*Why:* Instead of creating the VLANs on 6 switches by hand, we create them **once** on DIST1 (VTP server); every other switch with the same VTP domain + password learns them through the trunks.

```
vtp mode server
vtp domain MR
vtp password spacexVTP
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `vtp mode server` | This switch is the VTP **server**: VLANs are created here and sent to all the other switches. |
| `vtp domain MR` | VTP group name. Only switches with the **same** domain share VLANs. |
| `vtp password spacexVTP` | VTP password, so a foreign switch can't inject or delete VLANs. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-DIST1 step 3.2](images/devices/MR-SW-DIST1/g02-vtp.png)

**3.3 Create the VLANs**

*Why:* Each department gets its own VLAN (180 MANAGEMENT, 190 GROUND-STATION, 200 SATELLITE-CTRL, 210 SERVERS). Devices in different VLANs can only talk through a router, which gives security and less broadcast traffic.

```
vlan 180
 name MANAGEMENT
 exit
vlan 190
 name GROUND-STATION
 exit
vlan 200
 name SATELLITE-CTRL
 exit
vlan 210
 name SERVERS
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `vlan 180` | Create VLAN 180 (MANAGEMENT). |
| ` name MANAGEMENT` | Give the VLAN a name. You will see it in `show vlan brief`. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `vlan 190` | Create VLAN 190 (GROUND-STATION). |
| ` name GROUND-STATION` | Give the VLAN a name. You will see it in `show vlan brief`. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `vlan 200` | Create VLAN 200 (SATELLITE-CTRL). |
| ` name SATELLITE-CTRL` | Give the VLAN a name. You will see it in `show vlan brief`. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `vlan 210` | Create VLAN 210 (SERVERS). |
| ` name SERVERS` | Give the VLAN a name. You will see it in `show vlan brief`. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-DIST1 step 3.3](images/devices/MR-SW-DIST1/g03-vlans.png)

**3.4 Trunk ports (cables that carry all VLANs)**

*Why:* These ports connect to other switches or to the router. They must carry **all** VLANs, so they are trunks.

```
interface range fa0/1 - 4 , fa0/24 , gi0/1
 switchport mode trunk
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range fa0/1 - 4 , fa0/24 , gi0/1` | Select several ports at once (fa0/1 - 4 , fa0/24 , gi0/1). The next commands apply to all of them. |
| ` switchport mode trunk` | Make the port(s) a **trunk**: one cable that carries **all** VLANs, each frame marked with its VLAN number (802.1Q tag). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-DIST1 step 3.4](images/devices/MR-SW-DIST1/g04-trunk.png)

**3.5 Shut down the unused ports**

*Why:* Ports that nobody uses are closed, so nobody can plug in a foreign device.

```
interface range fa0/5 - 23 , gi0/2
 shutdown
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range fa0/5 - 23 , gi0/2` | Select several ports at once (fa0/5 - 23 , gi0/2). The next commands apply to all of them. |
| ` shutdown` | Turn these ports **off**. Unused open ports are a security risk. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-DIST1 step 3.5](images/devices/MR-SW-DIST1/g05-unused.png)

**3.6 Spanning Tree (no loops)**

*Why:* Every department switch has two uplinks (to DIST1 and DIST2) = a loop. Spanning Tree blocks one uplink and opens it automatically if the other one breaks. We choose the root ourselves so traffic flows towards the main router. **Why does one uplink stay orange?** That's STP blocking it, which is normal and correct.

```
spanning-tree mode rapid-pvst
spanning-tree vlan 180,190,200,210 root primary
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `spanning-tree mode rapid-pvst` | Use Rapid PVST+, the fast version of Spanning Tree (one tree per VLAN). It prevents loops between the redundant cables. |
| `spanning-tree vlan 180,190,200,210 root primary` | Make this switch the STP **root** (center of the tree) for these VLANs: it gets the lowest priority (24576). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-DIST1 step 3.6](images/devices/MR-SW-DIST1/g06-stp.png)

**3.7 DHCP Snooping (block fake DHCP servers)**

*Why:* Only the real DHCP server (behind the trusted ports) may give addresses. A student who brings a home router can't give fake addresses.

```
ip dhcp snooping
ip dhcp snooping vlan 180,190,200
no ip dhcp snooping information option
interface range fa0/1 - 4 , fa0/24 , gi0/1
 ip dhcp snooping trust
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip dhcp snooping` | Turn on DHCP Snooping: the switch checks every DHCP message. |
| `ip dhcp snooping vlan 180,190,200` | Do the check in the department VLANs (180,190,200). |
| `no ip dhcp snooping information option` | Don't add "option 82" to DHCP requests. With it, the router relay drops the requests and DHCP fails. |
| `interface range fa0/1 - 4 , fa0/24 , gi0/1` | Select several ports at once (fa0/1 - 4 , fa0/24 , gi0/1). The next commands apply to all of them. |
| ` ip dhcp snooping trust` | These ports are **trusted**: DHCP answers may come from here (the uplinks towards the server, or the server itself). All other ports may only send DHCP requests. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-DIST1 step 3.7](images/devices/MR-SW-DIST1/g07-snoop.png)

**3.8 Management address of the switch**

*Why:* The switch needs its own IP address so the admin can connect to it with SSH. It lives in the MANAGEMENT VLAN.

```
interface vlan 180
 ip address 192.168.180.241 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.180.254
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface vlan 180` | The switch's own virtual interface in VLAN 180 (MANAGEMENT): its "network card" for management. |
| ` ip address 192.168.180.241 255.255.255.0` | IP address `192.168.180.241`, mask `255.255.255.0`. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `ip default-gateway 192.168.180.254` | Where the switch sends traffic to other networks: the HSRP virtual gateway `192.168.180.254`. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-DIST1 step 3.8](images/devices/MR-SW-DIST1/g08-mgmt.png)

**3.9 SSH (encrypted remote management)**

*Why:* SSH = encrypted remote login (Telnet sends passwords in clear text). SSH needs a domain name, a user and RSA keys.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 15
 transport input ssh
 login local
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip domain-name spacex.com` | A domain name is required to create the SSH encryption keys. |
| `username admin privilege 15 secret spacexADM1` | Local user `admin` with full rights (privilege 15). Used for SSH, and as backup if the RADIUS server is down. |
| `crypto key generate rsa general-keys modulus 1024` | Create the RSA encryption keys. Without them SSH can't work. You will see "% Generating 1024 bit RSA keys". That's normal. |
| `ip ssh version 2` | Use SSH version 2 (the secure one). |
| `line vty 0 15` | Enter the settings of the **virtual lines** (remote logins, 0 15). |
| ` transport input ssh` | Allow remote login **only with SSH** (encrypted). Telnet (not encrypted) is blocked. |
| ` login local` | Remote login checks the local user `admin`. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

*(The line `% You already have RSA keys…` in the picture appears only because this device had keys before. On a new device you see only `Generating 1024 bit RSA keys … [OK]`.)*

![MR-SW-DIST1 step 3.9](images/devices/MR-SW-DIST1/g09-ssh.png)

**4. Save:**

```
end
write memory
```

You must see `[OK]`. **Later, when you come back to this device:** it asks `Password:` → `spacexCON1` (console); then `enable` → `spacexEN1`.

![MR-SW-DIST1 saved](images/devices/MR-SW-DIST1/s-save.png)

**5. ✅ Check** (type in `#` mode):

| Type | You should see |
|---|---|
| `show vtp status` | `VTP Operating Mode : Server`, `VTP Domain Name : MR` |
| `show vlan brief` | your 4 VLANs: 180 MANAGEMENT, 190 GROUND-STATION, 200 SATELLITE-CTRL, 210 SERVERS |
| `show interfaces trunk` | Fa0/1-4, Fa0/24 and Gig0/1 trunking (only after the other side is configured too) |

<details><summary>📷 Screenshots of these checks (from the tested build)</summary>

![MR-SW-DIST1 check](images/devices/MR-SW-DIST1/c01-show_vtp_status.png)

![MR-SW-DIST1 check](images/devices/MR-SW-DIST1/c02-show_vlan_brief.png)

![MR-SW-DIST1 check](images/devices/MR-SW-DIST1/c03-show_interfaces_trunk.png)

</details>

Then `Ctrl + S`.

#### Device 14 of 29: `MR-SW-DIST2` (switch 2960)

**What it is:** Mitzpe Ramon distribution switch: trunks to all department switches and to R-BKP.

**Its cables (check before you type):**

* `FastEthernet0/1` → `MR-SW-MGMT` `GigabitEthernet0/2`
* `FastEthernet0/2` → `MR-SW-GROUND` `GigabitEthernet0/2`
* `FastEthernet0/3` → `MR-SW-SAT` `GigabitEthernet0/2`
* `FastEthernet0/4` → `MR-SW-SRV` `GigabitEthernet0/2`
* `FastEthernet0/24` → `MR-SW-DIST1` `FastEthernet0/24`
* `GigabitEthernet0/1` → `MR-R-BKP` `GigabitEthernet0/0`

**1. Open it:** click `MR-SW-DIST2` → **CLI** tab → click in the black area. The first time you see *"Would you like to enter the initial configuration dialog? [yes/no]:"* → type `no` → `Enter`. Press `Enter` again until you see `Switch>`.

*What the CLI of a brand-new MR-SW-DIST2 shows (boot messages; scroll down to the yes/no question)*:

![MR-SW-DIST2 first boot](images/devices/MR-SW-DIST2/00-boot.png)

*After you answer `no` and press `Enter`:*

![MR-SW-DIST2 prompt](images/devices/MR-SW-DIST2/01-prompt.png)

**2. Enter configuration mode:**

```
enable
configure terminal
```

![MR-SW-DIST2 configuration mode](images/devices/MR-SW-DIST2/02-config-mode.png)

The prompt is now `Switch(config)#`. (On the ASA, `enable` asks for a password: just press `Enter`.)

**3.1 Basic settings: name, passwords, warning banner**

*Why:* Every device gets a **name** (so you know where you are), an **enable password**, a **console password** and a **warning banner**. This is the first thing the examiner checks.

```
hostname MR-SW-DIST2
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `hostname MR-SW-DIST2` | Name the device `MR-SW-DIST2`. The prompt changes to `MR-SW-DIST2(config)#`, so you always know which device you are on. |
| `no ip domain-lookup` | If you mistype a command, the device would try to look it up as an internet name and freeze for ~30 seconds. This stops that. |
| `enable secret spacexEN1` | Password for the `enable` command. `secret` means it is stored encrypted. |
| `service password-encryption` | Encrypts all the other passwords in the configuration, so nobody can read them on the screen. |
| `banner motd # SpaceX Israel - Authorized access only! #` | Warning message shown to everyone who connects ("authorized access only"). The `#` signs mark the start and end of the text. |
| `line console 0` | Enter the settings of the **console** (the local CLI tab / blue console cable). |
| ` password spacexCON1` | Password needed to open the console. |
| ` login` | Ask for the console password above. |
| ` logging synchronous` | Device messages won't break the line you are typing. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-DIST2 step 3.1](images/devices/MR-SW-DIST2/g01-basic.png)

**3.2 VTP: share the VLANs automatically**

*Why:* Instead of creating the VLANs on 6 switches by hand, we create them **once** on DIST1 (VTP server); every other switch with the same VTP domain + password learns them through the trunks.

```
vtp mode client
vtp domain MR
vtp password spacexVTP
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `vtp mode client` | This switch is a VTP **client**: it does not create VLANs, it **learns** them from DIST1 through the trunk. |
| `vtp domain MR` | VTP group name. Only switches with the **same** domain share VLANs. |
| `vtp password spacexVTP` | VTP password, so a foreign switch can't inject or delete VLANs. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-DIST2 step 3.2](images/devices/MR-SW-DIST2/g02-vtp.png)

**3.3 Trunk ports (cables that carry all VLANs)**

*Why:* These ports connect to other switches or to the router. They must carry **all** VLANs, so they are trunks.

```
interface range fa0/1 - 4 , fa0/24 , gi0/1
 switchport mode trunk
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range fa0/1 - 4 , fa0/24 , gi0/1` | Select several ports at once (fa0/1 - 4 , fa0/24 , gi0/1). The next commands apply to all of them. |
| ` switchport mode trunk` | Make the port(s) a **trunk**: one cable that carries **all** VLANs, each frame marked with its VLAN number (802.1Q tag). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-DIST2 step 3.3](images/devices/MR-SW-DIST2/g03-trunk.png)

**3.4 Shut down the unused ports**

*Why:* Ports that nobody uses are closed, so nobody can plug in a foreign device.

```
interface range fa0/5 - 23 , gi0/2
 shutdown
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range fa0/5 - 23 , gi0/2` | Select several ports at once (fa0/5 - 23 , gi0/2). The next commands apply to all of them. |
| ` shutdown` | Turn these ports **off**. Unused open ports are a security risk. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-DIST2 step 3.4](images/devices/MR-SW-DIST2/g04-unused.png)

**3.5 Spanning Tree (no loops)**

*Why:* Every department switch has two uplinks (to DIST1 and DIST2) = a loop. Spanning Tree blocks one uplink and opens it automatically if the other one breaks. We choose the root ourselves so traffic flows towards the main router. **Why does one uplink stay orange?** That's STP blocking it, which is normal and correct.

```
spanning-tree mode rapid-pvst
spanning-tree vlan 180,190,200,210 root secondary
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `spanning-tree mode rapid-pvst` | Use Rapid PVST+, the fast version of Spanning Tree (one tree per VLAN). It prevents loops between the redundant cables. |
| `spanning-tree vlan 180,190,200,210 root secondary` | Make this switch the **backup root**: if the root fails, this switch becomes root (priority 28672). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-DIST2 step 3.5](images/devices/MR-SW-DIST2/g05-stp.png)

**3.6 DHCP Snooping (block fake DHCP servers)**

*Why:* Only the real DHCP server (behind the trusted ports) may give addresses. A student who brings a home router can't give fake addresses.

```
ip dhcp snooping
ip dhcp snooping vlan 180,190,200
no ip dhcp snooping information option
interface range fa0/1 - 4 , fa0/24 , gi0/1
 ip dhcp snooping trust
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip dhcp snooping` | Turn on DHCP Snooping: the switch checks every DHCP message. |
| `ip dhcp snooping vlan 180,190,200` | Do the check in the department VLANs (180,190,200). |
| `no ip dhcp snooping information option` | Don't add "option 82" to DHCP requests. With it, the router relay drops the requests and DHCP fails. |
| `interface range fa0/1 - 4 , fa0/24 , gi0/1` | Select several ports at once (fa0/1 - 4 , fa0/24 , gi0/1). The next commands apply to all of them. |
| ` ip dhcp snooping trust` | These ports are **trusted**: DHCP answers may come from here (the uplinks towards the server, or the server itself). All other ports may only send DHCP requests. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-DIST2 step 3.6](images/devices/MR-SW-DIST2/g06-snoop.png)

**3.7 Management address of the switch**

*Why:* The switch needs its own IP address so the admin can connect to it with SSH. It lives in the MANAGEMENT VLAN.

```
interface vlan 180
 ip address 192.168.180.242 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.180.254
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface vlan 180` | The switch's own virtual interface in VLAN 180 (MANAGEMENT): its "network card" for management. |
| ` ip address 192.168.180.242 255.255.255.0` | IP address `192.168.180.242`, mask `255.255.255.0`. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `ip default-gateway 192.168.180.254` | Where the switch sends traffic to other networks: the HSRP virtual gateway `192.168.180.254`. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-DIST2 step 3.7](images/devices/MR-SW-DIST2/g07-mgmt.png)

**3.8 SSH (encrypted remote management)**

*Why:* SSH = encrypted remote login (Telnet sends passwords in clear text). SSH needs a domain name, a user and RSA keys.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 15
 transport input ssh
 login local
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip domain-name spacex.com` | A domain name is required to create the SSH encryption keys. |
| `username admin privilege 15 secret spacexADM1` | Local user `admin` with full rights (privilege 15). Used for SSH, and as backup if the RADIUS server is down. |
| `crypto key generate rsa general-keys modulus 1024` | Create the RSA encryption keys. Without them SSH can't work. You will see "% Generating 1024 bit RSA keys". That's normal. |
| `ip ssh version 2` | Use SSH version 2 (the secure one). |
| `line vty 0 15` | Enter the settings of the **virtual lines** (remote logins, 0 15). |
| ` transport input ssh` | Allow remote login **only with SSH** (encrypted). Telnet (not encrypted) is blocked. |
| ` login local` | Remote login checks the local user `admin`. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

*(The line `% You already have RSA keys…` in the picture appears only because this device had keys before. On a new device you see only `Generating 1024 bit RSA keys … [OK]`.)*

![MR-SW-DIST2 step 3.8](images/devices/MR-SW-DIST2/g08-ssh.png)

**4. Save:**

```
end
write memory
```

You must see `[OK]`. **Later, when you come back to this device:** it asks `Password:` → `spacexCON1` (console); then `enable` → `spacexEN1`.

![MR-SW-DIST2 saved](images/devices/MR-SW-DIST2/s-save.png)

**5. ✅ Check** (type in `#` mode):

| Type | You should see |
|---|---|
| `show vtp status` | `Client`, domain `MR`, `Number of existing VLANs : 9` (the 5 default + your 4: learned from DIST1!) |
| `show spanning-tree vlan 190` | the Root ID is DIST1's (this switch is not root; it would become root if DIST1 fails) |

<details><summary>📷 Screenshots of these checks (from the tested build)</summary>

![MR-SW-DIST2 check](images/devices/MR-SW-DIST2/c01-show_vtp_status.png)

![MR-SW-DIST2 check](images/devices/MR-SW-DIST2/c02-show_spanning-tree_vlan_190.png)

</details>

Then `Ctrl + S`.

#### Device 15 of 29: `MR-SW-MGMT` (switch 2960)

**What it is:** Mitzpe Ramon department switch for VLAN 180 MANAGEMENT.

**Its cables (check before you type):**

* `GigabitEthernet0/1` → `MR-SW-DIST1` `FastEthernet0/1`
* `GigabitEthernet0/2` → `MR-SW-DIST2` `FastEthernet0/1`
* `FastEthernet0/1` → `MR-PC1` `FastEthernet0`
* `FastEthernet0/2` → `MR-PC2` `FastEthernet0`
* `FastEthernet0/3` → `MR-PC3` `FastEthernet0`

**1. Open it:** click `MR-SW-MGMT` → **CLI** tab → click in the black area. The first time you see *"Would you like to enter the initial configuration dialog? [yes/no]:"* → type `no` → `Enter`. Press `Enter` again until you see `Switch>`.

*What the CLI of a brand-new MR-SW-MGMT shows (boot messages; scroll down to the yes/no question)*:

![MR-SW-MGMT first boot](images/devices/MR-SW-MGMT/00-boot.png)

*After you answer `no` and press `Enter`:*

![MR-SW-MGMT prompt](images/devices/MR-SW-MGMT/01-prompt.png)

**2. Enter configuration mode:**

```
enable
configure terminal
```

![MR-SW-MGMT configuration mode](images/devices/MR-SW-MGMT/02-config-mode.png)

The prompt is now `Switch(config)#`. (On the ASA, `enable` asks for a password: just press `Enter`.)

**3.1 Basic settings: name, passwords, warning banner**

*Why:* Every device gets a **name** (so you know where you are), an **enable password**, a **console password** and a **warning banner**. This is the first thing the examiner checks.

```
hostname MR-SW-MGMT
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `hostname MR-SW-MGMT` | Name the device `MR-SW-MGMT`. The prompt changes to `MR-SW-MGMT(config)#`, so you always know which device you are on. |
| `no ip domain-lookup` | If you mistype a command, the device would try to look it up as an internet name and freeze for ~30 seconds. This stops that. |
| `enable secret spacexEN1` | Password for the `enable` command. `secret` means it is stored encrypted. |
| `service password-encryption` | Encrypts all the other passwords in the configuration, so nobody can read them on the screen. |
| `banner motd # SpaceX Israel - Authorized access only! #` | Warning message shown to everyone who connects ("authorized access only"). The `#` signs mark the start and end of the text. |
| `line console 0` | Enter the settings of the **console** (the local CLI tab / blue console cable). |
| ` password spacexCON1` | Password needed to open the console. |
| ` login` | Ask for the console password above. |
| ` logging synchronous` | Device messages won't break the line you are typing. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-MGMT step 3.1](images/devices/MR-SW-MGMT/g01-basic.png)

**3.2 VTP: share the VLANs automatically**

*Why:* Instead of creating the VLANs on 6 switches by hand, we create them **once** on DIST1 (VTP server); every other switch with the same VTP domain + password learns them through the trunks.

```
vtp mode client
vtp domain MR
vtp password spacexVTP
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `vtp mode client` | This switch is a VTP **client**: it does not create VLANs, it **learns** them from DIST1 through the trunk. |
| `vtp domain MR` | VTP group name. Only switches with the **same** domain share VLANs. |
| `vtp password spacexVTP` | VTP password, so a foreign switch can't inject or delete VLANs. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-MGMT step 3.2](images/devices/MR-SW-MGMT/g02-vtp.png)

**3.3 Trunk ports (cables that carry all VLANs)**

*Why:* These ports connect to other switches or to the router. They must carry **all** VLANs, so they are trunks.

```
interface range gi0/1 - 2
 switchport mode trunk
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range gi0/1 - 2` | Select several ports at once (gi0/1 - 2). The next commands apply to all of them. |
| ` switchport mode trunk` | Make the port(s) a **trunk**: one cable that carries **all** VLANs, each frame marked with its VLAN number (802.1Q tag). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-MGMT step 3.3](images/devices/MR-SW-MGMT/g03-trunk.png)

**3.4 Department ports + port security**

*Why:* These are the ports where the PCs (or the server) are connected. Each belongs to **one** VLAN. Port security, PortFast and BPDU Guard protect them.

```
interface range fa0/1 - 3
 switchport mode access
 switchport access vlan 180
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 spanning-tree portfast
 spanning-tree bpduguard enable
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range fa0/1 - 3` | Select several ports at once (fa0/1 - 3). The next commands apply to all of them. |
| ` switchport mode access` | Make the port(s) an **access** port: for one end device in one VLAN. |
| ` switchport access vlan 180` | Put the port(s) in VLAN 180 (MANAGEMENT). |
| ` switchport port-security` | Turn on port security for these ports. |
| ` switchport port-security maximum 2` | At most 2 different devices (MAC addresses) may use the port. |
| ` switchport port-security mac-address sticky` | The switch **learns** the MAC address of the connected PC by itself and remembers it. |
| ` switchport port-security violation shutdown` | If a different device is connected, the port shuts down (err-disabled). |
| ` spanning-tree portfast` | PortFast: the PC port starts working immediately instead of waiting ~30 seconds for STP. |
| ` spanning-tree bpduguard enable` | BPDU Guard: if someone connects a **switch** to this PC port, the port shuts down (protects against loops/attacks). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-MGMT step 3.4](images/devices/MR-SW-MGMT/g04-access.png)

**3.5 Shut down the unused ports**

*Why:* Ports that nobody uses are closed, so nobody can plug in a foreign device.

```
interface range fa0/4 - 24
 shutdown
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range fa0/4 - 24` | Select several ports at once (fa0/4 - 24). The next commands apply to all of them. |
| ` shutdown` | Turn these ports **off**. Unused open ports are a security risk. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-MGMT step 3.5](images/devices/MR-SW-MGMT/g05-unused.png)

**3.6 Spanning Tree (no loops)**

*Why:* Every department switch has two uplinks (to DIST1 and DIST2) = a loop. Spanning Tree blocks one uplink and opens it automatically if the other one breaks. We choose the root ourselves so traffic flows towards the main router. **Why does one uplink stay orange?** That's STP blocking it, which is normal and correct.

```
spanning-tree mode rapid-pvst
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `spanning-tree mode rapid-pvst` | Use Rapid PVST+, the fast version of Spanning Tree (one tree per VLAN). It prevents loops between the redundant cables. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-MGMT step 3.6](images/devices/MR-SW-MGMT/g06-stp.png)

**3.7 DHCP Snooping (block fake DHCP servers)**

*Why:* Only the real DHCP server (behind the trusted ports) may give addresses. A student who brings a home router can't give fake addresses.

```
ip dhcp snooping
ip dhcp snooping vlan 180,190,200
no ip dhcp snooping information option
interface range gi0/1 - 2
 ip dhcp snooping trust
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip dhcp snooping` | Turn on DHCP Snooping: the switch checks every DHCP message. |
| `ip dhcp snooping vlan 180,190,200` | Do the check in the department VLANs (180,190,200). |
| `no ip dhcp snooping information option` | Don't add "option 82" to DHCP requests. With it, the router relay drops the requests and DHCP fails. |
| `interface range gi0/1 - 2` | Select several ports at once (gi0/1 - 2). The next commands apply to all of them. |
| ` ip dhcp snooping trust` | These ports are **trusted**: DHCP answers may come from here (the uplinks towards the server, or the server itself). All other ports may only send DHCP requests. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-MGMT step 3.7](images/devices/MR-SW-MGMT/g07-snoop.png)

**3.8 Management address of the switch**

*Why:* The switch needs its own IP address so the admin can connect to it with SSH. It lives in the MANAGEMENT VLAN.

```
interface vlan 180
 ip address 192.168.180.243 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.180.254
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface vlan 180` | The switch's own virtual interface in VLAN 180 (MANAGEMENT): its "network card" for management. |
| ` ip address 192.168.180.243 255.255.255.0` | IP address `192.168.180.243`, mask `255.255.255.0`. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `ip default-gateway 192.168.180.254` | Where the switch sends traffic to other networks: the HSRP virtual gateway `192.168.180.254`. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-MGMT step 3.8](images/devices/MR-SW-MGMT/g08-mgmt.png)

**3.9 SSH (encrypted remote management)**

*Why:* SSH = encrypted remote login (Telnet sends passwords in clear text). SSH needs a domain name, a user and RSA keys.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 15
 transport input ssh
 login local
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip domain-name spacex.com` | A domain name is required to create the SSH encryption keys. |
| `username admin privilege 15 secret spacexADM1` | Local user `admin` with full rights (privilege 15). Used for SSH, and as backup if the RADIUS server is down. |
| `crypto key generate rsa general-keys modulus 1024` | Create the RSA encryption keys. Without them SSH can't work. You will see "% Generating 1024 bit RSA keys". That's normal. |
| `ip ssh version 2` | Use SSH version 2 (the secure one). |
| `line vty 0 15` | Enter the settings of the **virtual lines** (remote logins, 0 15). |
| ` transport input ssh` | Allow remote login **only with SSH** (encrypted). Telnet (not encrypted) is blocked. |
| ` login local` | Remote login checks the local user `admin`. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

*(The line `% You already have RSA keys…` in the picture appears only because this device had keys before. On a new device you see only `Generating 1024 bit RSA keys … [OK]`.)*

![MR-SW-MGMT step 3.9](images/devices/MR-SW-MGMT/g09-ssh.png)

**4. Save:**

```
end
write memory
```

You must see `[OK]`. **Later, when you come back to this device:** it asks `Password:` → `spacexCON1` (console); then `enable` → `spacexEN1`.

![MR-SW-MGMT saved](images/devices/MR-SW-MGMT/s-save.png)

**5. ✅ Check** (type in `#` mode):

| Type | You should see |
|---|---|
| `show vlan brief` | ports Fa0/1-3 (or Fa0/1 on the server switch) in VLAN 180 |
| `show port-security` | the ports with `Shutdown` action, MaxSecureAddr 2 |

<details><summary>📷 Screenshots of these checks (from the tested build)</summary>

![MR-SW-MGMT check](images/devices/MR-SW-MGMT/c01-show_vlan_brief.png)

![MR-SW-MGMT check](images/devices/MR-SW-MGMT/c02-show_port-security.png)

</details>

Then `Ctrl + S`.

#### Device 16 of 29: `MR-SW-GROUND` (switch 2960)

**What it is:** Mitzpe Ramon department switch for VLAN 190 GROUND-STATION.

**Its cables (check before you type):**

* `GigabitEthernet0/1` → `MR-SW-DIST1` `FastEthernet0/2`
* `GigabitEthernet0/2` → `MR-SW-DIST2` `FastEthernet0/2`
* `FastEthernet0/1` → `MR-PC4` `FastEthernet0`
* `FastEthernet0/2` → `MR-PC5` `FastEthernet0`
* `FastEthernet0/3` → `MR-PC6` `FastEthernet0`

**1. Open it:** click `MR-SW-GROUND` → **CLI** tab → click in the black area. The first time you see *"Would you like to enter the initial configuration dialog? [yes/no]:"* → type `no` → `Enter`. Press `Enter` again until you see `Switch>`.

*What the CLI of a brand-new MR-SW-GROUND shows (boot messages; scroll down to the yes/no question)*:

![MR-SW-GROUND first boot](images/devices/MR-SW-GROUND/00-boot.png)

*After you answer `no` and press `Enter`:*

![MR-SW-GROUND prompt](images/devices/MR-SW-GROUND/01-prompt.png)

**2. Enter configuration mode:**

```
enable
configure terminal
```

![MR-SW-GROUND configuration mode](images/devices/MR-SW-GROUND/02-config-mode.png)

The prompt is now `Switch(config)#`. (On the ASA, `enable` asks for a password: just press `Enter`.)

**3.1 Basic settings: name, passwords, warning banner**

*Why:* Every device gets a **name** (so you know where you are), an **enable password**, a **console password** and a **warning banner**. This is the first thing the examiner checks.

```
hostname MR-SW-GROUND
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `hostname MR-SW-GROUND` | Name the device `MR-SW-GROUND`. The prompt changes to `MR-SW-GROUND(config)#`, so you always know which device you are on. |
| `no ip domain-lookup` | If you mistype a command, the device would try to look it up as an internet name and freeze for ~30 seconds. This stops that. |
| `enable secret spacexEN1` | Password for the `enable` command. `secret` means it is stored encrypted. |
| `service password-encryption` | Encrypts all the other passwords in the configuration, so nobody can read them on the screen. |
| `banner motd # SpaceX Israel - Authorized access only! #` | Warning message shown to everyone who connects ("authorized access only"). The `#` signs mark the start and end of the text. |
| `line console 0` | Enter the settings of the **console** (the local CLI tab / blue console cable). |
| ` password spacexCON1` | Password needed to open the console. |
| ` login` | Ask for the console password above. |
| ` logging synchronous` | Device messages won't break the line you are typing. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-GROUND step 3.1](images/devices/MR-SW-GROUND/g01-basic.png)

**3.2 VTP: share the VLANs automatically**

*Why:* Instead of creating the VLANs on 6 switches by hand, we create them **once** on DIST1 (VTP server); every other switch with the same VTP domain + password learns them through the trunks.

```
vtp mode client
vtp domain MR
vtp password spacexVTP
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `vtp mode client` | This switch is a VTP **client**: it does not create VLANs, it **learns** them from DIST1 through the trunk. |
| `vtp domain MR` | VTP group name. Only switches with the **same** domain share VLANs. |
| `vtp password spacexVTP` | VTP password, so a foreign switch can't inject or delete VLANs. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-GROUND step 3.2](images/devices/MR-SW-GROUND/g02-vtp.png)

**3.3 Trunk ports (cables that carry all VLANs)**

*Why:* These ports connect to other switches or to the router. They must carry **all** VLANs, so they are trunks.

```
interface range gi0/1 - 2
 switchport mode trunk
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range gi0/1 - 2` | Select several ports at once (gi0/1 - 2). The next commands apply to all of them. |
| ` switchport mode trunk` | Make the port(s) a **trunk**: one cable that carries **all** VLANs, each frame marked with its VLAN number (802.1Q tag). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-GROUND step 3.3](images/devices/MR-SW-GROUND/g03-trunk.png)

**3.4 Department ports + port security**

*Why:* These are the ports where the PCs (or the server) are connected. Each belongs to **one** VLAN. Port security, PortFast and BPDU Guard protect them.

```
interface range fa0/1 - 3
 switchport mode access
 switchport access vlan 190
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 spanning-tree portfast
 spanning-tree bpduguard enable
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range fa0/1 - 3` | Select several ports at once (fa0/1 - 3). The next commands apply to all of them. |
| ` switchport mode access` | Make the port(s) an **access** port: for one end device in one VLAN. |
| ` switchport access vlan 190` | Put the port(s) in VLAN 190 (GROUND-STATION). |
| ` switchport port-security` | Turn on port security for these ports. |
| ` switchport port-security maximum 2` | At most 2 different devices (MAC addresses) may use the port. |
| ` switchport port-security mac-address sticky` | The switch **learns** the MAC address of the connected PC by itself and remembers it. |
| ` switchport port-security violation shutdown` | If a different device is connected, the port shuts down (err-disabled). |
| ` spanning-tree portfast` | PortFast: the PC port starts working immediately instead of waiting ~30 seconds for STP. |
| ` spanning-tree bpduguard enable` | BPDU Guard: if someone connects a **switch** to this PC port, the port shuts down (protects against loops/attacks). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-GROUND step 3.4](images/devices/MR-SW-GROUND/g04-access.png)

**3.5 Shut down the unused ports**

*Why:* Ports that nobody uses are closed, so nobody can plug in a foreign device.

```
interface range fa0/4 - 24
 shutdown
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range fa0/4 - 24` | Select several ports at once (fa0/4 - 24). The next commands apply to all of them. |
| ` shutdown` | Turn these ports **off**. Unused open ports are a security risk. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-GROUND step 3.5](images/devices/MR-SW-GROUND/g05-unused.png)

**3.6 Spanning Tree (no loops)**

*Why:* Every department switch has two uplinks (to DIST1 and DIST2) = a loop. Spanning Tree blocks one uplink and opens it automatically if the other one breaks. We choose the root ourselves so traffic flows towards the main router. **Why does one uplink stay orange?** That's STP blocking it, which is normal and correct.

```
spanning-tree mode rapid-pvst
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `spanning-tree mode rapid-pvst` | Use Rapid PVST+, the fast version of Spanning Tree (one tree per VLAN). It prevents loops between the redundant cables. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-GROUND step 3.6](images/devices/MR-SW-GROUND/g06-stp.png)

**3.7 DHCP Snooping (block fake DHCP servers)**

*Why:* Only the real DHCP server (behind the trusted ports) may give addresses. A student who brings a home router can't give fake addresses.

```
ip dhcp snooping
ip dhcp snooping vlan 180,190,200
no ip dhcp snooping information option
interface range gi0/1 - 2
 ip dhcp snooping trust
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip dhcp snooping` | Turn on DHCP Snooping: the switch checks every DHCP message. |
| `ip dhcp snooping vlan 180,190,200` | Do the check in the department VLANs (180,190,200). |
| `no ip dhcp snooping information option` | Don't add "option 82" to DHCP requests. With it, the router relay drops the requests and DHCP fails. |
| `interface range gi0/1 - 2` | Select several ports at once (gi0/1 - 2). The next commands apply to all of them. |
| ` ip dhcp snooping trust` | These ports are **trusted**: DHCP answers may come from here (the uplinks towards the server, or the server itself). All other ports may only send DHCP requests. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-GROUND step 3.7](images/devices/MR-SW-GROUND/g07-snoop.png)

**3.8 Management address of the switch**

*Why:* The switch needs its own IP address so the admin can connect to it with SSH. It lives in the MANAGEMENT VLAN.

```
interface vlan 180
 ip address 192.168.180.244 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.180.254
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface vlan 180` | The switch's own virtual interface in VLAN 180 (MANAGEMENT): its "network card" for management. |
| ` ip address 192.168.180.244 255.255.255.0` | IP address `192.168.180.244`, mask `255.255.255.0`. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `ip default-gateway 192.168.180.254` | Where the switch sends traffic to other networks: the HSRP virtual gateway `192.168.180.254`. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-GROUND step 3.8](images/devices/MR-SW-GROUND/g08-mgmt.png)

**3.9 SSH (encrypted remote management)**

*Why:* SSH = encrypted remote login (Telnet sends passwords in clear text). SSH needs a domain name, a user and RSA keys.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 15
 transport input ssh
 login local
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip domain-name spacex.com` | A domain name is required to create the SSH encryption keys. |
| `username admin privilege 15 secret spacexADM1` | Local user `admin` with full rights (privilege 15). Used for SSH, and as backup if the RADIUS server is down. |
| `crypto key generate rsa general-keys modulus 1024` | Create the RSA encryption keys. Without them SSH can't work. You will see "% Generating 1024 bit RSA keys". That's normal. |
| `ip ssh version 2` | Use SSH version 2 (the secure one). |
| `line vty 0 15` | Enter the settings of the **virtual lines** (remote logins, 0 15). |
| ` transport input ssh` | Allow remote login **only with SSH** (encrypted). Telnet (not encrypted) is blocked. |
| ` login local` | Remote login checks the local user `admin`. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

*(The line `% You already have RSA keys…` in the picture appears only because this device had keys before. On a new device you see only `Generating 1024 bit RSA keys … [OK]`.)*

![MR-SW-GROUND step 3.9](images/devices/MR-SW-GROUND/g09-ssh.png)

**4. Save:**

```
end
write memory
```

You must see `[OK]`. **Later, when you come back to this device:** it asks `Password:` → `spacexCON1` (console); then `enable` → `spacexEN1`.

![MR-SW-GROUND saved](images/devices/MR-SW-GROUND/s-save.png)

**5. ✅ Check** (type in `#` mode):

| Type | You should see |
|---|---|
| `show vlan brief` | ports Fa0/1-3 (or Fa0/1 on the server switch) in VLAN 190 |
| `show port-security` | the ports with `Shutdown` action, MaxSecureAddr 2 |

<details><summary>📷 Screenshots of these checks (from the tested build)</summary>

![MR-SW-GROUND check](images/devices/MR-SW-GROUND/c01-show_vlan_brief.png)

![MR-SW-GROUND check](images/devices/MR-SW-GROUND/c02-show_port-security.png)

</details>

Then `Ctrl + S`.

#### Device 17 of 29: `MR-SW-SAT` (switch 2960)

**What it is:** Mitzpe Ramon department switch for VLAN 200 SATELLITE-CTRL.

**Its cables (check before you type):**

* `GigabitEthernet0/1` → `MR-SW-DIST1` `FastEthernet0/3`
* `GigabitEthernet0/2` → `MR-SW-DIST2` `FastEthernet0/3`
* `FastEthernet0/1` → `MR-PC7` `FastEthernet0`
* `FastEthernet0/2` → `MR-PC8` `FastEthernet0`
* `FastEthernet0/3` → `MR-PC9` `FastEthernet0`

**1. Open it:** click `MR-SW-SAT` → **CLI** tab → click in the black area. The first time you see *"Would you like to enter the initial configuration dialog? [yes/no]:"* → type `no` → `Enter`. Press `Enter` again until you see `Switch>`.

*What the CLI of a brand-new MR-SW-SAT shows (boot messages; scroll down to the yes/no question)*:

![MR-SW-SAT first boot](images/devices/MR-SW-SAT/00-boot.png)

*After you answer `no` and press `Enter`:*

![MR-SW-SAT prompt](images/devices/MR-SW-SAT/01-prompt.png)

**2. Enter configuration mode:**

```
enable
configure terminal
```

![MR-SW-SAT configuration mode](images/devices/MR-SW-SAT/02-config-mode.png)

The prompt is now `Switch(config)#`. (On the ASA, `enable` asks for a password: just press `Enter`.)

**3.1 Basic settings: name, passwords, warning banner**

*Why:* Every device gets a **name** (so you know where you are), an **enable password**, a **console password** and a **warning banner**. This is the first thing the examiner checks.

```
hostname MR-SW-SAT
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `hostname MR-SW-SAT` | Name the device `MR-SW-SAT`. The prompt changes to `MR-SW-SAT(config)#`, so you always know which device you are on. |
| `no ip domain-lookup` | If you mistype a command, the device would try to look it up as an internet name and freeze for ~30 seconds. This stops that. |
| `enable secret spacexEN1` | Password for the `enable` command. `secret` means it is stored encrypted. |
| `service password-encryption` | Encrypts all the other passwords in the configuration, so nobody can read them on the screen. |
| `banner motd # SpaceX Israel - Authorized access only! #` | Warning message shown to everyone who connects ("authorized access only"). The `#` signs mark the start and end of the text. |
| `line console 0` | Enter the settings of the **console** (the local CLI tab / blue console cable). |
| ` password spacexCON1` | Password needed to open the console. |
| ` login` | Ask for the console password above. |
| ` logging synchronous` | Device messages won't break the line you are typing. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-SAT step 3.1](images/devices/MR-SW-SAT/g01-basic.png)

**3.2 VTP: share the VLANs automatically**

*Why:* Instead of creating the VLANs on 6 switches by hand, we create them **once** on DIST1 (VTP server); every other switch with the same VTP domain + password learns them through the trunks.

```
vtp mode client
vtp domain MR
vtp password spacexVTP
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `vtp mode client` | This switch is a VTP **client**: it does not create VLANs, it **learns** them from DIST1 through the trunk. |
| `vtp domain MR` | VTP group name. Only switches with the **same** domain share VLANs. |
| `vtp password spacexVTP` | VTP password, so a foreign switch can't inject or delete VLANs. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-SAT step 3.2](images/devices/MR-SW-SAT/g02-vtp.png)

**3.3 Trunk ports (cables that carry all VLANs)**

*Why:* These ports connect to other switches or to the router. They must carry **all** VLANs, so they are trunks.

```
interface range gi0/1 - 2
 switchport mode trunk
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range gi0/1 - 2` | Select several ports at once (gi0/1 - 2). The next commands apply to all of them. |
| ` switchport mode trunk` | Make the port(s) a **trunk**: one cable that carries **all** VLANs, each frame marked with its VLAN number (802.1Q tag). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-SAT step 3.3](images/devices/MR-SW-SAT/g03-trunk.png)

**3.4 Department ports + port security**

*Why:* These are the ports where the PCs (or the server) are connected. Each belongs to **one** VLAN. Port security, PortFast and BPDU Guard protect them.

```
interface range fa0/1 - 3
 switchport mode access
 switchport access vlan 200
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 spanning-tree portfast
 spanning-tree bpduguard enable
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range fa0/1 - 3` | Select several ports at once (fa0/1 - 3). The next commands apply to all of them. |
| ` switchport mode access` | Make the port(s) an **access** port: for one end device in one VLAN. |
| ` switchport access vlan 200` | Put the port(s) in VLAN 200 (SATELLITE-CTRL). |
| ` switchport port-security` | Turn on port security for these ports. |
| ` switchport port-security maximum 2` | At most 2 different devices (MAC addresses) may use the port. |
| ` switchport port-security mac-address sticky` | The switch **learns** the MAC address of the connected PC by itself and remembers it. |
| ` switchport port-security violation shutdown` | If a different device is connected, the port shuts down (err-disabled). |
| ` spanning-tree portfast` | PortFast: the PC port starts working immediately instead of waiting ~30 seconds for STP. |
| ` spanning-tree bpduguard enable` | BPDU Guard: if someone connects a **switch** to this PC port, the port shuts down (protects against loops/attacks). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-SAT step 3.4](images/devices/MR-SW-SAT/g04-access.png)

**3.5 Shut down the unused ports**

*Why:* Ports that nobody uses are closed, so nobody can plug in a foreign device.

```
interface range fa0/4 - 24
 shutdown
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range fa0/4 - 24` | Select several ports at once (fa0/4 - 24). The next commands apply to all of them. |
| ` shutdown` | Turn these ports **off**. Unused open ports are a security risk. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-SAT step 3.5](images/devices/MR-SW-SAT/g05-unused.png)

**3.6 Spanning Tree (no loops)**

*Why:* Every department switch has two uplinks (to DIST1 and DIST2) = a loop. Spanning Tree blocks one uplink and opens it automatically if the other one breaks. We choose the root ourselves so traffic flows towards the main router. **Why does one uplink stay orange?** That's STP blocking it, which is normal and correct.

```
spanning-tree mode rapid-pvst
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `spanning-tree mode rapid-pvst` | Use Rapid PVST+, the fast version of Spanning Tree (one tree per VLAN). It prevents loops between the redundant cables. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-SAT step 3.6](images/devices/MR-SW-SAT/g06-stp.png)

**3.7 DHCP Snooping (block fake DHCP servers)**

*Why:* Only the real DHCP server (behind the trusted ports) may give addresses. A student who brings a home router can't give fake addresses.

```
ip dhcp snooping
ip dhcp snooping vlan 180,190,200
no ip dhcp snooping information option
interface range gi0/1 - 2
 ip dhcp snooping trust
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip dhcp snooping` | Turn on DHCP Snooping: the switch checks every DHCP message. |
| `ip dhcp snooping vlan 180,190,200` | Do the check in the department VLANs (180,190,200). |
| `no ip dhcp snooping information option` | Don't add "option 82" to DHCP requests. With it, the router relay drops the requests and DHCP fails. |
| `interface range gi0/1 - 2` | Select several ports at once (gi0/1 - 2). The next commands apply to all of them. |
| ` ip dhcp snooping trust` | These ports are **trusted**: DHCP answers may come from here (the uplinks towards the server, or the server itself). All other ports may only send DHCP requests. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-SAT step 3.7](images/devices/MR-SW-SAT/g07-snoop.png)

**3.8 Management address of the switch**

*Why:* The switch needs its own IP address so the admin can connect to it with SSH. It lives in the MANAGEMENT VLAN.

```
interface vlan 180
 ip address 192.168.180.245 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.180.254
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface vlan 180` | The switch's own virtual interface in VLAN 180 (MANAGEMENT): its "network card" for management. |
| ` ip address 192.168.180.245 255.255.255.0` | IP address `192.168.180.245`, mask `255.255.255.0`. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `ip default-gateway 192.168.180.254` | Where the switch sends traffic to other networks: the HSRP virtual gateway `192.168.180.254`. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-SAT step 3.8](images/devices/MR-SW-SAT/g08-mgmt.png)

**3.9 SSH (encrypted remote management)**

*Why:* SSH = encrypted remote login (Telnet sends passwords in clear text). SSH needs a domain name, a user and RSA keys.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 15
 transport input ssh
 login local
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip domain-name spacex.com` | A domain name is required to create the SSH encryption keys. |
| `username admin privilege 15 secret spacexADM1` | Local user `admin` with full rights (privilege 15). Used for SSH, and as backup if the RADIUS server is down. |
| `crypto key generate rsa general-keys modulus 1024` | Create the RSA encryption keys. Without them SSH can't work. You will see "% Generating 1024 bit RSA keys". That's normal. |
| `ip ssh version 2` | Use SSH version 2 (the secure one). |
| `line vty 0 15` | Enter the settings of the **virtual lines** (remote logins, 0 15). |
| ` transport input ssh` | Allow remote login **only with SSH** (encrypted). Telnet (not encrypted) is blocked. |
| ` login local` | Remote login checks the local user `admin`. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

*(The line `% You already have RSA keys…` in the picture appears only because this device had keys before. On a new device you see only `Generating 1024 bit RSA keys … [OK]`.)*

![MR-SW-SAT step 3.9](images/devices/MR-SW-SAT/g09-ssh.png)

**4. Save:**

```
end
write memory
```

You must see `[OK]`. **Later, when you come back to this device:** it asks `Password:` → `spacexCON1` (console); then `enable` → `spacexEN1`.

![MR-SW-SAT saved](images/devices/MR-SW-SAT/s-save.png)

**5. ✅ Check** (type in `#` mode):

| Type | You should see |
|---|---|
| `show vlan brief` | ports Fa0/1-3 (or Fa0/1 on the server switch) in VLAN 200 |
| `show port-security` | the ports with `Shutdown` action, MaxSecureAddr 2 |

<details><summary>📷 Screenshots of these checks (from the tested build)</summary>

![MR-SW-SAT check](images/devices/MR-SW-SAT/c01-show_vlan_brief.png)

![MR-SW-SAT check](images/devices/MR-SW-SAT/c02-show_port-security.png)

</details>

Then `Ctrl + S`.

#### Device 18 of 29: `MR-SW-SRV` (switch 2960)

**What it is:** Mitzpe Ramon department switch for VLAN 210 SERVERS.

**Its cables (check before you type):**

* `GigabitEthernet0/1` → `MR-SW-DIST1` `FastEthernet0/4`
* `GigabitEthernet0/2` → `MR-SW-DIST2` `FastEthernet0/4`
* `FastEthernet0/1` → `MR-SRV` `FastEthernet0`

**1. Open it:** click `MR-SW-SRV` → **CLI** tab → click in the black area. The first time you see *"Would you like to enter the initial configuration dialog? [yes/no]:"* → type `no` → `Enter`. Press `Enter` again until you see `Switch>`.

*What the CLI of a brand-new MR-SW-SRV shows (boot messages; scroll down to the yes/no question)*:

![MR-SW-SRV first boot](images/devices/MR-SW-SRV/00-boot.png)

*After you answer `no` and press `Enter`:*

![MR-SW-SRV prompt](images/devices/MR-SW-SRV/01-prompt.png)

**2. Enter configuration mode:**

```
enable
configure terminal
```

![MR-SW-SRV configuration mode](images/devices/MR-SW-SRV/02-config-mode.png)

The prompt is now `Switch(config)#`. (On the ASA, `enable` asks for a password: just press `Enter`.)

**3.1 Basic settings: name, passwords, warning banner**

*Why:* Every device gets a **name** (so you know where you are), an **enable password**, a **console password** and a **warning banner**. This is the first thing the examiner checks.

```
hostname MR-SW-SRV
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `hostname MR-SW-SRV` | Name the device `MR-SW-SRV`. The prompt changes to `MR-SW-SRV(config)#`, so you always know which device you are on. |
| `no ip domain-lookup` | If you mistype a command, the device would try to look it up as an internet name and freeze for ~30 seconds. This stops that. |
| `enable secret spacexEN1` | Password for the `enable` command. `secret` means it is stored encrypted. |
| `service password-encryption` | Encrypts all the other passwords in the configuration, so nobody can read them on the screen. |
| `banner motd # SpaceX Israel - Authorized access only! #` | Warning message shown to everyone who connects ("authorized access only"). The `#` signs mark the start and end of the text. |
| `line console 0` | Enter the settings of the **console** (the local CLI tab / blue console cable). |
| ` password spacexCON1` | Password needed to open the console. |
| ` login` | Ask for the console password above. |
| ` logging synchronous` | Device messages won't break the line you are typing. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-SRV step 3.1](images/devices/MR-SW-SRV/g01-basic.png)

**3.2 VTP: share the VLANs automatically**

*Why:* Instead of creating the VLANs on 6 switches by hand, we create them **once** on DIST1 (VTP server); every other switch with the same VTP domain + password learns them through the trunks.

```
vtp mode client
vtp domain MR
vtp password spacexVTP
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `vtp mode client` | This switch is a VTP **client**: it does not create VLANs, it **learns** them from DIST1 through the trunk. |
| `vtp domain MR` | VTP group name. Only switches with the **same** domain share VLANs. |
| `vtp password spacexVTP` | VTP password, so a foreign switch can't inject or delete VLANs. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-SRV step 3.2](images/devices/MR-SW-SRV/g02-vtp.png)

**3.3 Trunk ports (cables that carry all VLANs)**

*Why:* These ports connect to other switches or to the router. They must carry **all** VLANs, so they are trunks.

```
interface range gi0/1 - 2
 switchport mode trunk
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range gi0/1 - 2` | Select several ports at once (gi0/1 - 2). The next commands apply to all of them. |
| ` switchport mode trunk` | Make the port(s) a **trunk**: one cable that carries **all** VLANs, each frame marked with its VLAN number (802.1Q tag). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-SRV step 3.3](images/devices/MR-SW-SRV/g03-trunk.png)

**3.4 Department ports + port security**

*Why:* These are the ports where the PCs (or the server) are connected. Each belongs to **one** VLAN. Port security, PortFast and BPDU Guard protect them.

```
interface range fa0/1
 switchport mode access
 switchport access vlan 210
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 spanning-tree portfast
 spanning-tree bpduguard enable
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range fa0/1` | Select several ports at once (fa0/1). The next commands apply to all of them. |
| ` switchport mode access` | Make the port(s) an **access** port: for one end device in one VLAN. |
| ` switchport access vlan 210` | Put the port(s) in VLAN 210 (SERVERS). |
| ` switchport port-security` | Turn on port security for these ports. |
| ` switchport port-security maximum 2` | At most 2 different devices (MAC addresses) may use the port. |
| ` switchport port-security mac-address sticky` | The switch **learns** the MAC address of the connected PC by itself and remembers it. |
| ` switchport port-security violation shutdown` | If a different device is connected, the port shuts down (err-disabled). |
| ` spanning-tree portfast` | PortFast: the PC port starts working immediately instead of waiting ~30 seconds for STP. |
| ` spanning-tree bpduguard enable` | BPDU Guard: if someone connects a **switch** to this PC port, the port shuts down (protects against loops/attacks). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-SRV step 3.4](images/devices/MR-SW-SRV/g04-access.png)

**3.5 Shut down the unused ports**

*Why:* Ports that nobody uses are closed, so nobody can plug in a foreign device.

```
interface range fa0/2 - 24
 shutdown
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface range fa0/2 - 24` | Select several ports at once (fa0/2 - 24). The next commands apply to all of them. |
| ` shutdown` | Turn these ports **off**. Unused open ports are a security risk. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-SRV step 3.5](images/devices/MR-SW-SRV/g05-unused.png)

**3.6 Spanning Tree (no loops)**

*Why:* Every department switch has two uplinks (to DIST1 and DIST2) = a loop. Spanning Tree blocks one uplink and opens it automatically if the other one breaks. We choose the root ourselves so traffic flows towards the main router. **Why does one uplink stay orange?** That's STP blocking it, which is normal and correct.

```
spanning-tree mode rapid-pvst
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `spanning-tree mode rapid-pvst` | Use Rapid PVST+, the fast version of Spanning Tree (one tree per VLAN). It prevents loops between the redundant cables. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-SRV step 3.6](images/devices/MR-SW-SRV/g06-stp.png)

**3.7 DHCP Snooping (block fake DHCP servers)**

*Why:* Only the real DHCP server (behind the trusted ports) may give addresses. A student who brings a home router can't give fake addresses.

```
ip dhcp snooping
ip dhcp snooping vlan 180,190,200
no ip dhcp snooping information option
interface range gi0/1 - 2 , fa0/1
 ip dhcp snooping trust
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip dhcp snooping` | Turn on DHCP Snooping: the switch checks every DHCP message. |
| `ip dhcp snooping vlan 180,190,200` | Do the check in the department VLANs (180,190,200). |
| `no ip dhcp snooping information option` | Don't add "option 82" to DHCP requests. With it, the router relay drops the requests and DHCP fails. |
| `interface range gi0/1 - 2 , fa0/1` | Select several ports at once (gi0/1 - 2 , fa0/1). The next commands apply to all of them. |
| ` ip dhcp snooping trust` | These ports are **trusted**: DHCP answers may come from here (the uplinks towards the server, or the server itself). All other ports may only send DHCP requests. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-SRV step 3.7](images/devices/MR-SW-SRV/g07-snoop.png)

**3.8 Management address of the switch**

*Why:* The switch needs its own IP address so the admin can connect to it with SSH. It lives in the MANAGEMENT VLAN.

```
interface vlan 180
 ip address 192.168.180.246 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.180.254
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface vlan 180` | The switch's own virtual interface in VLAN 180 (MANAGEMENT): its "network card" for management. |
| ` ip address 192.168.180.246 255.255.255.0` | IP address `192.168.180.246`, mask `255.255.255.0`. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `ip default-gateway 192.168.180.254` | Where the switch sends traffic to other networks: the HSRP virtual gateway `192.168.180.254`. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-SW-SRV step 3.8](images/devices/MR-SW-SRV/g08-mgmt.png)

**3.9 SSH (encrypted remote management)**

*Why:* SSH = encrypted remote login (Telnet sends passwords in clear text). SSH needs a domain name, a user and RSA keys.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 15
 transport input ssh
 login local
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip domain-name spacex.com` | A domain name is required to create the SSH encryption keys. |
| `username admin privilege 15 secret spacexADM1` | Local user `admin` with full rights (privilege 15). Used for SSH, and as backup if the RADIUS server is down. |
| `crypto key generate rsa general-keys modulus 1024` | Create the RSA encryption keys. Without them SSH can't work. You will see "% Generating 1024 bit RSA keys". That's normal. |
| `ip ssh version 2` | Use SSH version 2 (the secure one). |
| `line vty 0 15` | Enter the settings of the **virtual lines** (remote logins, 0 15). |
| ` transport input ssh` | Allow remote login **only with SSH** (encrypted). Telnet (not encrypted) is blocked. |
| ` login local` | Remote login checks the local user `admin`. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

*(The line `% You already have RSA keys…` in the picture appears only because this device had keys before. On a new device you see only `Generating 1024 bit RSA keys … [OK]`.)*

![MR-SW-SRV step 3.9](images/devices/MR-SW-SRV/g09-ssh.png)

**4. Save:**

```
end
write memory
```

You must see `[OK]`. **Later, when you come back to this device:** it asks `Password:` → `spacexCON1` (console); then `enable` → `spacexEN1`.

![MR-SW-SRV saved](images/devices/MR-SW-SRV/s-save.png)

**5. ✅ Check** (type in `#` mode):

| Type | You should see |
|---|---|
| `show vlan brief` | ports Fa0/1-3 (or Fa0/1 on the server switch) in VLAN 210 |
| `show port-security` | the ports with `Shutdown` action, MaxSecureAddr 2 |

<details><summary>📷 Screenshots of these checks (from the tested build)</summary>

![MR-SW-SRV check](images/devices/MR-SW-SRV/c01-show_vlan_brief.png)

![MR-SW-SRV check](images/devices/MR-SW-SRV/c02-show_port-security.png)

</details>

Then `Ctrl + S`.

### Tel Aviv routers (MAIN + BKP)

#### Device 19 of 29: `TLV-R-MAIN` (router 1941)

**What it is:** Tel Aviv's main router: gateway (HSRP Active) of all Tel Aviv VLANs.

**Its cables (check before you type):**

* `GigabitEthernet0/0` → `TLV-SW-DIST1` `GigabitEthernet0/1`
* `Serial0/0/0` → `TLV-R-EDGE` `Serial0/0/0`

**1. Open it:** click `TLV-R-MAIN` → **CLI** tab → click in the black area. The first time you see *"Would you like to enter the initial configuration dialog? [yes/no]:"* → type `no` → `Enter`. Press `Enter` again until you see `Router>`.

*What the CLI of a brand-new TLV-R-MAIN shows (boot messages; scroll down to the yes/no question)*:

![TLV-R-MAIN first boot](images/devices/TLV-R-MAIN/00-boot.png)

*After you answer `no` and press `Enter`:*

![TLV-R-MAIN prompt](images/devices/TLV-R-MAIN/01-prompt.png)

**2. Enter configuration mode:**

```
enable
configure terminal
```

![TLV-R-MAIN configuration mode](images/devices/TLV-R-MAIN/02-config-mode.png)

The prompt is now `Router(config)#`. (On the ASA, `enable` asks for a password: just press `Enter`.)

**3.1 Basic settings: name, passwords, warning banner**

*Why:* Every device gets a **name** (so you know where you are), an **enable password**, a **console password** and a **warning banner**. This is the first thing the examiner checks.

```
hostname TLV-R-MAIN
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `hostname TLV-R-MAIN` | Name the device `TLV-R-MAIN`. The prompt changes to `TLV-R-MAIN(config)#`, so you always know which device you are on. |
| `no ip domain-lookup` | If you mistype a command, the device would try to look it up as an internet name and freeze for ~30 seconds. This stops that. |
| `enable secret spacexEN1` | Password for the `enable` command. `secret` means it is stored encrypted. |
| `service password-encryption` | Encrypts all the other passwords in the configuration, so nobody can read them on the screen. |
| `banner motd # SpaceX Israel - Authorized access only! #` | Warning message shown to everyone who connects ("authorized access only"). The `#` signs mark the start and end of the text. |
| `line console 0` | Enter the settings of the **console** (the local CLI tab / blue console cable). |
| ` password spacexCON1` | Password needed to open the console. |
| ` login` | Ask for the console password above. |
| ` logging synchronous` | Device messages won't break the line you are typing. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-R-MAIN step 3.1](images/devices/TLV-R-MAIN/g01-basic.png)

**3.2 Router-on-a-stick: one sub-interface per VLAN + HSRP + DHCP relay**

*Why:* The router has **one** cable to the switches but must be the gateway of **4** VLANs. We split the port into 4 sub-interfaces. MAIN and BKP share the virtual gateway `.254` with **HSRP**, so if MAIN fails, BKP takes over without the PCs noticing. `ip helper-address` forwards the PCs' DHCP requests to the server.

```
interface gi0/0
 no shutdown
 exit
interface gi0/0.100
 description MANAGEMENT
 encapsulation dot1Q 100
 ip address 192.168.100.252 255.255.255.0
 standby 100 ip 192.168.100.254
 standby 100 priority 110
 standby 100 preempt
 ip helper-address 192.168.160.1
 exit
interface gi0/0.120
 description STARLINK-SALES
 encapsulation dot1Q 120
 ip address 192.168.120.252 255.255.255.0
 standby 120 ip 192.168.120.254
 standby 120 priority 110
 standby 120 preempt
 ip helper-address 192.168.160.1
 exit
interface gi0/0.140
 description CUSTOMER-SERVICE
 encapsulation dot1Q 140
 ip address 192.168.140.252 255.255.255.0
 standby 140 ip 192.168.140.254
 standby 140 priority 110
 standby 140 preempt
 ip helper-address 192.168.160.1
 exit
interface gi0/0.160
 description SERVERS
 encapsulation dot1Q 160
 ip address 192.168.160.252 255.255.255.0
 standby 160 ip 192.168.160.254
 standby 160 priority 110
 standby 160 preempt
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface gi0/0` | The physical port towards the distribution switch. It gets no IP itself; the sub-interfaces carry the IPs. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `interface gi0/0.100` | Create **sub-interface** gi0/0.100 for VLAN 100 (MANAGEMENT). One physical port, many logical ports = router-on-a-stick. |
| ` description MANAGEMENT` | Only a label for humans. It shows in `show interfaces`. |
| ` encapsulation dot1Q 100` | This sub-interface handles frames tagged with VLAN 100. |
| ` ip address 192.168.100.252 255.255.255.0` | IP address `192.168.100.252`, mask `255.255.255.0` (MAIN's real address). |
| ` standby 100 ip 192.168.100.254` | **HSRP**: the virtual gateway address `192.168.100.254`, shared by MAIN and BKP. The PCs use this as their Default Gateway. |
| ` standby 100 priority 110` | HSRP priority 110 (default is 100). Higher wins, so **MAIN is Active**. |
| ` standby 100 preempt` | If a router with a higher priority comes back, it takes the Active role back. |
| ` ip helper-address 192.168.160.1` | **DHCP relay**: forward the PCs' DHCP broadcasts to the server `192.168.160.1` (routers don't pass broadcasts). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `interface gi0/0.120` | Create **sub-interface** gi0/0.120 for VLAN 120 (STARLINK-SALES). One physical port, many logical ports = router-on-a-stick. |
| ` description STARLINK-SALES` | Only a label for humans. It shows in `show interfaces`. |
| ` encapsulation dot1Q 120` | This sub-interface handles frames tagged with VLAN 120. |
| ` ip address 192.168.120.252 255.255.255.0` | IP address `192.168.120.252`, mask `255.255.255.0` (MAIN's real address). |
| ` standby 120 ip 192.168.120.254` | **HSRP**: the virtual gateway address `192.168.120.254`, shared by MAIN and BKP. The PCs use this as their Default Gateway. |
| ` standby 120 priority 110` | HSRP priority 110 (default is 100). Higher wins, so **MAIN is Active**. |
| ` standby 120 preempt` | If a router with a higher priority comes back, it takes the Active role back. |
| ` ip helper-address 192.168.160.1` | **DHCP relay**: forward the PCs' DHCP broadcasts to the server `192.168.160.1` (routers don't pass broadcasts). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `interface gi0/0.140` | Create **sub-interface** gi0/0.140 for VLAN 140 (CUSTOMER-SERVICE). One physical port, many logical ports = router-on-a-stick. |
| ` description CUSTOMER-SERVICE` | Only a label for humans. It shows in `show interfaces`. |
| ` encapsulation dot1Q 140` | This sub-interface handles frames tagged with VLAN 140. |
| ` ip address 192.168.140.252 255.255.255.0` | IP address `192.168.140.252`, mask `255.255.255.0` (MAIN's real address). |
| ` standby 140 ip 192.168.140.254` | **HSRP**: the virtual gateway address `192.168.140.254`, shared by MAIN and BKP. The PCs use this as their Default Gateway. |
| ` standby 140 priority 110` | HSRP priority 110 (default is 100). Higher wins, so **MAIN is Active**. |
| ` standby 140 preempt` | If a router with a higher priority comes back, it takes the Active role back. |
| ` ip helper-address 192.168.160.1` | **DHCP relay**: forward the PCs' DHCP broadcasts to the server `192.168.160.1` (routers don't pass broadcasts). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `interface gi0/0.160` | Create **sub-interface** gi0/0.160 for VLAN 160 (SERVERS). One physical port, many logical ports = router-on-a-stick. |
| ` description SERVERS` | Only a label for humans. It shows in `show interfaces`. |
| ` encapsulation dot1Q 160` | This sub-interface handles frames tagged with VLAN 160. |
| ` ip address 192.168.160.252 255.255.255.0` | IP address `192.168.160.252`, mask `255.255.255.0` (MAIN's real address). |
| ` standby 160 ip 192.168.160.254` | **HSRP**: the virtual gateway address `192.168.160.254`, shared by MAIN and BKP. The PCs use this as their Default Gateway. |
| ` standby 160 priority 110` | HSRP priority 110 (default is 100). Higher wins, so **MAIN is Active**. |
| ` standby 160 preempt` | If a router with a higher priority comes back, it takes the Active role back. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-R-MAIN step 3.2](images/devices/TLV-R-MAIN/g02a-subif.png)

![TLV-R-MAIN step 3.2](images/devices/TLV-R-MAIN/g02b-subif.png)

**3.3 WAN ports (serial links)**

*Why:* Serial links connect the routers of the WAN.

```
interface s0/0/0
 description to TLV-R-EDGE
 ip address 200.1.0.1 255.255.255.0
 no shutdown
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface s0/0/0` | The **serial** WAN port s0/0/0. |
| ` description to TLV-R-EDGE` | Only a label for humans. It shows in `show interfaces`. |
| ` ip address 200.1.0.1 255.255.255.0` | IP address `200.1.0.1`, mask `255.255.255.0`. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-R-MAIN step 3.3](images/devices/TLV-R-MAIN/g03-wan.png)

**3.4 ACL: a department may not reach the MANAGEMENT VLAN**

*Why:* Security policy: this department may not reach the MANAGEMENT VLAN. Everything else is allowed.

```
ip access-list extended BLOCK-140-TO-MGMT
 deny ip 192.168.140.0 0.0.0.255 192.168.100.0 0.0.0.255
 permit ip any any
 exit
interface gi0/0.140
 ip access-group BLOCK-140-TO-MGMT in
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip access-list extended BLOCK-140-TO-MGMT` | Create a named **extended ACL** `BLOCK-140-TO-MGMT` (a list of allow/deny rules). |
| ` deny ip 192.168.140.0 0.0.0.255 192.168.100.0 0.0.0.255` | Block everything from `192.168.140.0/24` to `192.168.100.0/24` (department → MANAGEMENT). |
| ` permit ip any any` | Allow everything else. (Every ACL ends with an invisible "deny all", so this line is required.) |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `interface gi0/0.140` | Create **sub-interface** gi0/0.140 for VLAN 140 (CUSTOMER-SERVICE). One physical port, many logical ports = router-on-a-stick. |
| ` ip access-group BLOCK-140-TO-MGMT in` | Apply the ACL to traffic **entering** this sub-interface (from the department's PCs). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-R-MAIN step 3.4](images/devices/TLV-R-MAIN/g04-acl.png)

**3.5 OSPF routing**

*Why:* OSPF lets the routers tell each other which networks they know, so every router learns the way to every network automatically.

```
router ospf 1
 router-id 1.1.1.1
 network 192.168.100.0 0.0.0.255 area 0
 network 192.168.120.0 0.0.0.255 area 0
 network 192.168.140.0 0.0.0.255 area 0
 network 192.168.160.0 0.0.0.255 area 0
 network 200.1.0.0 0.0.0.255 area 0
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `router ospf 1` | Start OSPF, process number 1 (only local meaning). |
| ` router-id 1.1.1.1` | The router's OSPF name `1.1.1.1`. You will see it in `show ip ospf neighbor`. |
| ` network 192.168.100.0 0.0.0.255 area 0` | Run OSPF on interfaces in `192.168.100.0` (wildcard `0.0.0.255` = /24) and put them in **area 0**. |
| ` network 192.168.120.0 0.0.0.255 area 0` | Run OSPF on interfaces in `192.168.120.0` (wildcard `0.0.0.255` = /24) and put them in **area 0**. |
| ` network 192.168.140.0 0.0.0.255 area 0` | Run OSPF on interfaces in `192.168.140.0` (wildcard `0.0.0.255` = /24) and put them in **area 0**. |
| ` network 192.168.160.0 0.0.0.255 area 0` | Run OSPF on interfaces in `192.168.160.0` (wildcard `0.0.0.255` = /24) and put them in **area 0**. |
| ` network 200.1.0.0 0.0.0.255 area 0` | Run OSPF on interfaces in `200.1.0.0` (wildcard `0.0.0.255` = /24) and put them in **area 0**. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-R-MAIN step 3.5](images/devices/TLV-R-MAIN/g05-ospf.png)

**3.6 SSH (encrypted remote management)**

*Why:* SSH = encrypted remote login (Telnet sends passwords in clear text). SSH needs a domain name, a user and RSA keys.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip domain-name spacex.com` | A domain name is required to create the SSH encryption keys. |
| `username admin privilege 15 secret spacexADM1` | Local user `admin` with full rights (privilege 15). Used for SSH, and as backup if the RADIUS server is down. |
| `crypto key generate rsa general-keys modulus 1024` | Create the RSA encryption keys. Without them SSH can't work. You will see "% Generating 1024 bit RSA keys". That's normal. |
| `ip ssh version 2` | Use SSH version 2 (the secure one). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

*(The line `% You already have RSA keys…` in the picture appears only because this device had keys before. On a new device you see only `Generating 1024 bit RSA keys … [OK]`.)*

![TLV-R-MAIN step 3.6](images/devices/TLV-R-MAIN/g06-ssh.png)

**3.7 AAA + RADIUS + SSH rules (who may log in, from where)**

*Why:* Administrators log in with a user stored on the **RADIUS server** (central management: add/remove an admin in one place). If the server is down, the local user works. SSH is allowed only from the MANAGEMENT VLAN.

```
aaa new-model
radius-server host 192.168.160.1 key spacexRAD
aaa authentication login default group radius local
aaa authentication login CONSOLE local
aaa authorization exec default group radius local
access-list 10 remark only the MANAGEMENT VLAN may open SSH
access-list 10 permit 192.168.100.0 0.0.0.255
line console 0
 login authentication CONSOLE
 exit
line vty 0 4
 transport input ssh
 login authentication default
 access-class 10 in
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `aaa new-model` | Turn on AAA (Authentication, Authorization, Accounting): central login control. |
| `radius-server host 192.168.160.1 key spacexRAD` | The RADIUS server is the branch server `192.168.160.1`, with shared key `spacexRAD`. |
| `aaa authentication login default group radius local` | Remote logins: ask the **RADIUS server** first; if it doesn't answer, use the **local** user. |
| `aaa authentication login CONSOLE local` | A list called `CONSOLE` that uses only the local user, so you never lock yourself out of the console. |
| `aaa authorization exec default group radius local` | Also ask RADIUS which rights the user gets. |
| `access-list 10 remark only the MANAGEMENT VLAN may open SSH` | A comment inside the ACL. |
| `access-list 10 permit 192.168.100.0 0.0.0.255` | Standard ACL 10: allow the MANAGEMENT VLAN `192.168.100.0/24`. |
| `line console 0` | Enter the settings of the **console** (the local CLI tab / blue console cable). |
| ` login authentication CONSOLE` | The console uses the AAA list `CONSOLE` (local user `admin`). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `line vty 0 4` | Enter the settings of the **virtual lines** (remote logins, 0 4). |
| ` transport input ssh` | Allow remote login **only with SSH** (encrypted). Telnet (not encrypted) is blocked. |
| ` login authentication default` | Remote login uses the AAA list `default` (RADIUS server first, then local). |
| ` access-class 10 in` | Only addresses allowed by access-list 10 (the MANAGEMENT VLAN) may open SSH. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-R-MAIN step 3.7](images/devices/TLV-R-MAIN/g07-aaa.png)

**3.8 Time (NTP) and logs (Syslog)**

*Why:* All devices take the same correct time from the server (needed for logs), and send their messages to the Syslog server.

```
ntp authentication-key 1 md5 spacexNTP
ntp authenticate
ntp trusted-key 1
ntp server 192.168.160.1 key 1
ntp update-calendar
service timestamps log datetime msec
logging host 192.168.160.1
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ntp authentication-key 1 md5 spacexNTP` | NTP key number 1 with password `spacexNTP` (so a fake time server can't be used). |
| `ntp authenticate` | Require authentication for NTP. |
| `ntp trusted-key 1` | Key 1 is trusted. |
| `ntp server 192.168.160.1 key 1` | Take the time from the branch server `192.168.160.1`, using key 1. |
| `ntp update-calendar` | Also update the hardware clock. |
| `service timestamps log datetime msec` | Add date and time to every log message. |
| `logging host 192.168.160.1` | Send all log messages to the Syslog server `192.168.160.1`. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-R-MAIN step 3.8](images/devices/TLV-R-MAIN/g08-ntp.png)

**4. Save:**

```
end
write memory
```

You must see `[OK]`. **Later, when you come back to this device:** it asks `Username:` → `admin`, `Password:` → `spacexADM1`; then `enable` → `spacexEN1`.

![TLV-R-MAIN saved](images/devices/TLV-R-MAIN/s-save.png)

**5. ✅ Check** (type in `#` mode):

| Type | You should see |
|---|---|
| `show ip interface brief` | all `GigabitEthernet0/0.x` sub-interfaces `up up`; Serial0/0/0 `up up` after the EDGE is configured |
| `show standby brief` | after BKP is configured: `Active` on all 4 groups, Virtual IP `.254` |

<details><summary>📷 Screenshots of these checks (from the tested build)</summary>

![TLV-R-MAIN check](images/devices/TLV-R-MAIN/c01-show_ip_interface_brief.png)

![TLV-R-MAIN check](images/devices/TLV-R-MAIN/c02-show_standby_brief.png)

</details>

Then `Ctrl + S`.

#### Device 20 of 29: `TLV-R-BKP` (router 1941)

**What it is:** Tel Aviv's backup router (HSRP Standby). Takes over if MAIN fails.

**Its cables (check before you type):**

* `GigabitEthernet0/0` → `TLV-SW-DIST2` `GigabitEthernet0/1`
* `Serial0/0/0` → `TLV-R-EDGE` `Serial0/0/1`

**1. Open it:** click `TLV-R-BKP` → **CLI** tab → click in the black area. The first time you see *"Would you like to enter the initial configuration dialog? [yes/no]:"* → type `no` → `Enter`. Press `Enter` again until you see `Router>`.

*What the CLI of a brand-new TLV-R-BKP shows (boot messages; scroll down to the yes/no question)*:

![TLV-R-BKP first boot](images/devices/TLV-R-BKP/00-boot.png)

*After you answer `no` and press `Enter`:*

![TLV-R-BKP prompt](images/devices/TLV-R-BKP/01-prompt.png)

**2. Enter configuration mode:**

```
enable
configure terminal
```

![TLV-R-BKP configuration mode](images/devices/TLV-R-BKP/02-config-mode.png)

The prompt is now `Router(config)#`. (On the ASA, `enable` asks for a password: just press `Enter`.)

**3.1 Basic settings: name, passwords, warning banner**

*Why:* Every device gets a **name** (so you know where you are), an **enable password**, a **console password** and a **warning banner**. This is the first thing the examiner checks.

```
hostname TLV-R-BKP
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `hostname TLV-R-BKP` | Name the device `TLV-R-BKP`. The prompt changes to `TLV-R-BKP(config)#`, so you always know which device you are on. |
| `no ip domain-lookup` | If you mistype a command, the device would try to look it up as an internet name and freeze for ~30 seconds. This stops that. |
| `enable secret spacexEN1` | Password for the `enable` command. `secret` means it is stored encrypted. |
| `service password-encryption` | Encrypts all the other passwords in the configuration, so nobody can read them on the screen. |
| `banner motd # SpaceX Israel - Authorized access only! #` | Warning message shown to everyone who connects ("authorized access only"). The `#` signs mark the start and end of the text. |
| `line console 0` | Enter the settings of the **console** (the local CLI tab / blue console cable). |
| ` password spacexCON1` | Password needed to open the console. |
| ` login` | Ask for the console password above. |
| ` logging synchronous` | Device messages won't break the line you are typing. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-R-BKP step 3.1](images/devices/TLV-R-BKP/g01-basic.png)

**3.2 Router-on-a-stick: one sub-interface per VLAN + HSRP + DHCP relay**

*Why:* The router has **one** cable to the switches but must be the gateway of **4** VLANs. We split the port into 4 sub-interfaces. MAIN and BKP share the virtual gateway `.254` with **HSRP**, so if MAIN fails, BKP takes over without the PCs noticing. `ip helper-address` forwards the PCs' DHCP requests to the server.

```
interface gi0/0
 no shutdown
 exit
interface gi0/0.100
 description MANAGEMENT
 encapsulation dot1Q 100
 ip address 192.168.100.253 255.255.255.0
 standby 100 ip 192.168.100.254
 standby 100 preempt
 ip helper-address 192.168.160.1
 exit
interface gi0/0.120
 description STARLINK-SALES
 encapsulation dot1Q 120
 ip address 192.168.120.253 255.255.255.0
 standby 120 ip 192.168.120.254
 standby 120 preempt
 ip helper-address 192.168.160.1
 exit
interface gi0/0.140
 description CUSTOMER-SERVICE
 encapsulation dot1Q 140
 ip address 192.168.140.253 255.255.255.0
 standby 140 ip 192.168.140.254
 standby 140 preempt
 ip helper-address 192.168.160.1
 exit
interface gi0/0.160
 description SERVERS
 encapsulation dot1Q 160
 ip address 192.168.160.253 255.255.255.0
 standby 160 ip 192.168.160.254
 standby 160 preempt
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface gi0/0` | The physical port towards the distribution switch. It gets no IP itself; the sub-interfaces carry the IPs. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `interface gi0/0.100` | Create **sub-interface** gi0/0.100 for VLAN 100 (MANAGEMENT). One physical port, many logical ports = router-on-a-stick. |
| ` description MANAGEMENT` | Only a label for humans. It shows in `show interfaces`. |
| ` encapsulation dot1Q 100` | This sub-interface handles frames tagged with VLAN 100. |
| ` ip address 192.168.100.253 255.255.255.0` | IP address `192.168.100.253`, mask `255.255.255.0` (BKP's real address). |
| ` standby 100 ip 192.168.100.254` | **HSRP**: the virtual gateway address `192.168.100.254`, shared by MAIN and BKP. The PCs use this as their Default Gateway. |
| ` standby 100 preempt` | If a router with a higher priority comes back, it takes the Active role back. |
| ` ip helper-address 192.168.160.1` | **DHCP relay**: forward the PCs' DHCP broadcasts to the server `192.168.160.1` (routers don't pass broadcasts). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `interface gi0/0.120` | Create **sub-interface** gi0/0.120 for VLAN 120 (STARLINK-SALES). One physical port, many logical ports = router-on-a-stick. |
| ` description STARLINK-SALES` | Only a label for humans. It shows in `show interfaces`. |
| ` encapsulation dot1Q 120` | This sub-interface handles frames tagged with VLAN 120. |
| ` ip address 192.168.120.253 255.255.255.0` | IP address `192.168.120.253`, mask `255.255.255.0` (BKP's real address). |
| ` standby 120 ip 192.168.120.254` | **HSRP**: the virtual gateway address `192.168.120.254`, shared by MAIN and BKP. The PCs use this as their Default Gateway. |
| ` standby 120 preempt` | If a router with a higher priority comes back, it takes the Active role back. |
| ` ip helper-address 192.168.160.1` | **DHCP relay**: forward the PCs' DHCP broadcasts to the server `192.168.160.1` (routers don't pass broadcasts). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `interface gi0/0.140` | Create **sub-interface** gi0/0.140 for VLAN 140 (CUSTOMER-SERVICE). One physical port, many logical ports = router-on-a-stick. |
| ` description CUSTOMER-SERVICE` | Only a label for humans. It shows in `show interfaces`. |
| ` encapsulation dot1Q 140` | This sub-interface handles frames tagged with VLAN 140. |
| ` ip address 192.168.140.253 255.255.255.0` | IP address `192.168.140.253`, mask `255.255.255.0` (BKP's real address). |
| ` standby 140 ip 192.168.140.254` | **HSRP**: the virtual gateway address `192.168.140.254`, shared by MAIN and BKP. The PCs use this as their Default Gateway. |
| ` standby 140 preempt` | If a router with a higher priority comes back, it takes the Active role back. |
| ` ip helper-address 192.168.160.1` | **DHCP relay**: forward the PCs' DHCP broadcasts to the server `192.168.160.1` (routers don't pass broadcasts). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `interface gi0/0.160` | Create **sub-interface** gi0/0.160 for VLAN 160 (SERVERS). One physical port, many logical ports = router-on-a-stick. |
| ` description SERVERS` | Only a label for humans. It shows in `show interfaces`. |
| ` encapsulation dot1Q 160` | This sub-interface handles frames tagged with VLAN 160. |
| ` ip address 192.168.160.253 255.255.255.0` | IP address `192.168.160.253`, mask `255.255.255.0` (BKP's real address). |
| ` standby 160 ip 192.168.160.254` | **HSRP**: the virtual gateway address `192.168.160.254`, shared by MAIN and BKP. The PCs use this as their Default Gateway. |
| ` standby 160 preempt` | If a router with a higher priority comes back, it takes the Active role back. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-R-BKP step 3.2](images/devices/TLV-R-BKP/g02a-subif.png)

![TLV-R-BKP step 3.2](images/devices/TLV-R-BKP/g02b-subif.png)

**3.3 WAN ports (serial links)**

*Why:* Serial links connect the routers of the WAN.

```
interface s0/0/0
 description to TLV-R-EDGE
 ip address 200.2.0.1 255.255.255.0
 no shutdown
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface s0/0/0` | The **serial** WAN port s0/0/0. |
| ` description to TLV-R-EDGE` | Only a label for humans. It shows in `show interfaces`. |
| ` ip address 200.2.0.1 255.255.255.0` | IP address `200.2.0.1`, mask `255.255.255.0`. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-R-BKP step 3.3](images/devices/TLV-R-BKP/g03-wan.png)

**3.4 ACL: a department may not reach the MANAGEMENT VLAN**

*Why:* Security policy: this department may not reach the MANAGEMENT VLAN. Everything else is allowed.

```
ip access-list extended BLOCK-140-TO-MGMT
 deny ip 192.168.140.0 0.0.0.255 192.168.100.0 0.0.0.255
 permit ip any any
 exit
interface gi0/0.140
 ip access-group BLOCK-140-TO-MGMT in
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip access-list extended BLOCK-140-TO-MGMT` | Create a named **extended ACL** `BLOCK-140-TO-MGMT` (a list of allow/deny rules). |
| ` deny ip 192.168.140.0 0.0.0.255 192.168.100.0 0.0.0.255` | Block everything from `192.168.140.0/24` to `192.168.100.0/24` (department → MANAGEMENT). |
| ` permit ip any any` | Allow everything else. (Every ACL ends with an invisible "deny all", so this line is required.) |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `interface gi0/0.140` | Create **sub-interface** gi0/0.140 for VLAN 140 (CUSTOMER-SERVICE). One physical port, many logical ports = router-on-a-stick. |
| ` ip access-group BLOCK-140-TO-MGMT in` | Apply the ACL to traffic **entering** this sub-interface (from the department's PCs). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-R-BKP step 3.4](images/devices/TLV-R-BKP/g04-acl.png)

**3.5 OSPF routing**

*Why:* OSPF lets the routers tell each other which networks they know, so every router learns the way to every network automatically.

```
router ospf 1
 router-id 1.1.1.2
 network 192.168.100.0 0.0.0.255 area 0
 network 192.168.120.0 0.0.0.255 area 0
 network 192.168.140.0 0.0.0.255 area 0
 network 192.168.160.0 0.0.0.255 area 0
 network 200.2.0.0 0.0.0.255 area 0
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `router ospf 1` | Start OSPF, process number 1 (only local meaning). |
| ` router-id 1.1.1.2` | The router's OSPF name `1.1.1.2`. You will see it in `show ip ospf neighbor`. |
| ` network 192.168.100.0 0.0.0.255 area 0` | Run OSPF on interfaces in `192.168.100.0` (wildcard `0.0.0.255` = /24) and put them in **area 0**. |
| ` network 192.168.120.0 0.0.0.255 area 0` | Run OSPF on interfaces in `192.168.120.0` (wildcard `0.0.0.255` = /24) and put them in **area 0**. |
| ` network 192.168.140.0 0.0.0.255 area 0` | Run OSPF on interfaces in `192.168.140.0` (wildcard `0.0.0.255` = /24) and put them in **area 0**. |
| ` network 192.168.160.0 0.0.0.255 area 0` | Run OSPF on interfaces in `192.168.160.0` (wildcard `0.0.0.255` = /24) and put them in **area 0**. |
| ` network 200.2.0.0 0.0.0.255 area 0` | Run OSPF on interfaces in `200.2.0.0` (wildcard `0.0.0.255` = /24) and put them in **area 0**. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-R-BKP step 3.5](images/devices/TLV-R-BKP/g05-ospf.png)

**3.6 SSH (encrypted remote management)**

*Why:* SSH = encrypted remote login (Telnet sends passwords in clear text). SSH needs a domain name, a user and RSA keys.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip domain-name spacex.com` | A domain name is required to create the SSH encryption keys. |
| `username admin privilege 15 secret spacexADM1` | Local user `admin` with full rights (privilege 15). Used for SSH, and as backup if the RADIUS server is down. |
| `crypto key generate rsa general-keys modulus 1024` | Create the RSA encryption keys. Without them SSH can't work. You will see "% Generating 1024 bit RSA keys". That's normal. |
| `ip ssh version 2` | Use SSH version 2 (the secure one). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

*(The line `% You already have RSA keys…` in the picture appears only because this device had keys before. On a new device you see only `Generating 1024 bit RSA keys … [OK]`.)*

![TLV-R-BKP step 3.6](images/devices/TLV-R-BKP/g06-ssh.png)

**3.7 AAA + RADIUS + SSH rules (who may log in, from where)**

*Why:* Administrators log in with a user stored on the **RADIUS server** (central management: add/remove an admin in one place). If the server is down, the local user works. SSH is allowed only from the MANAGEMENT VLAN.

```
aaa new-model
radius-server host 192.168.160.1 key spacexRAD
aaa authentication login default group radius local
aaa authentication login CONSOLE local
aaa authorization exec default group radius local
access-list 10 remark only the MANAGEMENT VLAN may open SSH
access-list 10 permit 192.168.100.0 0.0.0.255
line console 0
 login authentication CONSOLE
 exit
line vty 0 4
 transport input ssh
 login authentication default
 access-class 10 in
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `aaa new-model` | Turn on AAA (Authentication, Authorization, Accounting): central login control. |
| `radius-server host 192.168.160.1 key spacexRAD` | The RADIUS server is the branch server `192.168.160.1`, with shared key `spacexRAD`. |
| `aaa authentication login default group radius local` | Remote logins: ask the **RADIUS server** first; if it doesn't answer, use the **local** user. |
| `aaa authentication login CONSOLE local` | A list called `CONSOLE` that uses only the local user, so you never lock yourself out of the console. |
| `aaa authorization exec default group radius local` | Also ask RADIUS which rights the user gets. |
| `access-list 10 remark only the MANAGEMENT VLAN may open SSH` | A comment inside the ACL. |
| `access-list 10 permit 192.168.100.0 0.0.0.255` | Standard ACL 10: allow the MANAGEMENT VLAN `192.168.100.0/24`. |
| `line console 0` | Enter the settings of the **console** (the local CLI tab / blue console cable). |
| ` login authentication CONSOLE` | The console uses the AAA list `CONSOLE` (local user `admin`). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `line vty 0 4` | Enter the settings of the **virtual lines** (remote logins, 0 4). |
| ` transport input ssh` | Allow remote login **only with SSH** (encrypted). Telnet (not encrypted) is blocked. |
| ` login authentication default` | Remote login uses the AAA list `default` (RADIUS server first, then local). |
| ` access-class 10 in` | Only addresses allowed by access-list 10 (the MANAGEMENT VLAN) may open SSH. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-R-BKP step 3.7](images/devices/TLV-R-BKP/g07-aaa.png)

**3.8 Time (NTP) and logs (Syslog)**

*Why:* All devices take the same correct time from the server (needed for logs), and send their messages to the Syslog server.

```
ntp authentication-key 1 md5 spacexNTP
ntp authenticate
ntp trusted-key 1
ntp server 192.168.160.1 key 1
ntp update-calendar
service timestamps log datetime msec
logging host 192.168.160.1
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ntp authentication-key 1 md5 spacexNTP` | NTP key number 1 with password `spacexNTP` (so a fake time server can't be used). |
| `ntp authenticate` | Require authentication for NTP. |
| `ntp trusted-key 1` | Key 1 is trusted. |
| `ntp server 192.168.160.1 key 1` | Take the time from the branch server `192.168.160.1`, using key 1. |
| `ntp update-calendar` | Also update the hardware clock. |
| `service timestamps log datetime msec` | Add date and time to every log message. |
| `logging host 192.168.160.1` | Send all log messages to the Syslog server `192.168.160.1`. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-R-BKP step 3.8](images/devices/TLV-R-BKP/g08-ntp.png)

**4. Save:**

```
end
write memory
```

You must see `[OK]`. **Later, when you come back to this device:** it asks `Username:` → `admin`, `Password:` → `spacexADM1`; then `enable` → `spacexEN1`.

![TLV-R-BKP saved](images/devices/TLV-R-BKP/s-save.png)

**5. ✅ Check** (type in `#` mode):

| Type | You should see |
|---|---|
| `show standby brief` | `Standby` on all 4 groups; Active = `.252` (MAIN) |

<details><summary>📷 Screenshots of these checks (from the tested build)</summary>

![TLV-R-BKP check](images/devices/TLV-R-BKP/c01-show_standby_brief.png)

</details>

Then `Ctrl + S`.

### Yokneam routers (MAIN + BKP)

#### Device 21 of 29: `YOK-R-MAIN` (router 1941)

**What it is:** Yokneam's main router: gateway (HSRP Active) of all Yokneam VLANs.

**Its cables (check before you type):**

* `GigabitEthernet0/0` → `YOK-SW-DIST1` `GigabitEthernet0/1`
* `Serial0/0/0` → `YOK-R-EDGE` `Serial0/0/0`
* `GigabitEthernet0/1` → `YOK-ASA` `GigabitEthernet1/2`

**1. Open it:** click `YOK-R-MAIN` → **CLI** tab → click in the black area. The first time you see *"Would you like to enter the initial configuration dialog? [yes/no]:"* → type `no` → `Enter`. Press `Enter` again until you see `Router>`.

*What the CLI of a brand-new YOK-R-MAIN shows (boot messages; scroll down to the yes/no question)*:

![YOK-R-MAIN first boot](images/devices/YOK-R-MAIN/00-boot.png)

*After you answer `no` and press `Enter`:*

![YOK-R-MAIN prompt](images/devices/YOK-R-MAIN/01-prompt.png)

**2. Enter configuration mode:**

```
enable
configure terminal
```

![YOK-R-MAIN configuration mode](images/devices/YOK-R-MAIN/02-config-mode.png)

The prompt is now `Router(config)#`. (On the ASA, `enable` asks for a password: just press `Enter`.)

**3.1 Basic settings: name, passwords, warning banner**

*Why:* Every device gets a **name** (so you know where you are), an **enable password**, a **console password** and a **warning banner**. This is the first thing the examiner checks.

```
hostname YOK-R-MAIN
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `hostname YOK-R-MAIN` | Name the device `YOK-R-MAIN`. The prompt changes to `YOK-R-MAIN(config)#`, so you always know which device you are on. |
| `no ip domain-lookup` | If you mistype a command, the device would try to look it up as an internet name and freeze for ~30 seconds. This stops that. |
| `enable secret spacexEN1` | Password for the `enable` command. `secret` means it is stored encrypted. |
| `service password-encryption` | Encrypts all the other passwords in the configuration, so nobody can read them on the screen. |
| `banner motd # SpaceX Israel - Authorized access only! #` | Warning message shown to everyone who connects ("authorized access only"). The `#` signs mark the start and end of the text. |
| `line console 0` | Enter the settings of the **console** (the local CLI tab / blue console cable). |
| ` password spacexCON1` | Password needed to open the console. |
| ` login` | Ask for the console password above. |
| ` logging synchronous` | Device messages won't break the line you are typing. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-R-MAIN step 3.1](images/devices/YOK-R-MAIN/g01-basic.png)

**3.2 Router-on-a-stick: one sub-interface per VLAN + HSRP + DHCP relay**

*Why:* The router has **one** cable to the switches but must be the gateway of **4** VLANs. We split the port into 4 sub-interfaces. MAIN and BKP share the virtual gateway `.254` with **HSRP**, so if MAIN fails, BKP takes over without the PCs noticing. `ip helper-address` forwards the PCs' DHCP requests to the server.

```
interface gi0/0
 no shutdown
 exit
interface gi0/0.10
 description MANAGEMENT
 encapsulation dot1Q 10
 ip address 192.168.10.252 255.255.255.0
 standby 10 ip 192.168.10.254
 standby 10 priority 110
 standby 10 preempt
 ip helper-address 192.168.13.1
 exit
interface gi0/0.11
 description SOFTWARE-ENG
 encapsulation dot1Q 11
 ip address 192.168.11.252 255.255.255.0
 standby 11 ip 192.168.11.254
 standby 11 priority 110
 standby 11 preempt
 ip helper-address 192.168.13.1
 exit
interface gi0/0.12
 description AVIONICS
 encapsulation dot1Q 12
 ip address 192.168.12.252 255.255.255.0
 standby 12 ip 192.168.12.254
 standby 12 priority 110
 standby 12 preempt
 ip helper-address 192.168.13.1
 exit
interface gi0/0.13
 description SERVERS
 encapsulation dot1Q 13
 ip address 192.168.13.252 255.255.255.0
 standby 13 ip 192.168.13.254
 standby 13 priority 110
 standby 13 preempt
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface gi0/0` | The physical port towards the distribution switch. It gets no IP itself; the sub-interfaces carry the IPs. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `interface gi0/0.10` | Create **sub-interface** gi0/0.10 for VLAN 10 (MANAGEMENT). One physical port, many logical ports = router-on-a-stick. |
| ` description MANAGEMENT` | Only a label for humans. It shows in `show interfaces`. |
| ` encapsulation dot1Q 10` | This sub-interface handles frames tagged with VLAN 10. |
| ` ip address 192.168.10.252 255.255.255.0` | IP address `192.168.10.252`, mask `255.255.255.0` (MAIN's real address). |
| ` standby 10 ip 192.168.10.254` | **HSRP**: the virtual gateway address `192.168.10.254`, shared by MAIN and BKP. The PCs use this as their Default Gateway. |
| ` standby 10 priority 110` | HSRP priority 110 (default is 100). Higher wins, so **MAIN is Active**. |
| ` standby 10 preempt` | If a router with a higher priority comes back, it takes the Active role back. |
| ` ip helper-address 192.168.13.1` | **DHCP relay**: forward the PCs' DHCP broadcasts to the server `192.168.13.1` (routers don't pass broadcasts). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `interface gi0/0.11` | Create **sub-interface** gi0/0.11 for VLAN 11 (SOFTWARE-ENG). One physical port, many logical ports = router-on-a-stick. |
| ` description SOFTWARE-ENG` | Only a label for humans. It shows in `show interfaces`. |
| ` encapsulation dot1Q 11` | This sub-interface handles frames tagged with VLAN 11. |
| ` ip address 192.168.11.252 255.255.255.0` | IP address `192.168.11.252`, mask `255.255.255.0` (MAIN's real address). |
| ` standby 11 ip 192.168.11.254` | **HSRP**: the virtual gateway address `192.168.11.254`, shared by MAIN and BKP. The PCs use this as their Default Gateway. |
| ` standby 11 priority 110` | HSRP priority 110 (default is 100). Higher wins, so **MAIN is Active**. |
| ` standby 11 preempt` | If a router with a higher priority comes back, it takes the Active role back. |
| ` ip helper-address 192.168.13.1` | **DHCP relay**: forward the PCs' DHCP broadcasts to the server `192.168.13.1` (routers don't pass broadcasts). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `interface gi0/0.12` | Create **sub-interface** gi0/0.12 for VLAN 12 (AVIONICS). One physical port, many logical ports = router-on-a-stick. |
| ` description AVIONICS` | Only a label for humans. It shows in `show interfaces`. |
| ` encapsulation dot1Q 12` | This sub-interface handles frames tagged with VLAN 12. |
| ` ip address 192.168.12.252 255.255.255.0` | IP address `192.168.12.252`, mask `255.255.255.0` (MAIN's real address). |
| ` standby 12 ip 192.168.12.254` | **HSRP**: the virtual gateway address `192.168.12.254`, shared by MAIN and BKP. The PCs use this as their Default Gateway. |
| ` standby 12 priority 110` | HSRP priority 110 (default is 100). Higher wins, so **MAIN is Active**. |
| ` standby 12 preempt` | If a router with a higher priority comes back, it takes the Active role back. |
| ` ip helper-address 192.168.13.1` | **DHCP relay**: forward the PCs' DHCP broadcasts to the server `192.168.13.1` (routers don't pass broadcasts). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `interface gi0/0.13` | Create **sub-interface** gi0/0.13 for VLAN 13 (SERVERS). One physical port, many logical ports = router-on-a-stick. |
| ` description SERVERS` | Only a label for humans. It shows in `show interfaces`. |
| ` encapsulation dot1Q 13` | This sub-interface handles frames tagged with VLAN 13. |
| ` ip address 192.168.13.252 255.255.255.0` | IP address `192.168.13.252`, mask `255.255.255.0` (MAIN's real address). |
| ` standby 13 ip 192.168.13.254` | **HSRP**: the virtual gateway address `192.168.13.254`, shared by MAIN and BKP. The PCs use this as their Default Gateway. |
| ` standby 13 priority 110` | HSRP priority 110 (default is 100). Higher wins, so **MAIN is Active**. |
| ` standby 13 preempt` | If a router with a higher priority comes back, it takes the Active role back. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-R-MAIN step 3.2](images/devices/YOK-R-MAIN/g02a-subif.png)

![YOK-R-MAIN step 3.2](images/devices/YOK-R-MAIN/g02b-subif.png)

**3.3 WAN ports (serial links)**

*Why:* Serial links connect the routers of the WAN.

```
interface s0/0/0
 description to YOK-R-EDGE
 ip address 200.5.0.1 255.255.255.0
 no shutdown
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface s0/0/0` | The **serial** WAN port s0/0/0. |
| ` description to YOK-R-EDGE` | Only a label for humans. It shows in `show interfaces`. |
| ` ip address 200.5.0.1 255.255.255.0` | IP address `200.5.0.1`, mask `255.255.255.0`. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-R-MAIN step 3.3](images/devices/YOK-R-MAIN/g03-wan.png)

**3.4 ACL: a department may not reach the MANAGEMENT VLAN**

*Why:* Security policy: this department may not reach the MANAGEMENT VLAN. Everything else is allowed.

```
ip access-list extended BLOCK-12-TO-MGMT
 deny ip 192.168.12.0 0.0.0.255 192.168.10.0 0.0.0.255
 permit ip any any
 exit
interface gi0/0.12
 ip access-group BLOCK-12-TO-MGMT in
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip access-list extended BLOCK-12-TO-MGMT` | Create a named **extended ACL** `BLOCK-12-TO-MGMT` (a list of allow/deny rules). |
| ` deny ip 192.168.12.0 0.0.0.255 192.168.10.0 0.0.0.255` | Block everything from `192.168.12.0/24` to `192.168.10.0/24` (department → MANAGEMENT). |
| ` permit ip any any` | Allow everything else. (Every ACL ends with an invisible "deny all", so this line is required.) |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `interface gi0/0.12` | Create **sub-interface** gi0/0.12 for VLAN 12 (AVIONICS). One physical port, many logical ports = router-on-a-stick. |
| ` ip access-group BLOCK-12-TO-MGMT in` | Apply the ACL to traffic **entering** this sub-interface (from the department's PCs). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-R-MAIN step 3.4](images/devices/YOK-R-MAIN/g04-acl.png)

**3.5 EIGRP routing**

*Why:* Yokneam uses EIGRP (Cisco's routing protocol) instead of OSPF, as written in your proposal.

```
router eigrp 20
 network 192.168.10.0 0.0.0.255
 network 192.168.11.0 0.0.0.255
 network 192.168.12.0 0.0.0.255
 network 192.168.13.0 0.0.0.255
 network 200.5.0.0 0.0.0.255
 no auto-summary
 network 10.10.10.0 0.0.0.255
 redistribute static
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `router eigrp 20` | Start EIGRP, autonomous system 20. All Yokneam routers must use the same number. |
| ` network 192.168.10.0 0.0.0.255` | Run EIGRP on interfaces in `192.168.10.0/24`. |
| ` network 192.168.11.0 0.0.0.255` | Run EIGRP on interfaces in `192.168.11.0/24`. |
| ` network 192.168.12.0 0.0.0.255` | Run EIGRP on interfaces in `192.168.12.0/24`. |
| ` network 192.168.13.0 0.0.0.255` | Run EIGRP on interfaces in `192.168.13.0/24`. |
| ` network 200.5.0.0 0.0.0.255` | Run EIGRP on interfaces in `200.5.0.0/24`. |
| ` no auto-summary` | Don't summarize networks to classful borders (needed for correct routing). |
| ` network 10.10.10.0 0.0.0.255` | Run EIGRP on interfaces in `10.10.10.0/24`. |
| ` redistribute static` | Advertise the static default route (to the ASA) to the other Yokneam routers. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-R-MAIN step 3.5](images/devices/YOK-R-MAIN/g05-eigrp.png)

**3.6 Port towards the ASA firewall**

*Why:* In Yokneam the internet goes through the ASA firewall, not through the EDGE router.

```
interface gi0/1
 description to YOK-ASA inside
 ip address 10.10.10.2 255.255.255.0
 no shutdown
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface gi0/1` | Port towards the ASA firewall. |
| ` description to YOK-ASA inside` | Only a label for humans. It shows in `show interfaces`. |
| ` ip address 10.10.10.2 255.255.255.0` | IP address `10.10.10.2`, mask `255.255.255.0`. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-R-MAIN step 3.6](images/devices/YOK-R-MAIN/g06-toasa.png)

**3.7 Default route (the way to the internet)**

*Why:* Every packet to an unknown destination (= the internet) follows the default route.

```
ip route 0.0.0.0 0.0.0.0 10.10.10.1
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip route 0.0.0.0 0.0.0.0 10.10.10.1` | **Default route**: everything unknown (the internet) goes to `10.10.10.1`. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-R-MAIN step 3.7](images/devices/YOK-R-MAIN/g07-default.png)

**3.8 SSH (encrypted remote management)**

*Why:* SSH = encrypted remote login (Telnet sends passwords in clear text). SSH needs a domain name, a user and RSA keys.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip domain-name spacex.com` | A domain name is required to create the SSH encryption keys. |
| `username admin privilege 15 secret spacexADM1` | Local user `admin` with full rights (privilege 15). Used for SSH, and as backup if the RADIUS server is down. |
| `crypto key generate rsa general-keys modulus 1024` | Create the RSA encryption keys. Without them SSH can't work. You will see "% Generating 1024 bit RSA keys". That's normal. |
| `ip ssh version 2` | Use SSH version 2 (the secure one). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

*(The line `% You already have RSA keys…` in the picture appears only because this device had keys before. On a new device you see only `Generating 1024 bit RSA keys … [OK]`.)*

![YOK-R-MAIN step 3.8](images/devices/YOK-R-MAIN/g08-ssh.png)

**3.9 AAA + RADIUS + SSH rules (who may log in, from where)**

*Why:* Administrators log in with a user stored on the **RADIUS server** (central management: add/remove an admin in one place). If the server is down, the local user works. SSH is allowed only from the MANAGEMENT VLAN.

```
aaa new-model
radius-server host 192.168.13.1 key spacexRAD
aaa authentication login default group radius local
aaa authentication login CONSOLE local
aaa authorization exec default group radius local
access-list 10 remark only the MANAGEMENT VLAN may open SSH
access-list 10 permit 192.168.10.0 0.0.0.255
line console 0
 login authentication CONSOLE
 exit
line vty 0 4
 transport input ssh
 login authentication default
 access-class 10 in
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `aaa new-model` | Turn on AAA (Authentication, Authorization, Accounting): central login control. |
| `radius-server host 192.168.13.1 key spacexRAD` | The RADIUS server is the branch server `192.168.13.1`, with shared key `spacexRAD`. |
| `aaa authentication login default group radius local` | Remote logins: ask the **RADIUS server** first; if it doesn't answer, use the **local** user. |
| `aaa authentication login CONSOLE local` | A list called `CONSOLE` that uses only the local user, so you never lock yourself out of the console. |
| `aaa authorization exec default group radius local` | Also ask RADIUS which rights the user gets. |
| `access-list 10 remark only the MANAGEMENT VLAN may open SSH` | A comment inside the ACL. |
| `access-list 10 permit 192.168.10.0 0.0.0.255` | Standard ACL 10: allow the MANAGEMENT VLAN `192.168.10.0/24`. |
| `line console 0` | Enter the settings of the **console** (the local CLI tab / blue console cable). |
| ` login authentication CONSOLE` | The console uses the AAA list `CONSOLE` (local user `admin`). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `line vty 0 4` | Enter the settings of the **virtual lines** (remote logins, 0 4). |
| ` transport input ssh` | Allow remote login **only with SSH** (encrypted). Telnet (not encrypted) is blocked. |
| ` login authentication default` | Remote login uses the AAA list `default` (RADIUS server first, then local). |
| ` access-class 10 in` | Only addresses allowed by access-list 10 (the MANAGEMENT VLAN) may open SSH. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-R-MAIN step 3.9](images/devices/YOK-R-MAIN/g09-aaa.png)

**3.10 Time (NTP) and logs (Syslog)**

*Why:* All devices take the same correct time from the server (needed for logs), and send their messages to the Syslog server.

```
ntp authentication-key 1 md5 spacexNTP
ntp authenticate
ntp trusted-key 1
ntp server 192.168.13.1 key 1
ntp update-calendar
service timestamps log datetime msec
logging host 192.168.13.1
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ntp authentication-key 1 md5 spacexNTP` | NTP key number 1 with password `spacexNTP` (so a fake time server can't be used). |
| `ntp authenticate` | Require authentication for NTP. |
| `ntp trusted-key 1` | Key 1 is trusted. |
| `ntp server 192.168.13.1 key 1` | Take the time from the branch server `192.168.13.1`, using key 1. |
| `ntp update-calendar` | Also update the hardware clock. |
| `service timestamps log datetime msec` | Add date and time to every log message. |
| `logging host 192.168.13.1` | Send all log messages to the Syslog server `192.168.13.1`. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-R-MAIN step 3.10](images/devices/YOK-R-MAIN/g10-ntp.png)

**4. Save:**

```
end
write memory
```

You must see `[OK]`. **Later, when you come back to this device:** it asks `Username:` → `admin`, `Password:` → `spacexADM1`; then `enable` → `spacexEN1`.

![YOK-R-MAIN saved](images/devices/YOK-R-MAIN/s-save.png)

**5. ✅ Check** (type in `#` mode):

| Type | You should see |
|---|---|
| `show ip interface brief` | all `GigabitEthernet0/0.x` sub-interfaces `up up`; Serial0/0/0 `up up` after the EDGE is configured |
| `show standby brief` | after BKP is configured: `Active` on all 4 groups, Virtual IP `.254` |

<details><summary>📷 Screenshots of these checks (from the tested build)</summary>

![YOK-R-MAIN check](images/devices/YOK-R-MAIN/c01-show_ip_interface_brief.png)

![YOK-R-MAIN check](images/devices/YOK-R-MAIN/c02-show_standby_brief.png)

</details>

Then `Ctrl + S`.

#### Device 22 of 29: `YOK-R-BKP` (router 1941)

**What it is:** Yokneam's backup router (HSRP Standby). Takes over if MAIN fails.

**Its cables (check before you type):**

* `GigabitEthernet0/0` → `YOK-MLS-CORE` `GigabitEthernet0/1`
* `Serial0/0/0` → `YOK-R-EDGE` `Serial0/0/1`

**1. Open it:** click `YOK-R-BKP` → **CLI** tab → click in the black area. The first time you see *"Would you like to enter the initial configuration dialog? [yes/no]:"* → type `no` → `Enter`. Press `Enter` again until you see `Router>`.

*What the CLI of a brand-new YOK-R-BKP shows (boot messages; scroll down to the yes/no question)*:

![YOK-R-BKP first boot](images/devices/YOK-R-BKP/00-boot.png)

*After you answer `no` and press `Enter`:*

![YOK-R-BKP prompt](images/devices/YOK-R-BKP/01-prompt.png)

**2. Enter configuration mode:**

```
enable
configure terminal
```

![YOK-R-BKP configuration mode](images/devices/YOK-R-BKP/02-config-mode.png)

The prompt is now `Router(config)#`. (On the ASA, `enable` asks for a password: just press `Enter`.)

**3.1 Basic settings: name, passwords, warning banner**

*Why:* Every device gets a **name** (so you know where you are), an **enable password**, a **console password** and a **warning banner**. This is the first thing the examiner checks.

```
hostname YOK-R-BKP
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `hostname YOK-R-BKP` | Name the device `YOK-R-BKP`. The prompt changes to `YOK-R-BKP(config)#`, so you always know which device you are on. |
| `no ip domain-lookup` | If you mistype a command, the device would try to look it up as an internet name and freeze for ~30 seconds. This stops that. |
| `enable secret spacexEN1` | Password for the `enable` command. `secret` means it is stored encrypted. |
| `service password-encryption` | Encrypts all the other passwords in the configuration, so nobody can read them on the screen. |
| `banner motd # SpaceX Israel - Authorized access only! #` | Warning message shown to everyone who connects ("authorized access only"). The `#` signs mark the start and end of the text. |
| `line console 0` | Enter the settings of the **console** (the local CLI tab / blue console cable). |
| ` password spacexCON1` | Password needed to open the console. |
| ` login` | Ask for the console password above. |
| ` logging synchronous` | Device messages won't break the line you are typing. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-R-BKP step 3.1](images/devices/YOK-R-BKP/g01-basic.png)

**3.2 Router-on-a-stick: one sub-interface per VLAN + HSRP + DHCP relay**

*Why:* The router has **one** cable to the switches but must be the gateway of **4** VLANs. We split the port into 4 sub-interfaces. MAIN and BKP share the virtual gateway `.254` with **HSRP**, so if MAIN fails, BKP takes over without the PCs noticing. `ip helper-address` forwards the PCs' DHCP requests to the server.

```
interface gi0/0
 no shutdown
 exit
interface gi0/0.10
 description MANAGEMENT
 encapsulation dot1Q 10
 ip address 192.168.10.253 255.255.255.0
 standby 10 ip 192.168.10.254
 standby 10 preempt
 ip helper-address 192.168.13.1
 exit
interface gi0/0.11
 description SOFTWARE-ENG
 encapsulation dot1Q 11
 ip address 192.168.11.253 255.255.255.0
 standby 11 ip 192.168.11.254
 standby 11 preempt
 ip helper-address 192.168.13.1
 exit
interface gi0/0.12
 description AVIONICS
 encapsulation dot1Q 12
 ip address 192.168.12.253 255.255.255.0
 standby 12 ip 192.168.12.254
 standby 12 preempt
 ip helper-address 192.168.13.1
 exit
interface gi0/0.13
 description SERVERS
 encapsulation dot1Q 13
 ip address 192.168.13.253 255.255.255.0
 standby 13 ip 192.168.13.254
 standby 13 preempt
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface gi0/0` | The physical port towards the distribution switch. It gets no IP itself; the sub-interfaces carry the IPs. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `interface gi0/0.10` | Create **sub-interface** gi0/0.10 for VLAN 10 (MANAGEMENT). One physical port, many logical ports = router-on-a-stick. |
| ` description MANAGEMENT` | Only a label for humans. It shows in `show interfaces`. |
| ` encapsulation dot1Q 10` | This sub-interface handles frames tagged with VLAN 10. |
| ` ip address 192.168.10.253 255.255.255.0` | IP address `192.168.10.253`, mask `255.255.255.0` (BKP's real address). |
| ` standby 10 ip 192.168.10.254` | **HSRP**: the virtual gateway address `192.168.10.254`, shared by MAIN and BKP. The PCs use this as their Default Gateway. |
| ` standby 10 preempt` | If a router with a higher priority comes back, it takes the Active role back. |
| ` ip helper-address 192.168.13.1` | **DHCP relay**: forward the PCs' DHCP broadcasts to the server `192.168.13.1` (routers don't pass broadcasts). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `interface gi0/0.11` | Create **sub-interface** gi0/0.11 for VLAN 11 (SOFTWARE-ENG). One physical port, many logical ports = router-on-a-stick. |
| ` description SOFTWARE-ENG` | Only a label for humans. It shows in `show interfaces`. |
| ` encapsulation dot1Q 11` | This sub-interface handles frames tagged with VLAN 11. |
| ` ip address 192.168.11.253 255.255.255.0` | IP address `192.168.11.253`, mask `255.255.255.0` (BKP's real address). |
| ` standby 11 ip 192.168.11.254` | **HSRP**: the virtual gateway address `192.168.11.254`, shared by MAIN and BKP. The PCs use this as their Default Gateway. |
| ` standby 11 preempt` | If a router with a higher priority comes back, it takes the Active role back. |
| ` ip helper-address 192.168.13.1` | **DHCP relay**: forward the PCs' DHCP broadcasts to the server `192.168.13.1` (routers don't pass broadcasts). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `interface gi0/0.12` | Create **sub-interface** gi0/0.12 for VLAN 12 (AVIONICS). One physical port, many logical ports = router-on-a-stick. |
| ` description AVIONICS` | Only a label for humans. It shows in `show interfaces`. |
| ` encapsulation dot1Q 12` | This sub-interface handles frames tagged with VLAN 12. |
| ` ip address 192.168.12.253 255.255.255.0` | IP address `192.168.12.253`, mask `255.255.255.0` (BKP's real address). |
| ` standby 12 ip 192.168.12.254` | **HSRP**: the virtual gateway address `192.168.12.254`, shared by MAIN and BKP. The PCs use this as their Default Gateway. |
| ` standby 12 preempt` | If a router with a higher priority comes back, it takes the Active role back. |
| ` ip helper-address 192.168.13.1` | **DHCP relay**: forward the PCs' DHCP broadcasts to the server `192.168.13.1` (routers don't pass broadcasts). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `interface gi0/0.13` | Create **sub-interface** gi0/0.13 for VLAN 13 (SERVERS). One physical port, many logical ports = router-on-a-stick. |
| ` description SERVERS` | Only a label for humans. It shows in `show interfaces`. |
| ` encapsulation dot1Q 13` | This sub-interface handles frames tagged with VLAN 13. |
| ` ip address 192.168.13.253 255.255.255.0` | IP address `192.168.13.253`, mask `255.255.255.0` (BKP's real address). |
| ` standby 13 ip 192.168.13.254` | **HSRP**: the virtual gateway address `192.168.13.254`, shared by MAIN and BKP. The PCs use this as their Default Gateway. |
| ` standby 13 preempt` | If a router with a higher priority comes back, it takes the Active role back. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-R-BKP step 3.2](images/devices/YOK-R-BKP/g02a-subif.png)

![YOK-R-BKP step 3.2](images/devices/YOK-R-BKP/g02b-subif.png)

**3.3 WAN ports (serial links)**

*Why:* Serial links connect the routers of the WAN.

```
interface s0/0/0
 description to YOK-R-EDGE
 ip address 200.6.0.1 255.255.255.0
 no shutdown
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface s0/0/0` | The **serial** WAN port s0/0/0. |
| ` description to YOK-R-EDGE` | Only a label for humans. It shows in `show interfaces`. |
| ` ip address 200.6.0.1 255.255.255.0` | IP address `200.6.0.1`, mask `255.255.255.0`. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-R-BKP step 3.3](images/devices/YOK-R-BKP/g03-wan.png)

**3.4 ACL: a department may not reach the MANAGEMENT VLAN**

*Why:* Security policy: this department may not reach the MANAGEMENT VLAN. Everything else is allowed.

```
ip access-list extended BLOCK-12-TO-MGMT
 deny ip 192.168.12.0 0.0.0.255 192.168.10.0 0.0.0.255
 permit ip any any
 exit
interface gi0/0.12
 ip access-group BLOCK-12-TO-MGMT in
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip access-list extended BLOCK-12-TO-MGMT` | Create a named **extended ACL** `BLOCK-12-TO-MGMT` (a list of allow/deny rules). |
| ` deny ip 192.168.12.0 0.0.0.255 192.168.10.0 0.0.0.255` | Block everything from `192.168.12.0/24` to `192.168.10.0/24` (department → MANAGEMENT). |
| ` permit ip any any` | Allow everything else. (Every ACL ends with an invisible "deny all", so this line is required.) |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `interface gi0/0.12` | Create **sub-interface** gi0/0.12 for VLAN 12 (AVIONICS). One physical port, many logical ports = router-on-a-stick. |
| ` ip access-group BLOCK-12-TO-MGMT in` | Apply the ACL to traffic **entering** this sub-interface (from the department's PCs). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-R-BKP step 3.4](images/devices/YOK-R-BKP/g04-acl.png)

**3.5 EIGRP routing**

*Why:* Yokneam uses EIGRP (Cisco's routing protocol) instead of OSPF, as written in your proposal.

```
router eigrp 20
 network 192.168.10.0 0.0.0.255
 network 192.168.11.0 0.0.0.255
 network 192.168.12.0 0.0.0.255
 network 192.168.13.0 0.0.0.255
 network 200.6.0.0 0.0.0.255
 no auto-summary
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `router eigrp 20` | Start EIGRP, autonomous system 20. All Yokneam routers must use the same number. |
| ` network 192.168.10.0 0.0.0.255` | Run EIGRP on interfaces in `192.168.10.0/24`. |
| ` network 192.168.11.0 0.0.0.255` | Run EIGRP on interfaces in `192.168.11.0/24`. |
| ` network 192.168.12.0 0.0.0.255` | Run EIGRP on interfaces in `192.168.12.0/24`. |
| ` network 192.168.13.0 0.0.0.255` | Run EIGRP on interfaces in `192.168.13.0/24`. |
| ` network 200.6.0.0 0.0.0.255` | Run EIGRP on interfaces in `200.6.0.0/24`. |
| ` no auto-summary` | Don't summarize networks to classful borders (needed for correct routing). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-R-BKP step 3.5](images/devices/YOK-R-BKP/g05-eigrp.png)

**3.6 SSH (encrypted remote management)**

*Why:* SSH = encrypted remote login (Telnet sends passwords in clear text). SSH needs a domain name, a user and RSA keys.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip domain-name spacex.com` | A domain name is required to create the SSH encryption keys. |
| `username admin privilege 15 secret spacexADM1` | Local user `admin` with full rights (privilege 15). Used for SSH, and as backup if the RADIUS server is down. |
| `crypto key generate rsa general-keys modulus 1024` | Create the RSA encryption keys. Without them SSH can't work. You will see "% Generating 1024 bit RSA keys". That's normal. |
| `ip ssh version 2` | Use SSH version 2 (the secure one). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

*(The line `% You already have RSA keys…` in the picture appears only because this device had keys before. On a new device you see only `Generating 1024 bit RSA keys … [OK]`.)*

![YOK-R-BKP step 3.6](images/devices/YOK-R-BKP/g06-ssh.png)

**3.7 AAA + RADIUS + SSH rules (who may log in, from where)**

*Why:* Administrators log in with a user stored on the **RADIUS server** (central management: add/remove an admin in one place). If the server is down, the local user works. SSH is allowed only from the MANAGEMENT VLAN.

```
aaa new-model
radius-server host 192.168.13.1 key spacexRAD
aaa authentication login default group radius local
aaa authentication login CONSOLE local
aaa authorization exec default group radius local
access-list 10 remark only the MANAGEMENT VLAN may open SSH
access-list 10 permit 192.168.10.0 0.0.0.255
line console 0
 login authentication CONSOLE
 exit
line vty 0 4
 transport input ssh
 login authentication default
 access-class 10 in
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `aaa new-model` | Turn on AAA (Authentication, Authorization, Accounting): central login control. |
| `radius-server host 192.168.13.1 key spacexRAD` | The RADIUS server is the branch server `192.168.13.1`, with shared key `spacexRAD`. |
| `aaa authentication login default group radius local` | Remote logins: ask the **RADIUS server** first; if it doesn't answer, use the **local** user. |
| `aaa authentication login CONSOLE local` | A list called `CONSOLE` that uses only the local user, so you never lock yourself out of the console. |
| `aaa authorization exec default group radius local` | Also ask RADIUS which rights the user gets. |
| `access-list 10 remark only the MANAGEMENT VLAN may open SSH` | A comment inside the ACL. |
| `access-list 10 permit 192.168.10.0 0.0.0.255` | Standard ACL 10: allow the MANAGEMENT VLAN `192.168.10.0/24`. |
| `line console 0` | Enter the settings of the **console** (the local CLI tab / blue console cable). |
| ` login authentication CONSOLE` | The console uses the AAA list `CONSOLE` (local user `admin`). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `line vty 0 4` | Enter the settings of the **virtual lines** (remote logins, 0 4). |
| ` transport input ssh` | Allow remote login **only with SSH** (encrypted). Telnet (not encrypted) is blocked. |
| ` login authentication default` | Remote login uses the AAA list `default` (RADIUS server first, then local). |
| ` access-class 10 in` | Only addresses allowed by access-list 10 (the MANAGEMENT VLAN) may open SSH. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-R-BKP step 3.7](images/devices/YOK-R-BKP/g07-aaa.png)

**3.8 Time (NTP) and logs (Syslog)**

*Why:* All devices take the same correct time from the server (needed for logs), and send their messages to the Syslog server.

```
ntp authentication-key 1 md5 spacexNTP
ntp authenticate
ntp trusted-key 1
ntp server 192.168.13.1 key 1
ntp update-calendar
service timestamps log datetime msec
logging host 192.168.13.1
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ntp authentication-key 1 md5 spacexNTP` | NTP key number 1 with password `spacexNTP` (so a fake time server can't be used). |
| `ntp authenticate` | Require authentication for NTP. |
| `ntp trusted-key 1` | Key 1 is trusted. |
| `ntp server 192.168.13.1 key 1` | Take the time from the branch server `192.168.13.1`, using key 1. |
| `ntp update-calendar` | Also update the hardware clock. |
| `service timestamps log datetime msec` | Add date and time to every log message. |
| `logging host 192.168.13.1` | Send all log messages to the Syslog server `192.168.13.1`. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-R-BKP step 3.8](images/devices/YOK-R-BKP/g08-ntp.png)

**4. Save:**

```
end
write memory
```

You must see `[OK]`. **Later, when you come back to this device:** it asks `Username:` → `admin`, `Password:` → `spacexADM1`; then `enable` → `spacexEN1`.

![YOK-R-BKP saved](images/devices/YOK-R-BKP/s-save.png)

**5. ✅ Check** (type in `#` mode):

| Type | You should see |
|---|---|
| `show standby brief` | `Standby` on all 4 groups; Active = `.252` (MAIN) |

<details><summary>📷 Screenshots of these checks (from the tested build)</summary>

![YOK-R-BKP check](images/devices/YOK-R-BKP/c01-show_standby_brief.png)

</details>

Then `Ctrl + S`.

### Mitzpe Ramon routers (MAIN + BKP)

#### Device 23 of 29: `MR-R-MAIN` (router 1941)

**What it is:** Mitzpe Ramon's main router: gateway (HSRP Active) of all Mitzpe Ramon VLANs.

**Its cables (check before you type):**

* `GigabitEthernet0/0` → `MR-SW-DIST1` `GigabitEthernet0/1`
* `Serial0/0/0` → `MR-R-EDGE` `Serial0/0/0`

**1. Open it:** click `MR-R-MAIN` → **CLI** tab → click in the black area. The first time you see *"Would you like to enter the initial configuration dialog? [yes/no]:"* → type `no` → `Enter`. Press `Enter` again until you see `Router>`.

*What the CLI of a brand-new MR-R-MAIN shows (boot messages; scroll down to the yes/no question)*:

![MR-R-MAIN first boot](images/devices/MR-R-MAIN/00-boot.png)

*After you answer `no` and press `Enter`:*

![MR-R-MAIN prompt](images/devices/MR-R-MAIN/01-prompt.png)

**2. Enter configuration mode:**

```
enable
configure terminal
```

![MR-R-MAIN configuration mode](images/devices/MR-R-MAIN/02-config-mode.png)

The prompt is now `Router(config)#`. (On the ASA, `enable` asks for a password: just press `Enter`.)

**3.1 Basic settings: name, passwords, warning banner**

*Why:* Every device gets a **name** (so you know where you are), an **enable password**, a **console password** and a **warning banner**. This is the first thing the examiner checks.

```
hostname MR-R-MAIN
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `hostname MR-R-MAIN` | Name the device `MR-R-MAIN`. The prompt changes to `MR-R-MAIN(config)#`, so you always know which device you are on. |
| `no ip domain-lookup` | If you mistype a command, the device would try to look it up as an internet name and freeze for ~30 seconds. This stops that. |
| `enable secret spacexEN1` | Password for the `enable` command. `secret` means it is stored encrypted. |
| `service password-encryption` | Encrypts all the other passwords in the configuration, so nobody can read them on the screen. |
| `banner motd # SpaceX Israel - Authorized access only! #` | Warning message shown to everyone who connects ("authorized access only"). The `#` signs mark the start and end of the text. |
| `line console 0` | Enter the settings of the **console** (the local CLI tab / blue console cable). |
| ` password spacexCON1` | Password needed to open the console. |
| ` login` | Ask for the console password above. |
| ` logging synchronous` | Device messages won't break the line you are typing. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-R-MAIN step 3.1](images/devices/MR-R-MAIN/g01-basic.png)

**3.2 Router-on-a-stick: one sub-interface per VLAN + HSRP + DHCP relay**

*Why:* The router has **one** cable to the switches but must be the gateway of **4** VLANs. We split the port into 4 sub-interfaces. MAIN and BKP share the virtual gateway `.254` with **HSRP**, so if MAIN fails, BKP takes over without the PCs noticing. `ip helper-address` forwards the PCs' DHCP requests to the server.

```
interface gi0/0
 no shutdown
 exit
interface gi0/0.180
 description MANAGEMENT
 encapsulation dot1Q 180
 ip address 192.168.180.252 255.255.255.0
 standby 180 ip 192.168.180.254
 standby 180 priority 110
 standby 180 preempt
 ip helper-address 192.168.210.1
 ip nat inside
 exit
interface gi0/0.190
 description GROUND-STATION
 encapsulation dot1Q 190
 ip address 192.168.190.252 255.255.255.0
 standby 190 ip 192.168.190.254
 standby 190 priority 110
 standby 190 preempt
 ip helper-address 192.168.210.1
 ip nat inside
 exit
interface gi0/0.200
 description SATELLITE-CTRL
 encapsulation dot1Q 200
 ip address 192.168.200.252 255.255.255.0
 standby 200 ip 192.168.200.254
 standby 200 priority 110
 standby 200 preempt
 ip helper-address 192.168.210.1
 ip nat inside
 exit
interface gi0/0.210
 description SERVERS
 encapsulation dot1Q 210
 ip address 192.168.210.252 255.255.255.0
 standby 210 ip 192.168.210.254
 standby 210 priority 110
 standby 210 preempt
 ip nat inside
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface gi0/0` | The physical port towards the distribution switch. It gets no IP itself; the sub-interfaces carry the IPs. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `interface gi0/0.180` | Create **sub-interface** gi0/0.180 for VLAN 180 (MANAGEMENT). One physical port, many logical ports = router-on-a-stick. |
| ` description MANAGEMENT` | Only a label for humans. It shows in `show interfaces`. |
| ` encapsulation dot1Q 180` | This sub-interface handles frames tagged with VLAN 180. |
| ` ip address 192.168.180.252 255.255.255.0` | IP address `192.168.180.252`, mask `255.255.255.0` (MAIN's real address). |
| ` standby 180 ip 192.168.180.254` | **HSRP**: the virtual gateway address `192.168.180.254`, shared by MAIN and BKP. The PCs use this as their Default Gateway. |
| ` standby 180 priority 110` | HSRP priority 110 (default is 100). Higher wins, so **MAIN is Active**. |
| ` standby 180 preempt` | If a router with a higher priority comes back, it takes the Active role back. |
| ` ip helper-address 192.168.210.1` | **DHCP relay**: forward the PCs' DHCP broadcasts to the server `192.168.210.1` (routers don't pass broadcasts). |
| ` ip nat inside` | NAT: this interface faces the **inside** (private) network. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `interface gi0/0.190` | Create **sub-interface** gi0/0.190 for VLAN 190 (GROUND-STATION). One physical port, many logical ports = router-on-a-stick. |
| ` description GROUND-STATION` | Only a label for humans. It shows in `show interfaces`. |
| ` encapsulation dot1Q 190` | This sub-interface handles frames tagged with VLAN 190. |
| ` ip address 192.168.190.252 255.255.255.0` | IP address `192.168.190.252`, mask `255.255.255.0` (MAIN's real address). |
| ` standby 190 ip 192.168.190.254` | **HSRP**: the virtual gateway address `192.168.190.254`, shared by MAIN and BKP. The PCs use this as their Default Gateway. |
| ` standby 190 priority 110` | HSRP priority 110 (default is 100). Higher wins, so **MAIN is Active**. |
| ` standby 190 preempt` | If a router with a higher priority comes back, it takes the Active role back. |
| ` ip helper-address 192.168.210.1` | **DHCP relay**: forward the PCs' DHCP broadcasts to the server `192.168.210.1` (routers don't pass broadcasts). |
| ` ip nat inside` | NAT: this interface faces the **inside** (private) network. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `interface gi0/0.200` | Create **sub-interface** gi0/0.200 for VLAN 200 (SATELLITE-CTRL). One physical port, many logical ports = router-on-a-stick. |
| ` description SATELLITE-CTRL` | Only a label for humans. It shows in `show interfaces`. |
| ` encapsulation dot1Q 200` | This sub-interface handles frames tagged with VLAN 200. |
| ` ip address 192.168.200.252 255.255.255.0` | IP address `192.168.200.252`, mask `255.255.255.0` (MAIN's real address). |
| ` standby 200 ip 192.168.200.254` | **HSRP**: the virtual gateway address `192.168.200.254`, shared by MAIN and BKP. The PCs use this as their Default Gateway. |
| ` standby 200 priority 110` | HSRP priority 110 (default is 100). Higher wins, so **MAIN is Active**. |
| ` standby 200 preempt` | If a router with a higher priority comes back, it takes the Active role back. |
| ` ip helper-address 192.168.210.1` | **DHCP relay**: forward the PCs' DHCP broadcasts to the server `192.168.210.1` (routers don't pass broadcasts). |
| ` ip nat inside` | NAT: this interface faces the **inside** (private) network. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `interface gi0/0.210` | Create **sub-interface** gi0/0.210 for VLAN 210 (SERVERS). One physical port, many logical ports = router-on-a-stick. |
| ` description SERVERS` | Only a label for humans. It shows in `show interfaces`. |
| ` encapsulation dot1Q 210` | This sub-interface handles frames tagged with VLAN 210. |
| ` ip address 192.168.210.252 255.255.255.0` | IP address `192.168.210.252`, mask `255.255.255.0` (MAIN's real address). |
| ` standby 210 ip 192.168.210.254` | **HSRP**: the virtual gateway address `192.168.210.254`, shared by MAIN and BKP. The PCs use this as their Default Gateway. |
| ` standby 210 priority 110` | HSRP priority 110 (default is 100). Higher wins, so **MAIN is Active**. |
| ` standby 210 preempt` | If a router with a higher priority comes back, it takes the Active role back. |
| ` ip nat inside` | NAT: this interface faces the **inside** (private) network. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-R-MAIN step 3.2](images/devices/MR-R-MAIN/g02a-subif.png)

![MR-R-MAIN step 3.2](images/devices/MR-R-MAIN/g02b-subif.png)

**3.3 WAN ports (serial links)**

*Why:* Serial links connect the routers of the WAN.

```
interface s0/0/0
 description to MR-R-EDGE
 ip address 200.8.0.1 255.255.255.0
 ip nat outside
 no shutdown
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface s0/0/0` | The **serial** WAN port s0/0/0. |
| ` description to MR-R-EDGE` | Only a label for humans. It shows in `show interfaces`. |
| ` ip address 200.8.0.1 255.255.255.0` | IP address `200.8.0.1`, mask `255.255.255.0`. |
| ` ip nat outside` | NAT: this interface faces the **outside** (internet). |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-R-MAIN step 3.3](images/devices/MR-R-MAIN/g03-wan.png)

**3.4 ACL: a department may not reach the MANAGEMENT VLAN**

*Why:* Security policy: this department may not reach the MANAGEMENT VLAN. Everything else is allowed.

```
ip access-list extended BLOCK-200-TO-MGMT
 deny ip 192.168.200.0 0.0.0.255 192.168.180.0 0.0.0.255
 permit ip any any
 exit
interface gi0/0.200
 ip access-group BLOCK-200-TO-MGMT in
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip access-list extended BLOCK-200-TO-MGMT` | Create a named **extended ACL** `BLOCK-200-TO-MGMT` (a list of allow/deny rules). |
| ` deny ip 192.168.200.0 0.0.0.255 192.168.180.0 0.0.0.255` | Block everything from `192.168.200.0/24` to `192.168.180.0/24` (department → MANAGEMENT). |
| ` permit ip any any` | Allow everything else. (Every ACL ends with an invisible "deny all", so this line is required.) |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `interface gi0/0.200` | Create **sub-interface** gi0/0.200 for VLAN 200 (SATELLITE-CTRL). One physical port, many logical ports = router-on-a-stick. |
| ` ip access-group BLOCK-200-TO-MGMT in` | Apply the ACL to traffic **entering** this sub-interface (from the department's PCs). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-R-MAIN step 3.4](images/devices/MR-R-MAIN/g04-acl.png)

**3.5 OSPF routing**

*Why:* OSPF lets the routers tell each other which networks they know, so every router learns the way to every network automatically.

```
router ospf 1
 router-id 3.3.3.1
 network 192.168.180.0 0.0.0.255 area 1
 network 192.168.190.0 0.0.0.255 area 1
 network 192.168.200.0 0.0.0.255 area 1
 network 192.168.210.0 0.0.0.255 area 1
 network 200.8.0.0 0.0.0.255 area 1
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `router ospf 1` | Start OSPF, process number 1 (only local meaning). |
| ` router-id 3.3.3.1` | The router's OSPF name `3.3.3.1`. You will see it in `show ip ospf neighbor`. |
| ` network 192.168.180.0 0.0.0.255 area 1` | Run OSPF on interfaces in `192.168.180.0` (wildcard `0.0.0.255` = /24) and put them in **area 1**. |
| ` network 192.168.190.0 0.0.0.255 area 1` | Run OSPF on interfaces in `192.168.190.0` (wildcard `0.0.0.255` = /24) and put them in **area 1**. |
| ` network 192.168.200.0 0.0.0.255 area 1` | Run OSPF on interfaces in `192.168.200.0` (wildcard `0.0.0.255` = /24) and put them in **area 1**. |
| ` network 192.168.210.0 0.0.0.255 area 1` | Run OSPF on interfaces in `192.168.210.0` (wildcard `0.0.0.255` = /24) and put them in **area 1**. |
| ` network 200.8.0.0 0.0.0.255 area 1` | Run OSPF on interfaces in `200.8.0.0` (wildcard `0.0.0.255` = /24) and put them in **area 1**. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-R-MAIN step 3.5](images/devices/MR-R-MAIN/g05-ospf.png)

**3.6 PAT (NAT overload) for the internet**

*Why:* Private addresses (192.168.x.x) don't work on the internet. PAT replaces them with the router's public address.

```
ip access-list extended NAT-MR
 deny ip any 192.168.0.0 0.0.255.255
 permit ip 192.168.180.0 0.0.0.255 any
 permit ip 192.168.190.0 0.0.0.255 any
 permit ip 192.168.200.0 0.0.0.255 any
 permit ip 192.168.210.0 0.0.0.255 any
 exit
ip nat inside source list NAT-MR interface s0/0/0 overload
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip access-list extended NAT-MR` | Create a named **extended ACL** `NAT-MR` (a list of allow/deny rules). |
| ` deny ip any 192.168.0.0 0.0.255.255` | **Don't** translate traffic going to the company's own networks (the other branches must see real addresses). |
| ` permit ip 192.168.180.0 0.0.0.255 any` | Translate traffic from `192.168.180.0/24` to anywhere else (internet). |
| ` permit ip 192.168.190.0 0.0.0.255 any` | Translate traffic from `192.168.190.0/24` to anywhere else (internet). |
| ` permit ip 192.168.200.0 0.0.0.255 any` | Translate traffic from `192.168.200.0/24` to anywhere else (internet). |
| ` permit ip 192.168.210.0 0.0.0.255 any` | Translate traffic from `192.168.210.0/24` to anywhere else (internet). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `ip nat inside source list NAT-MR interface s0/0/0 overload` | **PAT (NAT overload)**: traffic allowed by `NAT-MR` gets the address of `s0/0/0`; many PCs share one public address using different port numbers. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-R-MAIN step 3.6](images/devices/MR-R-MAIN/g06-nat.png)

**3.7 SSH (encrypted remote management)**

*Why:* SSH = encrypted remote login (Telnet sends passwords in clear text). SSH needs a domain name, a user and RSA keys.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip domain-name spacex.com` | A domain name is required to create the SSH encryption keys. |
| `username admin privilege 15 secret spacexADM1` | Local user `admin` with full rights (privilege 15). Used for SSH, and as backup if the RADIUS server is down. |
| `crypto key generate rsa general-keys modulus 1024` | Create the RSA encryption keys. Without them SSH can't work. You will see "% Generating 1024 bit RSA keys". That's normal. |
| `ip ssh version 2` | Use SSH version 2 (the secure one). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

*(The line `% You already have RSA keys…` in the picture appears only because this device had keys before. On a new device you see only `Generating 1024 bit RSA keys … [OK]`.)*

![MR-R-MAIN step 3.7](images/devices/MR-R-MAIN/g07-ssh.png)

**3.8 AAA + RADIUS + SSH rules (who may log in, from where)**

*Why:* Administrators log in with a user stored on the **RADIUS server** (central management: add/remove an admin in one place). If the server is down, the local user works. SSH is allowed only from the MANAGEMENT VLAN.

```
aaa new-model
radius-server host 192.168.210.1 key spacexRAD
aaa authentication login default group radius local
aaa authentication login CONSOLE local
aaa authorization exec default group radius local
access-list 10 remark only the MANAGEMENT VLAN may open SSH
access-list 10 permit 192.168.180.0 0.0.0.255
line console 0
 login authentication CONSOLE
 exit
line vty 0 4
 transport input ssh
 login authentication default
 access-class 10 in
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `aaa new-model` | Turn on AAA (Authentication, Authorization, Accounting): central login control. |
| `radius-server host 192.168.210.1 key spacexRAD` | The RADIUS server is the branch server `192.168.210.1`, with shared key `spacexRAD`. |
| `aaa authentication login default group radius local` | Remote logins: ask the **RADIUS server** first; if it doesn't answer, use the **local** user. |
| `aaa authentication login CONSOLE local` | A list called `CONSOLE` that uses only the local user, so you never lock yourself out of the console. |
| `aaa authorization exec default group radius local` | Also ask RADIUS which rights the user gets. |
| `access-list 10 remark only the MANAGEMENT VLAN may open SSH` | A comment inside the ACL. |
| `access-list 10 permit 192.168.180.0 0.0.0.255` | Standard ACL 10: allow the MANAGEMENT VLAN `192.168.180.0/24`. |
| `line console 0` | Enter the settings of the **console** (the local CLI tab / blue console cable). |
| ` login authentication CONSOLE` | The console uses the AAA list `CONSOLE` (local user `admin`). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `line vty 0 4` | Enter the settings of the **virtual lines** (remote logins, 0 4). |
| ` transport input ssh` | Allow remote login **only with SSH** (encrypted). Telnet (not encrypted) is blocked. |
| ` login authentication default` | Remote login uses the AAA list `default` (RADIUS server first, then local). |
| ` access-class 10 in` | Only addresses allowed by access-list 10 (the MANAGEMENT VLAN) may open SSH. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-R-MAIN step 3.8](images/devices/MR-R-MAIN/g08-aaa.png)

**3.9 Time (NTP) and logs (Syslog)**

*Why:* All devices take the same correct time from the server (needed for logs), and send their messages to the Syslog server.

```
ntp authentication-key 1 md5 spacexNTP
ntp authenticate
ntp trusted-key 1
ntp server 192.168.210.1 key 1
ntp update-calendar
service timestamps log datetime msec
logging host 192.168.210.1
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ntp authentication-key 1 md5 spacexNTP` | NTP key number 1 with password `spacexNTP` (so a fake time server can't be used). |
| `ntp authenticate` | Require authentication for NTP. |
| `ntp trusted-key 1` | Key 1 is trusted. |
| `ntp server 192.168.210.1 key 1` | Take the time from the branch server `192.168.210.1`, using key 1. |
| `ntp update-calendar` | Also update the hardware clock. |
| `service timestamps log datetime msec` | Add date and time to every log message. |
| `logging host 192.168.210.1` | Send all log messages to the Syslog server `192.168.210.1`. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-R-MAIN step 3.9](images/devices/MR-R-MAIN/g09-ntp.png)

**4. Save:**

```
end
write memory
```

You must see `[OK]`. **Later, when you come back to this device:** it asks `Username:` → `admin`, `Password:` → `spacexADM1`; then `enable` → `spacexEN1`.

![MR-R-MAIN saved](images/devices/MR-R-MAIN/s-save.png)

**5. ✅ Check** (type in `#` mode):

| Type | You should see |
|---|---|
| `show ip interface brief` | all `GigabitEthernet0/0.x` sub-interfaces `up up`; Serial0/0/0 `up up` after the EDGE is configured |
| `show standby brief` | after BKP is configured: `Active` on all 4 groups, Virtual IP `.254` |

<details><summary>📷 Screenshots of these checks (from the tested build)</summary>

![MR-R-MAIN check](images/devices/MR-R-MAIN/c01-show_ip_interface_brief.png)

![MR-R-MAIN check](images/devices/MR-R-MAIN/c02-show_standby_brief.png)

</details>

Then `Ctrl + S`.

#### Device 24 of 29: `MR-R-BKP` (router 1941)

**What it is:** Mitzpe Ramon's backup router (HSRP Standby). Takes over if MAIN fails.

**Its cables (check before you type):**

* `GigabitEthernet0/0` → `MR-SW-DIST2` `GigabitEthernet0/1`
* `Serial0/0/0` → `MR-R-EDGE` `Serial0/0/1`

**1. Open it:** click `MR-R-BKP` → **CLI** tab → click in the black area. The first time you see *"Would you like to enter the initial configuration dialog? [yes/no]:"* → type `no` → `Enter`. Press `Enter` again until you see `Router>`.

*What the CLI of a brand-new MR-R-BKP shows (boot messages; scroll down to the yes/no question)*:

![MR-R-BKP first boot](images/devices/MR-R-BKP/00-boot.png)

*After you answer `no` and press `Enter`:*

![MR-R-BKP prompt](images/devices/MR-R-BKP/01-prompt.png)

**2. Enter configuration mode:**

```
enable
configure terminal
```

![MR-R-BKP configuration mode](images/devices/MR-R-BKP/02-config-mode.png)

The prompt is now `Router(config)#`. (On the ASA, `enable` asks for a password: just press `Enter`.)

**3.1 Basic settings: name, passwords, warning banner**

*Why:* Every device gets a **name** (so you know where you are), an **enable password**, a **console password** and a **warning banner**. This is the first thing the examiner checks.

```
hostname MR-R-BKP
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `hostname MR-R-BKP` | Name the device `MR-R-BKP`. The prompt changes to `MR-R-BKP(config)#`, so you always know which device you are on. |
| `no ip domain-lookup` | If you mistype a command, the device would try to look it up as an internet name and freeze for ~30 seconds. This stops that. |
| `enable secret spacexEN1` | Password for the `enable` command. `secret` means it is stored encrypted. |
| `service password-encryption` | Encrypts all the other passwords in the configuration, so nobody can read them on the screen. |
| `banner motd # SpaceX Israel - Authorized access only! #` | Warning message shown to everyone who connects ("authorized access only"). The `#` signs mark the start and end of the text. |
| `line console 0` | Enter the settings of the **console** (the local CLI tab / blue console cable). |
| ` password spacexCON1` | Password needed to open the console. |
| ` login` | Ask for the console password above. |
| ` logging synchronous` | Device messages won't break the line you are typing. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-R-BKP step 3.1](images/devices/MR-R-BKP/g01-basic.png)

**3.2 Router-on-a-stick: one sub-interface per VLAN + HSRP + DHCP relay**

*Why:* The router has **one** cable to the switches but must be the gateway of **4** VLANs. We split the port into 4 sub-interfaces. MAIN and BKP share the virtual gateway `.254` with **HSRP**, so if MAIN fails, BKP takes over without the PCs noticing. `ip helper-address` forwards the PCs' DHCP requests to the server.

```
interface gi0/0
 no shutdown
 exit
interface gi0/0.180
 description MANAGEMENT
 encapsulation dot1Q 180
 ip address 192.168.180.253 255.255.255.0
 standby 180 ip 192.168.180.254
 standby 180 preempt
 ip helper-address 192.168.210.1
 ip nat inside
 exit
interface gi0/0.190
 description GROUND-STATION
 encapsulation dot1Q 190
 ip address 192.168.190.253 255.255.255.0
 standby 190 ip 192.168.190.254
 standby 190 preempt
 ip helper-address 192.168.210.1
 ip nat inside
 exit
interface gi0/0.200
 description SATELLITE-CTRL
 encapsulation dot1Q 200
 ip address 192.168.200.253 255.255.255.0
 standby 200 ip 192.168.200.254
 standby 200 preempt
 ip helper-address 192.168.210.1
 ip nat inside
 exit
interface gi0/0.210
 description SERVERS
 encapsulation dot1Q 210
 ip address 192.168.210.253 255.255.255.0
 standby 210 ip 192.168.210.254
 standby 210 preempt
 ip nat inside
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface gi0/0` | The physical port towards the distribution switch. It gets no IP itself; the sub-interfaces carry the IPs. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `interface gi0/0.180` | Create **sub-interface** gi0/0.180 for VLAN 180 (MANAGEMENT). One physical port, many logical ports = router-on-a-stick. |
| ` description MANAGEMENT` | Only a label for humans. It shows in `show interfaces`. |
| ` encapsulation dot1Q 180` | This sub-interface handles frames tagged with VLAN 180. |
| ` ip address 192.168.180.253 255.255.255.0` | IP address `192.168.180.253`, mask `255.255.255.0` (BKP's real address). |
| ` standby 180 ip 192.168.180.254` | **HSRP**: the virtual gateway address `192.168.180.254`, shared by MAIN and BKP. The PCs use this as their Default Gateway. |
| ` standby 180 preempt` | If a router with a higher priority comes back, it takes the Active role back. |
| ` ip helper-address 192.168.210.1` | **DHCP relay**: forward the PCs' DHCP broadcasts to the server `192.168.210.1` (routers don't pass broadcasts). |
| ` ip nat inside` | NAT: this interface faces the **inside** (private) network. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `interface gi0/0.190` | Create **sub-interface** gi0/0.190 for VLAN 190 (GROUND-STATION). One physical port, many logical ports = router-on-a-stick. |
| ` description GROUND-STATION` | Only a label for humans. It shows in `show interfaces`. |
| ` encapsulation dot1Q 190` | This sub-interface handles frames tagged with VLAN 190. |
| ` ip address 192.168.190.253 255.255.255.0` | IP address `192.168.190.253`, mask `255.255.255.0` (BKP's real address). |
| ` standby 190 ip 192.168.190.254` | **HSRP**: the virtual gateway address `192.168.190.254`, shared by MAIN and BKP. The PCs use this as their Default Gateway. |
| ` standby 190 preempt` | If a router with a higher priority comes back, it takes the Active role back. |
| ` ip helper-address 192.168.210.1` | **DHCP relay**: forward the PCs' DHCP broadcasts to the server `192.168.210.1` (routers don't pass broadcasts). |
| ` ip nat inside` | NAT: this interface faces the **inside** (private) network. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `interface gi0/0.200` | Create **sub-interface** gi0/0.200 for VLAN 200 (SATELLITE-CTRL). One physical port, many logical ports = router-on-a-stick. |
| ` description SATELLITE-CTRL` | Only a label for humans. It shows in `show interfaces`. |
| ` encapsulation dot1Q 200` | This sub-interface handles frames tagged with VLAN 200. |
| ` ip address 192.168.200.253 255.255.255.0` | IP address `192.168.200.253`, mask `255.255.255.0` (BKP's real address). |
| ` standby 200 ip 192.168.200.254` | **HSRP**: the virtual gateway address `192.168.200.254`, shared by MAIN and BKP. The PCs use this as their Default Gateway. |
| ` standby 200 preempt` | If a router with a higher priority comes back, it takes the Active role back. |
| ` ip helper-address 192.168.210.1` | **DHCP relay**: forward the PCs' DHCP broadcasts to the server `192.168.210.1` (routers don't pass broadcasts). |
| ` ip nat inside` | NAT: this interface faces the **inside** (private) network. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `interface gi0/0.210` | Create **sub-interface** gi0/0.210 for VLAN 210 (SERVERS). One physical port, many logical ports = router-on-a-stick. |
| ` description SERVERS` | Only a label for humans. It shows in `show interfaces`. |
| ` encapsulation dot1Q 210` | This sub-interface handles frames tagged with VLAN 210. |
| ` ip address 192.168.210.253 255.255.255.0` | IP address `192.168.210.253`, mask `255.255.255.0` (BKP's real address). |
| ` standby 210 ip 192.168.210.254` | **HSRP**: the virtual gateway address `192.168.210.254`, shared by MAIN and BKP. The PCs use this as their Default Gateway. |
| ` standby 210 preempt` | If a router with a higher priority comes back, it takes the Active role back. |
| ` ip nat inside` | NAT: this interface faces the **inside** (private) network. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-R-BKP step 3.2](images/devices/MR-R-BKP/g02a-subif.png)

![MR-R-BKP step 3.2](images/devices/MR-R-BKP/g02b-subif.png)

**3.3 WAN ports (serial links)**

*Why:* Serial links connect the routers of the WAN.

```
interface s0/0/0
 description to MR-R-EDGE
 ip address 200.9.0.1 255.255.255.0
 ip nat outside
 no shutdown
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface s0/0/0` | The **serial** WAN port s0/0/0. |
| ` description to MR-R-EDGE` | Only a label for humans. It shows in `show interfaces`. |
| ` ip address 200.9.0.1 255.255.255.0` | IP address `200.9.0.1`, mask `255.255.255.0`. |
| ` ip nat outside` | NAT: this interface faces the **outside** (internet). |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-R-BKP step 3.3](images/devices/MR-R-BKP/g03-wan.png)

**3.4 ACL: a department may not reach the MANAGEMENT VLAN**

*Why:* Security policy: this department may not reach the MANAGEMENT VLAN. Everything else is allowed.

```
ip access-list extended BLOCK-200-TO-MGMT
 deny ip 192.168.200.0 0.0.0.255 192.168.180.0 0.0.0.255
 permit ip any any
 exit
interface gi0/0.200
 ip access-group BLOCK-200-TO-MGMT in
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip access-list extended BLOCK-200-TO-MGMT` | Create a named **extended ACL** `BLOCK-200-TO-MGMT` (a list of allow/deny rules). |
| ` deny ip 192.168.200.0 0.0.0.255 192.168.180.0 0.0.0.255` | Block everything from `192.168.200.0/24` to `192.168.180.0/24` (department → MANAGEMENT). |
| ` permit ip any any` | Allow everything else. (Every ACL ends with an invisible "deny all", so this line is required.) |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `interface gi0/0.200` | Create **sub-interface** gi0/0.200 for VLAN 200 (SATELLITE-CTRL). One physical port, many logical ports = router-on-a-stick. |
| ` ip access-group BLOCK-200-TO-MGMT in` | Apply the ACL to traffic **entering** this sub-interface (from the department's PCs). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-R-BKP step 3.4](images/devices/MR-R-BKP/g04-acl.png)

**3.5 OSPF routing**

*Why:* OSPF lets the routers tell each other which networks they know, so every router learns the way to every network automatically.

```
router ospf 1
 router-id 3.3.3.2
 network 192.168.180.0 0.0.0.255 area 1
 network 192.168.190.0 0.0.0.255 area 1
 network 192.168.200.0 0.0.0.255 area 1
 network 192.168.210.0 0.0.0.255 area 1
 network 200.9.0.0 0.0.0.255 area 1
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `router ospf 1` | Start OSPF, process number 1 (only local meaning). |
| ` router-id 3.3.3.2` | The router's OSPF name `3.3.3.2`. You will see it in `show ip ospf neighbor`. |
| ` network 192.168.180.0 0.0.0.255 area 1` | Run OSPF on interfaces in `192.168.180.0` (wildcard `0.0.0.255` = /24) and put them in **area 1**. |
| ` network 192.168.190.0 0.0.0.255 area 1` | Run OSPF on interfaces in `192.168.190.0` (wildcard `0.0.0.255` = /24) and put them in **area 1**. |
| ` network 192.168.200.0 0.0.0.255 area 1` | Run OSPF on interfaces in `192.168.200.0` (wildcard `0.0.0.255` = /24) and put them in **area 1**. |
| ` network 192.168.210.0 0.0.0.255 area 1` | Run OSPF on interfaces in `192.168.210.0` (wildcard `0.0.0.255` = /24) and put them in **area 1**. |
| ` network 200.9.0.0 0.0.0.255 area 1` | Run OSPF on interfaces in `200.9.0.0` (wildcard `0.0.0.255` = /24) and put them in **area 1**. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-R-BKP step 3.5](images/devices/MR-R-BKP/g05-ospf.png)

**3.6 PAT (NAT overload) for the internet**

*Why:* Private addresses (192.168.x.x) don't work on the internet. PAT replaces them with the router's public address.

```
ip access-list extended NAT-MR
 deny ip any 192.168.0.0 0.0.255.255
 permit ip 192.168.180.0 0.0.0.255 any
 permit ip 192.168.190.0 0.0.0.255 any
 permit ip 192.168.200.0 0.0.0.255 any
 permit ip 192.168.210.0 0.0.0.255 any
 exit
ip nat inside source list NAT-MR interface s0/0/0 overload
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip access-list extended NAT-MR` | Create a named **extended ACL** `NAT-MR` (a list of allow/deny rules). |
| ` deny ip any 192.168.0.0 0.0.255.255` | **Don't** translate traffic going to the company's own networks (the other branches must see real addresses). |
| ` permit ip 192.168.180.0 0.0.0.255 any` | Translate traffic from `192.168.180.0/24` to anywhere else (internet). |
| ` permit ip 192.168.190.0 0.0.0.255 any` | Translate traffic from `192.168.190.0/24` to anywhere else (internet). |
| ` permit ip 192.168.200.0 0.0.0.255 any` | Translate traffic from `192.168.200.0/24` to anywhere else (internet). |
| ` permit ip 192.168.210.0 0.0.0.255 any` | Translate traffic from `192.168.210.0/24` to anywhere else (internet). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `ip nat inside source list NAT-MR interface s0/0/0 overload` | **PAT (NAT overload)**: traffic allowed by `NAT-MR` gets the address of `s0/0/0`; many PCs share one public address using different port numbers. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-R-BKP step 3.6](images/devices/MR-R-BKP/g06-nat.png)

**3.7 SSH (encrypted remote management)**

*Why:* SSH = encrypted remote login (Telnet sends passwords in clear text). SSH needs a domain name, a user and RSA keys.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip domain-name spacex.com` | A domain name is required to create the SSH encryption keys. |
| `username admin privilege 15 secret spacexADM1` | Local user `admin` with full rights (privilege 15). Used for SSH, and as backup if the RADIUS server is down. |
| `crypto key generate rsa general-keys modulus 1024` | Create the RSA encryption keys. Without them SSH can't work. You will see "% Generating 1024 bit RSA keys". That's normal. |
| `ip ssh version 2` | Use SSH version 2 (the secure one). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

*(The line `% You already have RSA keys…` in the picture appears only because this device had keys before. On a new device you see only `Generating 1024 bit RSA keys … [OK]`.)*

![MR-R-BKP step 3.7](images/devices/MR-R-BKP/g07-ssh.png)

**3.8 AAA + RADIUS + SSH rules (who may log in, from where)**

*Why:* Administrators log in with a user stored on the **RADIUS server** (central management: add/remove an admin in one place). If the server is down, the local user works. SSH is allowed only from the MANAGEMENT VLAN.

```
aaa new-model
radius-server host 192.168.210.1 key spacexRAD
aaa authentication login default group radius local
aaa authentication login CONSOLE local
aaa authorization exec default group radius local
access-list 10 remark only the MANAGEMENT VLAN may open SSH
access-list 10 permit 192.168.180.0 0.0.0.255
line console 0
 login authentication CONSOLE
 exit
line vty 0 4
 transport input ssh
 login authentication default
 access-class 10 in
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `aaa new-model` | Turn on AAA (Authentication, Authorization, Accounting): central login control. |
| `radius-server host 192.168.210.1 key spacexRAD` | The RADIUS server is the branch server `192.168.210.1`, with shared key `spacexRAD`. |
| `aaa authentication login default group radius local` | Remote logins: ask the **RADIUS server** first; if it doesn't answer, use the **local** user. |
| `aaa authentication login CONSOLE local` | A list called `CONSOLE` that uses only the local user, so you never lock yourself out of the console. |
| `aaa authorization exec default group radius local` | Also ask RADIUS which rights the user gets. |
| `access-list 10 remark only the MANAGEMENT VLAN may open SSH` | A comment inside the ACL. |
| `access-list 10 permit 192.168.180.0 0.0.0.255` | Standard ACL 10: allow the MANAGEMENT VLAN `192.168.180.0/24`. |
| `line console 0` | Enter the settings of the **console** (the local CLI tab / blue console cable). |
| ` login authentication CONSOLE` | The console uses the AAA list `CONSOLE` (local user `admin`). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `line vty 0 4` | Enter the settings of the **virtual lines** (remote logins, 0 4). |
| ` transport input ssh` | Allow remote login **only with SSH** (encrypted). Telnet (not encrypted) is blocked. |
| ` login authentication default` | Remote login uses the AAA list `default` (RADIUS server first, then local). |
| ` access-class 10 in` | Only addresses allowed by access-list 10 (the MANAGEMENT VLAN) may open SSH. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-R-BKP step 3.8](images/devices/MR-R-BKP/g08-aaa.png)

**3.9 Time (NTP) and logs (Syslog)**

*Why:* All devices take the same correct time from the server (needed for logs), and send their messages to the Syslog server.

```
ntp authentication-key 1 md5 spacexNTP
ntp authenticate
ntp trusted-key 1
ntp server 192.168.210.1 key 1
ntp update-calendar
service timestamps log datetime msec
logging host 192.168.210.1
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ntp authentication-key 1 md5 spacexNTP` | NTP key number 1 with password `spacexNTP` (so a fake time server can't be used). |
| `ntp authenticate` | Require authentication for NTP. |
| `ntp trusted-key 1` | Key 1 is trusted. |
| `ntp server 192.168.210.1 key 1` | Take the time from the branch server `192.168.210.1`, using key 1. |
| `ntp update-calendar` | Also update the hardware clock. |
| `service timestamps log datetime msec` | Add date and time to every log message. |
| `logging host 192.168.210.1` | Send all log messages to the Syslog server `192.168.210.1`. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-R-BKP step 3.9](images/devices/MR-R-BKP/g09-ntp.png)

**4. Save:**

```
end
write memory
```

You must see `[OK]`. **Later, when you come back to this device:** it asks `Username:` → `admin`, `Password:` → `spacexADM1`; then `enable` → `spacexEN1`.

![MR-R-BKP saved](images/devices/MR-R-BKP/s-save.png)

**5. ✅ Check** (type in `#` mode):

| Type | You should see |
|---|---|
| `show standby brief` | `Standby` on all 4 groups; Active = `.252` (MAIN) |

<details><summary>📷 Screenshots of these checks (from the tested build)</summary>

![MR-R-BKP check](images/devices/MR-R-BKP/c01-show_standby_brief.png)

</details>

Then `Ctrl + S`.

### EDGE routers and the ISP (BGP)

> These routers connect the branches. After the ISP is done, every branch can reach every other branch.

#### Device 25 of 29: `TLV-R-EDGE` (router 1941)

**What it is:** Tel Aviv's border router: talks OSPF to MAIN/BKP and BGP (AS 100) to the ISP.

**Its cables (check before you type):**

* `Serial0/0/0` → `TLV-R-MAIN` `Serial0/0/0`
* `Serial0/0/1` → `TLV-R-BKP` `Serial0/0/0`
* `Serial0/1/0` → `ISP` `Serial0/0/0`

**1. Open it:** click `TLV-R-EDGE` → **CLI** tab → click in the black area. The first time you see *"Would you like to enter the initial configuration dialog? [yes/no]:"* → type `no` → `Enter`. Press `Enter` again until you see `Router>`.

*What the CLI of a brand-new TLV-R-EDGE shows (boot messages; scroll down to the yes/no question)*:

![TLV-R-EDGE first boot](images/devices/TLV-R-EDGE/00-boot.png)

*After you answer `no` and press `Enter`:*

![TLV-R-EDGE prompt](images/devices/TLV-R-EDGE/01-prompt.png)

**2. Enter configuration mode:**

```
enable
configure terminal
```

![TLV-R-EDGE configuration mode](images/devices/TLV-R-EDGE/02-config-mode.png)

The prompt is now `Router(config)#`. (On the ASA, `enable` asks for a password: just press `Enter`.)

**3.1 Basic settings: name, passwords, warning banner**

*Why:* Every device gets a **name** (so you know where you are), an **enable password**, a **console password** and a **warning banner**. This is the first thing the examiner checks.

```
hostname TLV-R-EDGE
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `hostname TLV-R-EDGE` | Name the device `TLV-R-EDGE`. The prompt changes to `TLV-R-EDGE(config)#`, so you always know which device you are on. |
| `no ip domain-lookup` | If you mistype a command, the device would try to look it up as an internet name and freeze for ~30 seconds. This stops that. |
| `enable secret spacexEN1` | Password for the `enable` command. `secret` means it is stored encrypted. |
| `service password-encryption` | Encrypts all the other passwords in the configuration, so nobody can read them on the screen. |
| `banner motd # SpaceX Israel - Authorized access only! #` | Warning message shown to everyone who connects ("authorized access only"). The `#` signs mark the start and end of the text. |
| `line console 0` | Enter the settings of the **console** (the local CLI tab / blue console cable). |
| ` password spacexCON1` | Password needed to open the console. |
| ` login` | Ask for the console password above. |
| ` logging synchronous` | Device messages won't break the line you are typing. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-R-EDGE step 3.1](images/devices/TLV-R-EDGE/g01-basic.png)

**3.2 SSH (encrypted remote management)**

*Why:* SSH = encrypted remote login (Telnet sends passwords in clear text). SSH needs a domain name, a user and RSA keys.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 4
 transport input ssh
 login local
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip domain-name spacex.com` | A domain name is required to create the SSH encryption keys. |
| `username admin privilege 15 secret spacexADM1` | Local user `admin` with full rights (privilege 15). Used for SSH, and as backup if the RADIUS server is down. |
| `crypto key generate rsa general-keys modulus 1024` | Create the RSA encryption keys. Without them SSH can't work. You will see "% Generating 1024 bit RSA keys". That's normal. |
| `ip ssh version 2` | Use SSH version 2 (the secure one). |
| `line vty 0 4` | Enter the settings of the **virtual lines** (remote logins, 0 4). |
| ` transport input ssh` | Allow remote login **only with SSH** (encrypted). Telnet (not encrypted) is blocked. |
| ` login local` | Remote login checks the local user `admin`. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

*(The line `% You already have RSA keys…` in the picture appears only because this device had keys before. On a new device you see only `Generating 1024 bit RSA keys … [OK]`.)*

![TLV-R-EDGE step 3.2](images/devices/TLV-R-EDGE/g02-ssh.png)

**3.3 WAN ports (serial links)**

*Why:* Serial links connect the routers of the WAN.

```
interface s0/0/0
 description to TLV-R-MAIN
 ip address 200.1.0.2 255.255.255.0
 clock rate 2000000
 no shutdown
 exit
interface s0/0/1
 description to TLV-R-BKP
 ip address 200.2.0.2 255.255.255.0
 clock rate 2000000
 no shutdown
 exit
interface s0/1/0
 description to ISP
 ip address 200.3.0.1 255.255.255.0
 clock rate 2000000
 no shutdown
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface s0/0/0` | The **serial** WAN port s0/0/0. |
| ` description to TLV-R-MAIN` | Only a label for humans. It shows in `show interfaces`. |
| ` ip address 200.1.0.2 255.255.255.0` | IP address `200.1.0.2`, mask `255.255.255.0`. |
| ` clock rate 2000000` | The DCE end of a serial cable gives the clock (speed: 2 Mbit/s). On the DTE end this line is ignored, so it's safe. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `interface s0/0/1` | The **serial** WAN port s0/0/1. |
| ` description to TLV-R-BKP` | Only a label for humans. It shows in `show interfaces`. |
| ` ip address 200.2.0.2 255.255.255.0` | IP address `200.2.0.2`, mask `255.255.255.0`. |
| ` clock rate 2000000` | The DCE end of a serial cable gives the clock (speed: 2 Mbit/s). On the DTE end this line is ignored, so it's safe. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `interface s0/1/0` | The **serial** WAN port s0/1/0. |
| ` description to ISP` | Only a label for humans. It shows in `show interfaces`. |
| ` ip address 200.3.0.1 255.255.255.0` | IP address `200.3.0.1`, mask `255.255.255.0`. |
| ` clock rate 2000000` | The DCE end of a serial cable gives the clock (speed: 2 Mbit/s). On the DTE end this line is ignored, so it's safe. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-R-EDGE step 3.3](images/devices/TLV-R-EDGE/g03-wan.png)

**3.4 OSPF routing**

*Why:* OSPF lets the routers tell each other which networks they know, so every router learns the way to every network automatically.

```
router ospf 1
 router-id 1.1.1.3
 network 200.1.0.0 0.0.0.255 area 0
 network 200.2.0.0 0.0.0.255 area 0
 redistribute bgp 100 subnets
 default-information originate
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `router ospf 1` | Start OSPF, process number 1 (only local meaning). |
| ` router-id 1.1.1.3` | The router's OSPF name `1.1.1.3`. You will see it in `show ip ospf neighbor`. |
| ` network 200.1.0.0 0.0.0.255 area 0` | Run OSPF on interfaces in `200.1.0.0` (wildcard `0.0.0.255` = /24) and put them in **area 0**. |
| ` network 200.2.0.0 0.0.0.255 area 0` | Run OSPF on interfaces in `200.2.0.0` (wildcard `0.0.0.255` = /24) and put them in **area 0**. |
| ` redistribute bgp 100 subnets` | Take the routes learned from the ISP (BGP, the other branches) and give them to the branch routers through OSPF. |
| ` default-information originate` | Tell the branch routers: "send unknown destinations (internet) to me". |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-R-EDGE step 3.4](images/devices/TLV-R-EDGE/g04-ospf.png)

**3.5 Default route (the way to the internet)**

*Why:* Every packet to an unknown destination (= the internet) follows the default route.

```
ip route 0.0.0.0 0.0.0.0 200.3.0.2
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip route 0.0.0.0 0.0.0.0 200.3.0.2` | **Default route**: everything unknown (the internet) goes to `200.3.0.2`. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-R-EDGE step 3.5](images/devices/TLV-R-EDGE/g05-default.png)

**3.6 BGP towards the ISP**

*Why:* BGP is the routing protocol of the internet: it connects different organizations (autonomous systems). The EDGE router advertises **only its own branch networks** to the ISP and learns the other branches from it.

```
router bgp 100
 neighbor 200.3.0.2 remote-as 400
 network 192.168.100.0 mask 255.255.255.0
 network 192.168.120.0 mask 255.255.255.0
 network 192.168.140.0 mask 255.255.255.0
 network 192.168.160.0 mask 255.255.255.0
 network 200.1.0.0 mask 255.255.255.0
 network 200.2.0.0 mask 255.255.255.0
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `router bgp 100` | Start BGP. This network is **AS 100**. |
| ` neighbor 200.3.0.2 remote-as 400` | The BGP neighbor at `200.3.0.2` belongs to AS 400 (the ISP). |
| ` network 192.168.100.0 mask 255.255.255.0` | Advertise the network `192.168.100.0/24` to the ISP. |
| ` network 192.168.120.0 mask 255.255.255.0` | Advertise the network `192.168.120.0/24` to the ISP. |
| ` network 192.168.140.0 mask 255.255.255.0` | Advertise the network `192.168.140.0/24` to the ISP. |
| ` network 192.168.160.0 mask 255.255.255.0` | Advertise the network `192.168.160.0/24` to the ISP. |
| ` network 200.1.0.0 mask 255.255.255.0` | Advertise the network `200.1.0.0/24` to the ISP. |
| ` network 200.2.0.0 mask 255.255.255.0` | Advertise the network `200.2.0.0/24` to the ISP. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![TLV-R-EDGE step 3.6](images/devices/TLV-R-EDGE/g06-bgp.png)

**4. Save:**

```
end
write memory
```

You must see `[OK]`. **Later, when you come back to this device:** it asks `Password:` → `spacexCON1` (console); then `enable` → `spacexEN1`.

![TLV-R-EDGE saved](images/devices/TLV-R-EDGE/s-save.png)

**5. ✅ Check** (type in `#` mode):

| Type | You should see |
|---|---|
| `show ip interface brief` | Serial0/0/0, 0/0/1 and 0/1/0 `up up` |
| `show ip route` | the branch VLANs learned from MAIN/BKP (`O` or `D` routes) |

<details><summary>📷 Screenshots of these checks (from the tested build)</summary>

![TLV-R-EDGE check](images/devices/TLV-R-EDGE/c01-show_ip_interface_brief.png)

![TLV-R-EDGE check](images/devices/TLV-R-EDGE/c02-show_ip_route.png)

</details>

Then `Ctrl + S`.

#### Device 26 of 29: `YOK-R-EDGE` (router 1941)

**What it is:** Yokneam's border router: talks EIGRP to MAIN/BKP and BGP (AS 200) to the ISP.

**Its cables (check before you type):**

* `Serial0/0/0` → `YOK-R-MAIN` `Serial0/0/0`
* `Serial0/0/1` → `YOK-R-BKP` `Serial0/0/0`
* `Serial0/1/0` → `ISP` `Serial0/0/1`

**1. Open it:** click `YOK-R-EDGE` → **CLI** tab → click in the black area. The first time you see *"Would you like to enter the initial configuration dialog? [yes/no]:"* → type `no` → `Enter`. Press `Enter` again until you see `Router>`.

*What the CLI of a brand-new YOK-R-EDGE shows (boot messages; scroll down to the yes/no question)*:

![YOK-R-EDGE first boot](images/devices/YOK-R-EDGE/00-boot.png)

*After you answer `no` and press `Enter`:*

![YOK-R-EDGE prompt](images/devices/YOK-R-EDGE/01-prompt.png)

**2. Enter configuration mode:**

```
enable
configure terminal
```

![YOK-R-EDGE configuration mode](images/devices/YOK-R-EDGE/02-config-mode.png)

The prompt is now `Router(config)#`. (On the ASA, `enable` asks for a password: just press `Enter`.)

**3.1 Basic settings: name, passwords, warning banner**

*Why:* Every device gets a **name** (so you know where you are), an **enable password**, a **console password** and a **warning banner**. This is the first thing the examiner checks.

```
hostname YOK-R-EDGE
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `hostname YOK-R-EDGE` | Name the device `YOK-R-EDGE`. The prompt changes to `YOK-R-EDGE(config)#`, so you always know which device you are on. |
| `no ip domain-lookup` | If you mistype a command, the device would try to look it up as an internet name and freeze for ~30 seconds. This stops that. |
| `enable secret spacexEN1` | Password for the `enable` command. `secret` means it is stored encrypted. |
| `service password-encryption` | Encrypts all the other passwords in the configuration, so nobody can read them on the screen. |
| `banner motd # SpaceX Israel - Authorized access only! #` | Warning message shown to everyone who connects ("authorized access only"). The `#` signs mark the start and end of the text. |
| `line console 0` | Enter the settings of the **console** (the local CLI tab / blue console cable). |
| ` password spacexCON1` | Password needed to open the console. |
| ` login` | Ask for the console password above. |
| ` logging synchronous` | Device messages won't break the line you are typing. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-R-EDGE step 3.1](images/devices/YOK-R-EDGE/g01-basic.png)

**3.2 SSH (encrypted remote management)**

*Why:* SSH = encrypted remote login (Telnet sends passwords in clear text). SSH needs a domain name, a user and RSA keys.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 4
 transport input ssh
 login local
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip domain-name spacex.com` | A domain name is required to create the SSH encryption keys. |
| `username admin privilege 15 secret spacexADM1` | Local user `admin` with full rights (privilege 15). Used for SSH, and as backup if the RADIUS server is down. |
| `crypto key generate rsa general-keys modulus 1024` | Create the RSA encryption keys. Without them SSH can't work. You will see "% Generating 1024 bit RSA keys". That's normal. |
| `ip ssh version 2` | Use SSH version 2 (the secure one). |
| `line vty 0 4` | Enter the settings of the **virtual lines** (remote logins, 0 4). |
| ` transport input ssh` | Allow remote login **only with SSH** (encrypted). Telnet (not encrypted) is blocked. |
| ` login local` | Remote login checks the local user `admin`. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

*(The line `% You already have RSA keys…` in the picture appears only because this device had keys before. On a new device you see only `Generating 1024 bit RSA keys … [OK]`.)*

![YOK-R-EDGE step 3.2](images/devices/YOK-R-EDGE/g02-ssh.png)

**3.3 WAN ports (serial links)**

*Why:* Serial links connect the routers of the WAN.

```
interface s0/0/0
 description to YOK-R-MAIN
 ip address 200.5.0.2 255.255.255.0
 clock rate 2000000
 no shutdown
 exit
interface s0/0/1
 description to YOK-R-BKP
 ip address 200.6.0.2 255.255.255.0
 clock rate 2000000
 no shutdown
 exit
interface s0/1/0
 description to ISP
 ip address 200.4.0.1 255.255.255.0
 clock rate 2000000
 no shutdown
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface s0/0/0` | The **serial** WAN port s0/0/0. |
| ` description to YOK-R-MAIN` | Only a label for humans. It shows in `show interfaces`. |
| ` ip address 200.5.0.2 255.255.255.0` | IP address `200.5.0.2`, mask `255.255.255.0`. |
| ` clock rate 2000000` | The DCE end of a serial cable gives the clock (speed: 2 Mbit/s). On the DTE end this line is ignored, so it's safe. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `interface s0/0/1` | The **serial** WAN port s0/0/1. |
| ` description to YOK-R-BKP` | Only a label for humans. It shows in `show interfaces`. |
| ` ip address 200.6.0.2 255.255.255.0` | IP address `200.6.0.2`, mask `255.255.255.0`. |
| ` clock rate 2000000` | The DCE end of a serial cable gives the clock (speed: 2 Mbit/s). On the DTE end this line is ignored, so it's safe. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `interface s0/1/0` | The **serial** WAN port s0/1/0. |
| ` description to ISP` | Only a label for humans. It shows in `show interfaces`. |
| ` ip address 200.4.0.1 255.255.255.0` | IP address `200.4.0.1`, mask `255.255.255.0`. |
| ` clock rate 2000000` | The DCE end of a serial cable gives the clock (speed: 2 Mbit/s). On the DTE end this line is ignored, so it's safe. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-R-EDGE step 3.3](images/devices/YOK-R-EDGE/g03-wan.png)

**3.4 EIGRP routing**

*Why:* Yokneam uses EIGRP (Cisco's routing protocol) instead of OSPF, as written in your proposal.

```
router eigrp 20
 network 200.5.0.0 0.0.0.255
 network 200.6.0.0 0.0.0.255
 no auto-summary
 redistribute bgp 200 metric 1544 2000 255 1 1500
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `router eigrp 20` | Start EIGRP, autonomous system 20. All Yokneam routers must use the same number. |
| ` network 200.5.0.0 0.0.0.255` | Run EIGRP on interfaces in `200.5.0.0/24`. |
| ` network 200.6.0.0 0.0.0.255` | Run EIGRP on interfaces in `200.6.0.0/24`. |
| ` no auto-summary` | Don't summarize networks to classful borders (needed for correct routing). |
| ` redistribute bgp 200 metric 1544 2000 255 1 1500` | Same for EIGRP. EIGRP needs a metric for foreign routes: bandwidth 1544, delay 2000, reliability 255, load 1, MTU 1500. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-R-EDGE step 3.4](images/devices/YOK-R-EDGE/g04-eigrp.png)

**3.5 BGP towards the ISP**

*Why:* BGP is the routing protocol of the internet: it connects different organizations (autonomous systems). The EDGE router advertises **only its own branch networks** to the ISP and learns the other branches from it.

```
router bgp 200
 neighbor 200.4.0.2 remote-as 400
 network 192.168.10.0 mask 255.255.255.0
 network 192.168.11.0 mask 255.255.255.0
 network 192.168.12.0 mask 255.255.255.0
 network 192.168.13.0 mask 255.255.255.0
 network 200.5.0.0 mask 255.255.255.0
 network 200.6.0.0 mask 255.255.255.0
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `router bgp 200` | Start BGP. This network is **AS 200**. |
| ` neighbor 200.4.0.2 remote-as 400` | The BGP neighbor at `200.4.0.2` belongs to AS 400 (the ISP). |
| ` network 192.168.10.0 mask 255.255.255.0` | Advertise the network `192.168.10.0/24` to the ISP. |
| ` network 192.168.11.0 mask 255.255.255.0` | Advertise the network `192.168.11.0/24` to the ISP. |
| ` network 192.168.12.0 mask 255.255.255.0` | Advertise the network `192.168.12.0/24` to the ISP. |
| ` network 192.168.13.0 mask 255.255.255.0` | Advertise the network `192.168.13.0/24` to the ISP. |
| ` network 200.5.0.0 mask 255.255.255.0` | Advertise the network `200.5.0.0/24` to the ISP. |
| ` network 200.6.0.0 mask 255.255.255.0` | Advertise the network `200.6.0.0/24` to the ISP. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-R-EDGE step 3.5](images/devices/YOK-R-EDGE/g05-bgp.png)

**4. Save:**

```
end
write memory
```

You must see `[OK]`. **Later, when you come back to this device:** it asks `Password:` → `spacexCON1` (console); then `enable` → `spacexEN1`.

![YOK-R-EDGE saved](images/devices/YOK-R-EDGE/s-save.png)

**5. ✅ Check** (type in `#` mode):

| Type | You should see |
|---|---|
| `show ip interface brief` | Serial0/0/0, 0/0/1 and 0/1/0 `up up` |
| `show ip route` | the branch VLANs learned from MAIN/BKP (`O` or `D` routes) |

<details><summary>📷 Screenshots of these checks (from the tested build)</summary>

![YOK-R-EDGE check](images/devices/YOK-R-EDGE/c01-show_ip_interface_brief.png)

![YOK-R-EDGE check](images/devices/YOK-R-EDGE/c02-show_ip_route.png)

</details>

Then `Ctrl + S`.

#### Device 27 of 29: `MR-R-EDGE` (router 1941)

**What it is:** Mitzpe Ramon's border router: talks OSPF to MAIN/BKP and BGP (AS 300) to the ISP.

**Its cables (check before you type):**

* `Serial0/0/0` → `MR-R-MAIN` `Serial0/0/0`
* `Serial0/0/1` → `MR-R-BKP` `Serial0/0/0`
* `Serial0/1/0` → `ISP` `Serial0/1/0`

**1. Open it:** click `MR-R-EDGE` → **CLI** tab → click in the black area. The first time you see *"Would you like to enter the initial configuration dialog? [yes/no]:"* → type `no` → `Enter`. Press `Enter` again until you see `Router>`.

*What the CLI of a brand-new MR-R-EDGE shows (boot messages; scroll down to the yes/no question)*:

![MR-R-EDGE first boot](images/devices/MR-R-EDGE/00-boot.png)

*After you answer `no` and press `Enter`:*

![MR-R-EDGE prompt](images/devices/MR-R-EDGE/01-prompt.png)

**2. Enter configuration mode:**

```
enable
configure terminal
```

![MR-R-EDGE configuration mode](images/devices/MR-R-EDGE/02-config-mode.png)

The prompt is now `Router(config)#`. (On the ASA, `enable` asks for a password: just press `Enter`.)

**3.1 Basic settings: name, passwords, warning banner**

*Why:* Every device gets a **name** (so you know where you are), an **enable password**, a **console password** and a **warning banner**. This is the first thing the examiner checks.

```
hostname MR-R-EDGE
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `hostname MR-R-EDGE` | Name the device `MR-R-EDGE`. The prompt changes to `MR-R-EDGE(config)#`, so you always know which device you are on. |
| `no ip domain-lookup` | If you mistype a command, the device would try to look it up as an internet name and freeze for ~30 seconds. This stops that. |
| `enable secret spacexEN1` | Password for the `enable` command. `secret` means it is stored encrypted. |
| `service password-encryption` | Encrypts all the other passwords in the configuration, so nobody can read them on the screen. |
| `banner motd # SpaceX Israel - Authorized access only! #` | Warning message shown to everyone who connects ("authorized access only"). The `#` signs mark the start and end of the text. |
| `line console 0` | Enter the settings of the **console** (the local CLI tab / blue console cable). |
| ` password spacexCON1` | Password needed to open the console. |
| ` login` | Ask for the console password above. |
| ` logging synchronous` | Device messages won't break the line you are typing. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-R-EDGE step 3.1](images/devices/MR-R-EDGE/g01-basic.png)

**3.2 SSH (encrypted remote management)**

*Why:* SSH = encrypted remote login (Telnet sends passwords in clear text). SSH needs a domain name, a user and RSA keys.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 4
 transport input ssh
 login local
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip domain-name spacex.com` | A domain name is required to create the SSH encryption keys. |
| `username admin privilege 15 secret spacexADM1` | Local user `admin` with full rights (privilege 15). Used for SSH, and as backup if the RADIUS server is down. |
| `crypto key generate rsa general-keys modulus 1024` | Create the RSA encryption keys. Without them SSH can't work. You will see "% Generating 1024 bit RSA keys". That's normal. |
| `ip ssh version 2` | Use SSH version 2 (the secure one). |
| `line vty 0 4` | Enter the settings of the **virtual lines** (remote logins, 0 4). |
| ` transport input ssh` | Allow remote login **only with SSH** (encrypted). Telnet (not encrypted) is blocked. |
| ` login local` | Remote login checks the local user `admin`. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

*(The line `% You already have RSA keys…` in the picture appears only because this device had keys before. On a new device you see only `Generating 1024 bit RSA keys … [OK]`.)*

![MR-R-EDGE step 3.2](images/devices/MR-R-EDGE/g02-ssh.png)

**3.3 WAN ports (serial links)**

*Why:* Serial links connect the routers of the WAN.

```
interface s0/0/0
 description to MR-R-MAIN
 ip address 200.8.0.2 255.255.255.0
 clock rate 2000000
 no shutdown
 exit
interface s0/0/1
 description to MR-R-BKP
 ip address 200.9.0.2 255.255.255.0
 clock rate 2000000
 no shutdown
 exit
interface s0/1/0
 description to ISP
 ip address 200.7.0.1 255.255.255.0
 clock rate 2000000
 no shutdown
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface s0/0/0` | The **serial** WAN port s0/0/0. |
| ` description to MR-R-MAIN` | Only a label for humans. It shows in `show interfaces`. |
| ` ip address 200.8.0.2 255.255.255.0` | IP address `200.8.0.2`, mask `255.255.255.0`. |
| ` clock rate 2000000` | The DCE end of a serial cable gives the clock (speed: 2 Mbit/s). On the DTE end this line is ignored, so it's safe. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `interface s0/0/1` | The **serial** WAN port s0/0/1. |
| ` description to MR-R-BKP` | Only a label for humans. It shows in `show interfaces`. |
| ` ip address 200.9.0.2 255.255.255.0` | IP address `200.9.0.2`, mask `255.255.255.0`. |
| ` clock rate 2000000` | The DCE end of a serial cable gives the clock (speed: 2 Mbit/s). On the DTE end this line is ignored, so it's safe. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `interface s0/1/0` | The **serial** WAN port s0/1/0. |
| ` description to ISP` | Only a label for humans. It shows in `show interfaces`. |
| ` ip address 200.7.0.1 255.255.255.0` | IP address `200.7.0.1`, mask `255.255.255.0`. |
| ` clock rate 2000000` | The DCE end of a serial cable gives the clock (speed: 2 Mbit/s). On the DTE end this line is ignored, so it's safe. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-R-EDGE step 3.3](images/devices/MR-R-EDGE/g03-wan.png)

**3.4 OSPF routing**

*Why:* OSPF lets the routers tell each other which networks they know, so every router learns the way to every network automatically.

```
router ospf 1
 router-id 3.3.3.3
 network 200.8.0.0 0.0.0.255 area 1
 network 200.9.0.0 0.0.0.255 area 1
 redistribute bgp 300 subnets
 default-information originate
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `router ospf 1` | Start OSPF, process number 1 (only local meaning). |
| ` router-id 3.3.3.3` | The router's OSPF name `3.3.3.3`. You will see it in `show ip ospf neighbor`. |
| ` network 200.8.0.0 0.0.0.255 area 1` | Run OSPF on interfaces in `200.8.0.0` (wildcard `0.0.0.255` = /24) and put them in **area 1**. |
| ` network 200.9.0.0 0.0.0.255 area 1` | Run OSPF on interfaces in `200.9.0.0` (wildcard `0.0.0.255` = /24) and put them in **area 1**. |
| ` redistribute bgp 300 subnets` | Take the routes learned from the ISP (BGP, the other branches) and give them to the branch routers through OSPF. |
| ` default-information originate` | Tell the branch routers: "send unknown destinations (internet) to me". |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-R-EDGE step 3.4](images/devices/MR-R-EDGE/g04-ospf.png)

**3.5 Default route (the way to the internet)**

*Why:* Every packet to an unknown destination (= the internet) follows the default route.

```
ip route 0.0.0.0 0.0.0.0 200.7.0.2
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip route 0.0.0.0 0.0.0.0 200.7.0.2` | **Default route**: everything unknown (the internet) goes to `200.7.0.2`. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-R-EDGE step 3.5](images/devices/MR-R-EDGE/g05-default.png)

**3.6 BGP towards the ISP**

*Why:* BGP is the routing protocol of the internet: it connects different organizations (autonomous systems). The EDGE router advertises **only its own branch networks** to the ISP and learns the other branches from it.

```
router bgp 300
 neighbor 200.7.0.2 remote-as 400
 network 192.168.180.0 mask 255.255.255.0
 network 192.168.190.0 mask 255.255.255.0
 network 192.168.200.0 mask 255.255.255.0
 network 192.168.210.0 mask 255.255.255.0
 network 200.8.0.0 mask 255.255.255.0
 network 200.9.0.0 mask 255.255.255.0
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `router bgp 300` | Start BGP. This network is **AS 300**. |
| ` neighbor 200.7.0.2 remote-as 400` | The BGP neighbor at `200.7.0.2` belongs to AS 400 (the ISP). |
| ` network 192.168.180.0 mask 255.255.255.0` | Advertise the network `192.168.180.0/24` to the ISP. |
| ` network 192.168.190.0 mask 255.255.255.0` | Advertise the network `192.168.190.0/24` to the ISP. |
| ` network 192.168.200.0 mask 255.255.255.0` | Advertise the network `192.168.200.0/24` to the ISP. |
| ` network 192.168.210.0 mask 255.255.255.0` | Advertise the network `192.168.210.0/24` to the ISP. |
| ` network 200.8.0.0 mask 255.255.255.0` | Advertise the network `200.8.0.0/24` to the ISP. |
| ` network 200.9.0.0 mask 255.255.255.0` | Advertise the network `200.9.0.0/24` to the ISP. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![MR-R-EDGE step 3.6](images/devices/MR-R-EDGE/g06-bgp.png)

**4. Save:**

```
end
write memory
```

You must see `[OK]`. **Later, when you come back to this device:** it asks `Password:` → `spacexCON1` (console); then `enable` → `spacexEN1`.

![MR-R-EDGE saved](images/devices/MR-R-EDGE/s-save.png)

**5. ✅ Check** (type in `#` mode):

| Type | You should see |
|---|---|
| `show ip interface brief` | Serial0/0/0, 0/0/1 and 0/1/0 `up up` |
| `show ip route` | the branch VLANs learned from MAIN/BKP (`O` or `D` routes) |

<details><summary>📷 Screenshots of these checks (from the tested build)</summary>

![MR-R-EDGE check](images/devices/MR-R-EDGE/c01-show_ip_interface_brief.png)

![MR-R-EDGE check](images/devices/MR-R-EDGE/c02-show_ip_route.png)

</details>

Then `Ctrl + S`.

#### Device 28 of 29: `ISP` (router 1941)

**What it is:** the internet provider. It connects the three EDGE routers with BGP and holds INTERNET-SRV.

**Its cables (check before you type):**

* `Serial0/0/0` → `TLV-R-EDGE` `Serial0/1/0`
* `Serial0/0/1` → `YOK-R-EDGE` `Serial0/1/0`
* `Serial0/1/0` → `MR-R-EDGE` `Serial0/1/0`
* `GigabitEthernet0/0` → `INTERNET-SRV` `FastEthernet0`
* `GigabitEthernet0/1` → `YOK-ASA` `GigabitEthernet1/1`

**1. Open it:** click `ISP` → **CLI** tab → click in the black area. The first time you see *"Would you like to enter the initial configuration dialog? [yes/no]:"* → type `no` → `Enter`. Press `Enter` again until you see `Router>`.

*What the CLI of a brand-new ISP shows (boot messages; scroll down to the yes/no question)*:

![ISP first boot](images/devices/ISP/00-boot.png)

*After you answer `no` and press `Enter`:*

![ISP prompt](images/devices/ISP/01-prompt.png)

**2. Enter configuration mode:**

```
enable
configure terminal
```

![ISP configuration mode](images/devices/ISP/02-config-mode.png)

The prompt is now `Router(config)#`. (On the ASA, `enable` asks for a password: just press `Enter`.)

**3.1 Basic settings: name, passwords, warning banner**

*Why:* Every device gets a **name** (so you know where you are), an **enable password**, a **console password** and a **warning banner**. This is the first thing the examiner checks.

```
hostname ISP
no ip domain-lookup
enable secret spacexEN1
service password-encryption
banner motd # SpaceX Israel - Authorized access only! #
line console 0
 password spacexCON1
 login
 logging synchronous
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `hostname ISP` | Name the device `ISP`. The prompt changes to `ISP(config)#`, so you always know which device you are on. |
| `no ip domain-lookup` | If you mistype a command, the device would try to look it up as an internet name and freeze for ~30 seconds. This stops that. |
| `enable secret spacexEN1` | Password for the `enable` command. `secret` means it is stored encrypted. |
| `service password-encryption` | Encrypts all the other passwords in the configuration, so nobody can read them on the screen. |
| `banner motd # SpaceX Israel - Authorized access only! #` | Warning message shown to everyone who connects ("authorized access only"). The `#` signs mark the start and end of the text. |
| `line console 0` | Enter the settings of the **console** (the local CLI tab / blue console cable). |
| ` password spacexCON1` | Password needed to open the console. |
| ` login` | Ask for the console password above. |
| ` logging synchronous` | Device messages won't break the line you are typing. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![ISP step 3.1](images/devices/ISP/g01-basic.png)

**3.2 SSH (encrypted remote management)**

*Why:* SSH = encrypted remote login (Telnet sends passwords in clear text). SSH needs a domain name, a user and RSA keys.

```
ip domain-name spacex.com
username admin privilege 15 secret spacexADM1
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 4
 transport input ssh
 login local
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `ip domain-name spacex.com` | A domain name is required to create the SSH encryption keys. |
| `username admin privilege 15 secret spacexADM1` | Local user `admin` with full rights (privilege 15). Used for SSH, and as backup if the RADIUS server is down. |
| `crypto key generate rsa general-keys modulus 1024` | Create the RSA encryption keys. Without them SSH can't work. You will see "% Generating 1024 bit RSA keys". That's normal. |
| `ip ssh version 2` | Use SSH version 2 (the secure one). |
| `line vty 0 4` | Enter the settings of the **virtual lines** (remote logins, 0 4). |
| ` transport input ssh` | Allow remote login **only with SSH** (encrypted). Telnet (not encrypted) is blocked. |
| ` login local` | Remote login checks the local user `admin`. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

*(The line `% You already have RSA keys…` in the picture appears only because this device had keys before. On a new device you see only `Generating 1024 bit RSA keys … [OK]`.)*

![ISP step 3.2](images/devices/ISP/g02-ssh.png)

**3.3 WAN ports (serial links)**

*Why:* Serial links connect the routers of the WAN.

```
interface s0/0/0
 description to TLV-R-EDGE
 ip address 200.3.0.2 255.255.255.0
 clock rate 2000000
 no shutdown
 exit
interface s0/0/1
 description to YOK-R-EDGE
 ip address 200.4.0.2 255.255.255.0
 clock rate 2000000
 no shutdown
 exit
interface s0/1/0
 description to MR-R-EDGE
 ip address 200.7.0.2 255.255.255.0
 clock rate 2000000
 no shutdown
 exit
interface gi0/0
 description to INTERNET-SRV
 ip address 8.8.8.1 255.255.255.0
 no shutdown
 exit
interface gi0/1
 description to YOK-ASA outside
 ip address 200.0.0.1 255.255.255.0
 no shutdown
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface s0/0/0` | The **serial** WAN port s0/0/0. |
| ` description to TLV-R-EDGE` | Only a label for humans. It shows in `show interfaces`. |
| ` ip address 200.3.0.2 255.255.255.0` | IP address `200.3.0.2`, mask `255.255.255.0`. |
| ` clock rate 2000000` | The DCE end of a serial cable gives the clock (speed: 2 Mbit/s). On the DTE end this line is ignored, so it's safe. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `interface s0/0/1` | The **serial** WAN port s0/0/1. |
| ` description to YOK-R-EDGE` | Only a label for humans. It shows in `show interfaces`. |
| ` ip address 200.4.0.2 255.255.255.0` | IP address `200.4.0.2`, mask `255.255.255.0`. |
| ` clock rate 2000000` | The DCE end of a serial cable gives the clock (speed: 2 Mbit/s). On the DTE end this line is ignored, so it's safe. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `interface s0/1/0` | The **serial** WAN port s0/1/0. |
| ` description to MR-R-EDGE` | Only a label for humans. It shows in `show interfaces`. |
| ` ip address 200.7.0.2 255.255.255.0` | IP address `200.7.0.2`, mask `255.255.255.0`. |
| ` clock rate 2000000` | The DCE end of a serial cable gives the clock (speed: 2 Mbit/s). On the DTE end this line is ignored, so it's safe. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `interface gi0/0` | The physical port towards the distribution switch. It gets no IP itself; the sub-interfaces carry the IPs. |
| ` description to INTERNET-SRV` | Only a label for humans. It shows in `show interfaces`. |
| ` ip address 8.8.8.1 255.255.255.0` | IP address `8.8.8.1`, mask `255.255.255.0`. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `interface gi0/1` | Port towards the ASA (Yokneam's firewall). |
| ` description to YOK-ASA outside` | Only a label for humans. It shows in `show interfaces`. |
| ` ip address 200.0.0.1 255.255.255.0` | IP address `200.0.0.1`, mask `255.255.255.0`. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![ISP step 3.3](images/devices/ISP/g03-wan.png)

**3.4 BGP with the three branches**

*Why:* BGP is the routing protocol of the internet: it connects different organizations (autonomous systems). The EDGE router advertises **only its own branch networks** to the ISP and learns the other branches from it.

```
router bgp 400
 neighbor 200.3.0.1 remote-as 100
 neighbor 200.4.0.1 remote-as 200
 neighbor 200.7.0.1 remote-as 300
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `router bgp 400` | Start BGP. This network is **AS 400**. |
| ` neighbor 200.3.0.1 remote-as 100` | The BGP neighbor at `200.3.0.1` belongs to AS 100 (a branch EDGE router). |
| ` neighbor 200.4.0.1 remote-as 200` | The BGP neighbor at `200.4.0.1` belongs to AS 200 (a branch EDGE router). |
| ` neighbor 200.7.0.1 remote-as 300` | The BGP neighbor at `200.7.0.1` belongs to AS 300 (a branch EDGE router). |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![ISP step 3.4](images/devices/ISP/g04-bgp.png)

**4. Save:**

```
end
write memory
```

You must see `[OK]`. **Later, when you come back to this device:** it asks `Password:` → `spacexCON1` (console); then `enable` → `spacexEN1`.

![ISP saved](images/devices/ISP/s-save.png)

**5. ✅ Check** (type in `#` mode):

| Type | You should see |
|---|---|
| `show ip bgp summary` | 3 neighbors, each with a **number** in the last column (not `Idle`/`Active`) |

<details><summary>📷 Screenshots of these checks (from the tested build)</summary>

![ISP check](images/devices/ISP/c01-show_ip_bgp_summary.png)

</details>

Then `Ctrl + S`.

### The ASA firewall (Yokneam)

> ⚠️ **ASA rule:** don't type `exit` after `object network …` or inside `policy-map …`. The Packet Tracer ASA leaves those modes by itself, and an extra `exit` throws you out of configuration mode (then every next line gives `% Invalid input`). If it happens: type `configure terminal` and continue from the line that failed.

#### Device 29 of 29: `YOK-ASA` (ASA 5506-X)

**What it is:** Yokneam's firewall between YOK-R-MAIN (inside) and the ISP (outside).

**Its cables (check before you type):**

* `GigabitEthernet1/1` → `ISP` `GigabitEthernet0/1`
* `GigabitEthernet1/2` → `YOK-R-MAIN` `GigabitEthernet0/1`

**1. Open it:** click `YOK-ASA` → **CLI** tab → click in the black area. You see `ciscoasa>`. Type `enable` → at `Password:` just press **Enter** (no password yet).

*What the CLI of a brand-new ASA shows: boot messages and then directly the prompt `ciscoasa>` (there is **no** yes/no setup question on the ASA)*:

![YOK-ASA first boot](images/devices/YOK-ASA/00-boot.png)

*After `enable` (the password is empty: just press `Enter`) the prompt is `ciscoasa#`:*

![YOK-ASA prompt](images/devices/YOK-ASA/01-prompt.png)

**2. Enter configuration mode:**

```
enable
configure terminal
```

![YOK-ASA configuration mode](images/devices/YOK-ASA/02-config-mode.png)

The prompt is now `ciscoasa(config)#`. (On the ASA, `enable` asks for a password: just press `Enter`.)

**3.1 Basic settings: name and enable password**

*Why:* Every device gets a **name** (so you know where you are) and a password for `enable`. On the ASA we set only these two; console and remote logins are not used on the ASA in this project.

```
hostname YOK-ASA
enable password spacexEN1
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `hostname YOK-ASA` | Name the device `YOK-ASA`. The prompt changes to `YOK-ASA(config)#`, so you always know which device you are on. |
| `enable password spacexEN1` | Password for `enable` on the ASA. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-ASA step 3.1](images/devices/YOK-ASA/g01-basic.png)

**3.2 ASA interfaces and security zones**

*Why:* The ASA works with zones: `inside` (level 100) is trusted, `outside` (level 0) is the internet. Inside → outside is allowed; outside → inside is blocked unless a rule allows it.

```
interface g1/1
 nameif outside
 security-level 0
 ip address 200.0.0.2 255.255.255.0
 no shutdown
 exit
interface g1/2
 nameif inside
 security-level 100
 ip address 10.10.10.1 255.255.255.0
 no shutdown
 exit
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `interface g1/1` | ASA port GigabitEthernet1/1 (towards the ISP). |
| ` nameif outside` | Name of this ASA interface: `outside`. |
| ` security-level 0` | Security level 0 (0 = untrusted internet). Traffic may flow from a high level to a low level, not the opposite. |
| ` ip address 200.0.0.2 255.255.255.0` | IP address `200.0.0.2`, mask `255.255.255.0`. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |
| `interface g1/2` | ASA port GigabitEthernet1/2 (towards YOK-R-MAIN). |
| ` nameif inside` | Name of this ASA interface: `inside`. |
| ` security-level 100` | Security level 100 (100 = fully trusted inside). Traffic may flow from a high level to a low level, not the opposite. |
| ` ip address 10.10.10.1 255.255.255.0` | IP address `10.10.10.1`, mask `255.255.255.0`. |
| ` no shutdown` | Turn the interface **on**. Router and ASA ports, a switch's `interface vlan`, and ports we shut as unused all start OFF. |
| ` exit` | Go back one level (for example from `(config-if)#` to `(config)#`). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-ASA step 3.2](images/devices/YOK-ASA/g02-asa-if.png)

**3.3 ASA routes**

*Why:* The ASA must know where the internet is and where the Yokneam networks are.

```
route outside 0.0.0.0 0.0.0.0 200.0.0.1
route inside 192.168.8.0 255.255.248.0 10.10.10.2
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `route outside 0.0.0.0 0.0.0.0 200.0.0.1` | ASA default route: the internet is through the ISP `200.0.0.1`. |
| `route inside 192.168.8.0 255.255.248.0 10.10.10.2` | The Yokneam VLANs (192.168.8.0/21 = 192.168.8.x–192.168.15.x) are behind YOK-R-MAIN `10.10.10.2`. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-ASA step 3.3](images/devices/YOK-ASA/g03-asa-route.png)

**3.4 ASA NAT (PAT + static NAT)**

*Why:* PAT: all Yokneam PCs go out with the ASA's address. Static NAT: the Yokneam web server is reachable from the internet as 200.0.0.10.

```
object network YOK-LAN
 subnet 192.168.8.0 255.255.248.0
 nat (inside,outside) dynamic interface
object network YOK-WEB
 host 192.168.13.1
 nat (inside,outside) static 200.0.0.10
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `object network YOK-LAN` | Create a named object `YOK-LAN`. |
| ` subnet 192.168.8.0 255.255.248.0` | The object is the network 192.168.8.0/21 (all Yokneam VLANs). |
| ` nat (inside,outside) dynamic interface` | **PAT** on the ASA: inside addresses leave with the ASA's outside address `200.0.0.2`. |
| `object network YOK-WEB` | Create a named object `YOK-WEB`. |
| ` host 192.168.13.1` | The object is one host: the Yokneam server `192.168.13.1`. |
| ` nat (inside,outside) static 200.0.0.10` | **Static NAT**: the server is published to the internet as `200.0.0.10` (always the same address). |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-ASA step 3.4](images/devices/YOK-ASA/g04-asa-nat.png)

**3.5 ASA firewall rule (outside → inside)**

*Why:* By default nothing may enter from outside. We allow only web traffic to the server, and the answers to pings.

```
access-list OUTSIDE-IN extended permit tcp any host 192.168.13.1 eq www
access-list OUTSIDE-IN extended permit icmp any any echo-reply
access-group OUTSIDE-IN in interface outside
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `access-list OUTSIDE-IN extended permit tcp any host 192.168.13.1 eq www` | Allow web traffic (TCP port 80) from the internet to the Yokneam server (use the **real** inside address). |
| `access-list OUTSIDE-IN extended permit icmp any any echo-reply` | Allow **answers** to pings to come back in. |
| `access-group OUTSIDE-IN in interface outside` | Apply the ACL `OUTSIDE-IN` to traffic entering the **outside** interface. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

![YOK-ASA step 3.5](images/devices/YOK-ASA/g05-asa-acl.png)

**3.6 ASA inspection (let answers come back)**

*Why:* The ASA remembers outgoing sessions and automatically allows their answers back in.

```
class-map inspection_default
 match default-inspection-traffic
policy-map global_policy
 class inspection_default
  inspect icmp
  inspect http
  inspect dns
service-policy global_policy global
```

<details><summary>Explain every line</summary>

| You type | What it means / why |
|---|---|
| `class-map inspection_default` | Select a group of traffic called `inspection_default`. |
| ` match default-inspection-traffic` | The group = all standard protocols (ICMP, HTTP, DNS…). |
| `policy-map global_policy` | Open the ASA's global inspection policy. |
| ` class inspection_default` | Inside it, work on the group above. |
| `  inspect icmp` | **Inspect** ICMP: the ASA remembers outgoing ICMP sessions and lets their answers back in. |
| `  inspect http` | **Inspect** HTTP: the ASA remembers outgoing HTTP sessions and lets their answers back in. |
| `  inspect dns` | **Inspect** DNS: the ASA remembers outgoing DNS sessions and lets their answers back in. |
| `service-policy global_policy global` | Activate the policy on all interfaces. |

</details>

*This is how your screen looks after you paste it (check: no `% Invalid input` lines):*

*(The line `WARNING: Policy map global_policy is already configured as a service policy` is normal: the ASA already had this policy. Nothing to fix.)*

![YOK-ASA step 3.6](images/devices/YOK-ASA/g06-asa-insp.png)

**4. Save:**

```
end
write memory
```

You must see `[OK]`. **Later:** `enable` → `Password:` → `spacexEN1`.

![YOK-ASA saved](images/devices/YOK-ASA/s-save.png)

**5. ✅ Check** (type in `#` mode):

| Type | You should see |
|---|---|
| `show interface ip brief` | GigabitEthernet1/1 200.0.0.2 up, GigabitEthernet1/2 10.10.10.1 up |
| `show nat` | two rules: `dynamic YOK-LAN interface` and `static YOK-WEB 200.0.0.10` |

<details><summary>📷 Screenshots of these checks (from the tested build)</summary>

![YOK-ASA check](images/devices/YOK-ASA/c01-show_interface_ip_brief.png)

![YOK-ASA check](images/devices/YOK-ASA/c02-show_nat.png)

</details>

Then `Ctrl + S`.

✅ **Big check after Step D** (on `TLV-R-MAIN`, `show ip route`): you see the networks of the other branches (`O E2 192.168.10.0/24 …`, `O E2 192.168.180.0/24 …`) and `Gateway of last resort is 200.1.0.2`. On `ISP`, `show ip bgp summary`:

```
Neighbor        V    AS MsgRcvd MsgSent   TblVer  InQ OutQ Up/Down  State/PfxRcd
200.3.0.1       4   100      10       4        19    0    0 00:02:31        4
200.4.0.1       4   200      10       4        19    0    0 00:02:31        4
200.7.0.1       4   300       9       3        19    0    0 00:01:38        4
```

If something is missing, go to [Troubleshooting](#11-troubleshooting).

---

## 7. Step E: configure the 4 servers

*Why servers?* Each branch server gives the PCs their addresses (**DHCP**), translates names like `www.spacex.com` (**DNS**), checks the admins' passwords for the routers (**AAA/RADIUS**), gives the time (**NTP**), keeps the logs (**Syslog**), and runs the web site (**HTTP**) and mail (**EMAIL**).

**How to open the server:** click it → a window with tabs opens. You use two tabs: **Desktop** (for its own IP address) and **Services** (for the services).

![Desktop tab](images/22-desktop-tab.png)

### Server 1 of 4: `TLV-SRV`

**a) IP address**: click `TLV-SRV` → **Desktop** tab → **IP Configuration** → click **Static** → type:

| Field | Type |
|---|---|
| IPv4 Address | `192.168.160.1` |
| Subnet Mask | `255.255.255.0` |
| Default Gateway | `192.168.160.254` |
| DNS Server | `192.168.160.1` |

*Why static?* Servers must always have the same address, because everybody looks for them there (the routers' `ip helper-address`, `radius-server`, `ntp server`…).

*Static IP on `TLV-SRV`, as it must look when you are done:*

![TLV-SRV Static IP](images/servers/TLV-SRV/ip.png)

Close the IP Configuration (`X` at its top-right). Now click the **Services** tab.

![Services](images/24-services-http.png)

**b) DHCP**: on the left click `DHCP` → click **On**. Then, **for each row of this table**: click in each field, delete what's there, type the value → click **Add**:

| Pool Name | Default Gateway | DNS Server | Start IP Address | Subnet Mask | Maximum Number of Users |
|---|---|---|---|---|---|
| `MANAGEMENT` | `192.168.100.254` | `192.168.160.1` | `192.168.100.11` | `255.255.255.0` | `100` |
| `STARLINK-SALES` | `192.168.120.254` | `192.168.160.1` | `192.168.120.11` | `255.255.255.0` | `100` |
| `CUSTOMER-SERVICE` | `192.168.140.254` | `192.168.160.1` | `192.168.140.11` | `255.255.255.0` | `100` |

*Why:* one pool per department VLAN. The server picks the pool whose gateway is in the network the request came from (the router tells it). Leave the default `serverPool` as it is.

*DHCP on `TLV-SRV`, as it must look when you are done:*

![TLV-SRV DHCP](images/servers/TLV-SRV/dhcp.png)

**c) DNS**: click `DNS` → **On**. For each row: type **Name**, **Address** (Type stays `A Record`) → **Add**:

| Name | Address |
|---|---|
| `www.spacex.com` | `192.168.160.1` |
| `tlv-srv.spacex.com` | `192.168.160.1` |
| `yok-srv.spacex.com` | `192.168.13.1` |
| `mr-srv.spacex.com` | `192.168.210.1` |
| `mail.spacex.com` | `192.168.160.1` |
| `www.starlink.com` | `8.8.8.8` |

*DNS on `TLV-SRV`, as it must look when you are done:*

![TLV-SRV DNS](images/servers/TLV-SRV/dns.png)

**d) SYSLOG**: click `SYSLOG` → **On**. *Why:* the routers send their messages here (`logging host`).

*Syslog on `TLV-SRV`, as it must look when you are done:*

![TLV-SRV Syslog](images/servers/TLV-SRV/syslog.png)

**e) AAA**: click `AAA` → Service **On**. Under *Network Configuration* fill **Client Name**, **Client IP**, **Secret**, ServerType `Radius` → **Add**, for both rows:

| Client Name | Client IP | Secret | ServerType |
|---|---|---|---|
| `TLV-R-MAIN` | `192.168.160.252` | `spacexRAD` | `Radius` |
| `TLV-R-BKP` | `192.168.160.253` | `spacexRAD` | `Radius` |

Under *User Setup*: Username `netadmin`, Password `spacexAAA1` → **Add**.

*Why these IPs?* A router talks to the server from its interface **in the SERVERS VLAN**: MAIN = `.252`, BKP = `.253`. The Secret must be the same as `radius-server host … key spacexRAD` on the routers.

*AAA on `TLV-SRV`, as it must look when you are done:*

![TLV-SRV AAA](images/servers/TLV-SRV/aaa.png)

**f) NTP**: click `NTP` → **On** → under Authentication click **Enable** → Key `1`, Password `spacexNTP`. *Why:* same key as `ntp authentication-key 1 md5 spacexNTP` on the routers.

*NTP on `TLV-SRV`, as it must look when you are done:*

![TLV-SRV NTP](images/servers/TLV-SRV/ntp.png)

**g) EMAIL**: click `EMAIL` → Domain Name `spacex.com` → **Set**. Then User `tlv1`, Password `spacexMAIL1` → **+**; User `tlv2`, Password `spacexMAIL1` → **+**.

*Email on `TLV-SRV`, as it must look when you are done:*

![TLV-SRV Email](images/servers/TLV-SRV/email.png)

**h) HTTP**: click `HTTP`: it is already **On**. Nothing to do (this is the branch web site).

*HTTP on `TLV-SRV`, as it must look when you are done:*

![TLV-SRV HTTP](images/servers/TLV-SRV/http.png)

Close the window. `Ctrl + S`.

### Server 2 of 4: `YOK-SRV`

**a) IP address**: click `YOK-SRV` → **Desktop** tab → **IP Configuration** → click **Static** → type:

| Field | Type |
|---|---|
| IPv4 Address | `192.168.13.1` |
| Subnet Mask | `255.255.255.0` |
| Default Gateway | `192.168.13.254` |
| DNS Server | `192.168.13.1` |

*Why static?* Servers must always have the same address, because everybody looks for them there (the routers' `ip helper-address`, `radius-server`, `ntp server`…).

*Static IP on `YOK-SRV`, as it must look when you are done:*

![YOK-SRV Static IP](images/servers/YOK-SRV/ip.png)

Close the IP Configuration (`X` at its top-right). Now click the **Services** tab.

**b) DHCP**: on the left click `DHCP` → click **On**. Then, **for each row of this table**: click in each field, delete what's there, type the value → click **Add**:

| Pool Name | Default Gateway | DNS Server | Start IP Address | Subnet Mask | Maximum Number of Users |
|---|---|---|---|---|---|
| `MANAGEMENT` | `192.168.10.254` | `192.168.13.1` | `192.168.10.11` | `255.255.255.0` | `100` |
| `SOFTWARE-ENG` | `192.168.11.254` | `192.168.13.1` | `192.168.11.11` | `255.255.255.0` | `100` |
| `AVIONICS` | `192.168.12.254` | `192.168.13.1` | `192.168.12.11` | `255.255.255.0` | `100` |

*Why:* one pool per department VLAN. The server picks the pool whose gateway is in the network the request came from (the router tells it). Leave the default `serverPool` as it is.

*DHCP on `YOK-SRV`, as it must look when you are done:*

![YOK-SRV DHCP](images/servers/YOK-SRV/dhcp.png)

**c) DNS**: click `DNS` → **On**. For each row: type **Name**, **Address** (Type stays `A Record`) → **Add**:

| Name | Address |
|---|---|
| `www.spacex.com` | `192.168.160.1` |
| `tlv-srv.spacex.com` | `192.168.160.1` |
| `yok-srv.spacex.com` | `192.168.13.1` |
| `mr-srv.spacex.com` | `192.168.210.1` |
| `mail.spacex.com` | `192.168.160.1` |
| `www.starlink.com` | `8.8.8.8` |

*DNS on `YOK-SRV`, as it must look when you are done:*

![YOK-SRV DNS](images/servers/YOK-SRV/dns.png)

**d) SYSLOG**: click `SYSLOG` → **On**. *Why:* the routers send their messages here (`logging host`).

*Syslog on `YOK-SRV`, as it must look when you are done:*

![YOK-SRV Syslog](images/servers/YOK-SRV/syslog.png)

**e) AAA**: click `AAA` → Service **On**. Under *Network Configuration* fill **Client Name**, **Client IP**, **Secret**, ServerType `Radius` → **Add**, for both rows:

| Client Name | Client IP | Secret | ServerType |
|---|---|---|---|
| `YOK-R-MAIN` | `192.168.13.252` | `spacexRAD` | `Radius` |
| `YOK-R-BKP` | `192.168.13.253` | `spacexRAD` | `Radius` |

Under *User Setup*: Username `netadmin`, Password `spacexAAA1` → **Add**.

*Why these IPs?* A router talks to the server from its interface **in the SERVERS VLAN**: MAIN = `.252`, BKP = `.253`. The Secret must be the same as `radius-server host … key spacexRAD` on the routers.

*AAA on `YOK-SRV`, as it must look when you are done:*

![YOK-SRV AAA](images/servers/YOK-SRV/aaa.png)

**f) NTP**: click `NTP` → **On** → under Authentication click **Enable** → Key `1`, Password `spacexNTP`. *Why:* same key as `ntp authentication-key 1 md5 spacexNTP` on the routers.

*NTP on `YOK-SRV`, as it must look when you are done:*

![YOK-SRV NTP](images/servers/YOK-SRV/ntp.png)

**g) EMAIL**: click `EMAIL` → Domain Name `spacex.com` → **Set**. Then User `yok1`, Password `spacexMAIL1` → **+**; User `yok2`, Password `spacexMAIL1` → **+**.

*Email on `YOK-SRV`, as it must look when you are done:*

![YOK-SRV Email](images/servers/YOK-SRV/email.png)

**h) HTTP**: click `HTTP`: it is already **On**. Nothing to do (this is the branch web site).

*HTTP on `YOK-SRV`, as it must look when you are done:*

![YOK-SRV HTTP](images/servers/YOK-SRV/http.png)

Close the window. `Ctrl + S`.

### Server 3 of 4: `MR-SRV`

**a) IP address**: click `MR-SRV` → **Desktop** tab → **IP Configuration** → click **Static** → type:

| Field | Type |
|---|---|
| IPv4 Address | `192.168.210.1` |
| Subnet Mask | `255.255.255.0` |
| Default Gateway | `192.168.210.254` |
| DNS Server | `192.168.210.1` |

*Why static?* Servers must always have the same address, because everybody looks for them there (the routers' `ip helper-address`, `radius-server`, `ntp server`…).

*Static IP on `MR-SRV`, as it must look when you are done:*

![MR-SRV Static IP](images/servers/MR-SRV/ip.png)

Close the IP Configuration (`X` at its top-right). Now click the **Services** tab.

**b) DHCP**: on the left click `DHCP` → click **On**. Then, **for each row of this table**: click in each field, delete what's there, type the value → click **Add**:

| Pool Name | Default Gateway | DNS Server | Start IP Address | Subnet Mask | Maximum Number of Users |
|---|---|---|---|---|---|
| `MANAGEMENT` | `192.168.180.254` | `192.168.210.1` | `192.168.180.11` | `255.255.255.0` | `100` |
| `GROUND-STATION` | `192.168.190.254` | `192.168.210.1` | `192.168.190.11` | `255.255.255.0` | `100` |
| `SATELLITE-CTRL` | `192.168.200.254` | `192.168.210.1` | `192.168.200.11` | `255.255.255.0` | `100` |

*Why:* one pool per department VLAN. The server picks the pool whose gateway is in the network the request came from (the router tells it). Leave the default `serverPool` as it is.

*DHCP on `MR-SRV`, as it must look when you are done:*

![MR-SRV DHCP](images/servers/MR-SRV/dhcp.png)

**c) DNS**: click `DNS` → **On**. For each row: type **Name**, **Address** (Type stays `A Record`) → **Add**:

| Name | Address |
|---|---|
| `www.spacex.com` | `192.168.160.1` |
| `tlv-srv.spacex.com` | `192.168.160.1` |
| `yok-srv.spacex.com` | `192.168.13.1` |
| `mr-srv.spacex.com` | `192.168.210.1` |
| `mail.spacex.com` | `192.168.160.1` |
| `www.starlink.com` | `8.8.8.8` |

*DNS on `MR-SRV`, as it must look when you are done:*

![MR-SRV DNS](images/servers/MR-SRV/dns.png)

**d) SYSLOG**: click `SYSLOG` → **On**. *Why:* the routers send their messages here (`logging host`).

*Syslog on `MR-SRV`, as it must look when you are done:*

![MR-SRV Syslog](images/servers/MR-SRV/syslog.png)

**e) AAA**: click `AAA` → Service **On**. Under *Network Configuration* fill **Client Name**, **Client IP**, **Secret**, ServerType `Radius` → **Add**, for both rows:

| Client Name | Client IP | Secret | ServerType |
|---|---|---|---|
| `MR-R-MAIN` | `192.168.210.252` | `spacexRAD` | `Radius` |
| `MR-R-BKP` | `192.168.210.253` | `spacexRAD` | `Radius` |

Under *User Setup*: Username `netadmin`, Password `spacexAAA1` → **Add**.

*Why these IPs?* A router talks to the server from its interface **in the SERVERS VLAN**: MAIN = `.252`, BKP = `.253`. The Secret must be the same as `radius-server host … key spacexRAD` on the routers.

*AAA on `MR-SRV`, as it must look when you are done:*

![MR-SRV AAA](images/servers/MR-SRV/aaa.png)

**f) NTP**: click `NTP` → **On** → under Authentication click **Enable** → Key `1`, Password `spacexNTP`. *Why:* same key as `ntp authentication-key 1 md5 spacexNTP` on the routers.

*NTP on `MR-SRV`, as it must look when you are done:*

![MR-SRV NTP](images/servers/MR-SRV/ntp.png)

**g) EMAIL**: click `EMAIL` → Domain Name `spacex.com` → **Set**. Then User `mr1`, Password `spacexMAIL1` → **+**; User `mr2`, Password `spacexMAIL1` → **+**.

*Email on `MR-SRV`, as it must look when you are done:*

![MR-SRV Email](images/servers/MR-SRV/email.png)

**h) HTTP**: click `HTTP`: it is already **On**. Nothing to do (this is the branch web site).

*HTTP on `MR-SRV`, as it must look when you are done:*

![MR-SRV HTTP](images/servers/MR-SRV/http.png)

Close the window. `Ctrl + S`.

### Server 4 of 4: `INTERNET-SRV`

**a) IP address**: click `INTERNET-SRV` → **Desktop** tab → **IP Configuration** → click **Static** → type:

| Field | Type |
|---|---|
| IPv4 Address | `8.8.8.8` |
| Subnet Mask | `255.255.255.0` |
| Default Gateway | `8.8.8.1` |
| DNS Server | `8.8.8.8` |

*Why static?* Servers must always have the same address, because everybody looks for them there (the routers' `ip helper-address`, `radius-server`, `ntp server`…).

*Static IP on `INTERNET-SRV`, as it must look when you are done:*

![INTERNET-SRV Static IP](images/servers/INTERNET-SRV/ip.png)

Close the IP Configuration (`X` at its top-right). Now click the **Services** tab.

**b) DNS**: `DNS` → **On** → Name `www.starlink.com`, Address `8.8.8.8` → **Add**. **HTTP** is already On. *Why:* this server plays "the internet".

*DNS on `INTERNET-SRV`, as it must look when you are done:*

![INTERNET-SRV DNS](images/servers/INTERNET-SRV/dns.png)

*HTTP on `INTERNET-SRV`, as it must look when you are done:*

![INTERNET-SRV HTTP](images/servers/INTERNET-SRV/http.png)

Close the window. `Ctrl + S`.

---

## 8. Step F: configure the 27 PCs

For **each PC**: click it → **Desktop** tab → **IP Configuration** → click **DHCP**. Wait 2–5 seconds: it shows *"DHCP request successful"* and fills in the address. Close the window.

![PC DHCP](images/32-pc-ip-config-dhcp.png)

*Why DHCP?* Nobody types addresses on 27 PCs by hand. The PC shouts a DHCP request → the router forwards it (`ip helper-address`) → the branch server answers from the pool of that VLAN.

| PC | VLAN | You should get |
|---|---|---|
| `TLV-PC1` | 100 MANAGEMENT | `192.168.100.x` (x between 11 and 110), gateway `192.168.100.254`, DNS `192.168.160.1` |
| `TLV-PC2` | 100 MANAGEMENT | `192.168.100.x` (x between 11 and 110), gateway `192.168.100.254`, DNS `192.168.160.1` |
| `TLV-PC3` | 100 MANAGEMENT | `192.168.100.x` (x between 11 and 110), gateway `192.168.100.254`, DNS `192.168.160.1` |
| `TLV-PC4` | 120 STARLINK-SALES | `192.168.120.x` (x between 11 and 110), gateway `192.168.120.254`, DNS `192.168.160.1` |
| `TLV-PC5` | 120 STARLINK-SALES | `192.168.120.x` (x between 11 and 110), gateway `192.168.120.254`, DNS `192.168.160.1` |
| `TLV-PC6` | 120 STARLINK-SALES | `192.168.120.x` (x between 11 and 110), gateway `192.168.120.254`, DNS `192.168.160.1` |
| `TLV-PC7` | 140 CUSTOMER-SERVICE | `192.168.140.x` (x between 11 and 110), gateway `192.168.140.254`, DNS `192.168.160.1` |
| `TLV-PC8` | 140 CUSTOMER-SERVICE | `192.168.140.x` (x between 11 and 110), gateway `192.168.140.254`, DNS `192.168.160.1` |
| `TLV-PC9` | 140 CUSTOMER-SERVICE | `192.168.140.x` (x between 11 and 110), gateway `192.168.140.254`, DNS `192.168.160.1` |
| `YOK-PC1` | 10 MANAGEMENT | `192.168.10.x` (x between 11 and 110), gateway `192.168.10.254`, DNS `192.168.13.1` |
| `YOK-PC2` | 10 MANAGEMENT | `192.168.10.x` (x between 11 and 110), gateway `192.168.10.254`, DNS `192.168.13.1` |
| `YOK-PC3` | 10 MANAGEMENT | `192.168.10.x` (x between 11 and 110), gateway `192.168.10.254`, DNS `192.168.13.1` |
| `YOK-PC4` | 11 SOFTWARE-ENG | `192.168.11.x` (x between 11 and 110), gateway `192.168.11.254`, DNS `192.168.13.1` |
| `YOK-PC5` | 11 SOFTWARE-ENG | `192.168.11.x` (x between 11 and 110), gateway `192.168.11.254`, DNS `192.168.13.1` |
| `YOK-PC6` | 11 SOFTWARE-ENG | `192.168.11.x` (x between 11 and 110), gateway `192.168.11.254`, DNS `192.168.13.1` |
| `YOK-PC7` | 12 AVIONICS | `192.168.12.x` (x between 11 and 110), gateway `192.168.12.254`, DNS `192.168.13.1` |
| `YOK-PC8` | 12 AVIONICS | `192.168.12.x` (x between 11 and 110), gateway `192.168.12.254`, DNS `192.168.13.1` |
| `YOK-PC9` | 12 AVIONICS | `192.168.12.x` (x between 11 and 110), gateway `192.168.12.254`, DNS `192.168.13.1` |
| `MR-PC1` | 180 MANAGEMENT | `192.168.180.x` (x between 11 and 110), gateway `192.168.180.254`, DNS `192.168.210.1` |
| `MR-PC2` | 180 MANAGEMENT | `192.168.180.x` (x between 11 and 110), gateway `192.168.180.254`, DNS `192.168.210.1` |
| `MR-PC3` | 180 MANAGEMENT | `192.168.180.x` (x between 11 and 110), gateway `192.168.180.254`, DNS `192.168.210.1` |
| `MR-PC4` | 190 GROUND-STATION | `192.168.190.x` (x between 11 and 110), gateway `192.168.190.254`, DNS `192.168.210.1` |
| `MR-PC5` | 190 GROUND-STATION | `192.168.190.x` (x between 11 and 110), gateway `192.168.190.254`, DNS `192.168.210.1` |
| `MR-PC6` | 190 GROUND-STATION | `192.168.190.x` (x between 11 and 110), gateway `192.168.190.254`, DNS `192.168.210.1` |
| `MR-PC7` | 200 SATELLITE-CTRL | `192.168.200.x` (x between 11 and 110), gateway `192.168.200.254`, DNS `192.168.210.1` |
| `MR-PC8` | 200 SATELLITE-CTRL | `192.168.200.x` (x between 11 and 110), gateway `192.168.200.254`, DNS `192.168.210.1` |
| `MR-PC9` | 200 SATELLITE-CTRL | `192.168.200.x` (x between 11 and 110), gateway `192.168.200.254`, DNS `192.168.210.1` |

<details><summary>📷 Screenshot of every PC after DHCP (from the tested build)</summary>

**TLV-PC1**

![TLV-PC1](images/pcs/TLV-PC1.png)

**TLV-PC2**

![TLV-PC2](images/pcs/TLV-PC2.png)

**TLV-PC3**

![TLV-PC3](images/pcs/TLV-PC3.png)

**TLV-PC4**

![TLV-PC4](images/pcs/TLV-PC4.png)

**TLV-PC5**

![TLV-PC5](images/pcs/TLV-PC5.png)

**TLV-PC6**

![TLV-PC6](images/pcs/TLV-PC6.png)

**TLV-PC7**

![TLV-PC7](images/pcs/TLV-PC7.png)

**TLV-PC8**

![TLV-PC8](images/pcs/TLV-PC8.png)

**TLV-PC9**

![TLV-PC9](images/pcs/TLV-PC9.png)

**YOK-PC1**

![YOK-PC1](images/pcs/YOK-PC1.png)

**YOK-PC2**

![YOK-PC2](images/pcs/YOK-PC2.png)

**YOK-PC3**

![YOK-PC3](images/pcs/YOK-PC3.png)

**YOK-PC4**

![YOK-PC4](images/pcs/YOK-PC4.png)

**YOK-PC5**

![YOK-PC5](images/pcs/YOK-PC5.png)

**YOK-PC6**

![YOK-PC6](images/pcs/YOK-PC6.png)

**YOK-PC7**

![YOK-PC7](images/pcs/YOK-PC7.png)

**YOK-PC8**

![YOK-PC8](images/pcs/YOK-PC8.png)

**YOK-PC9**

![YOK-PC9](images/pcs/YOK-PC9.png)

**MR-PC1**

![MR-PC1](images/pcs/MR-PC1.png)

**MR-PC2**

![MR-PC2](images/pcs/MR-PC2.png)

**MR-PC3**

![MR-PC3](images/pcs/MR-PC3.png)

**MR-PC4**

![MR-PC4](images/pcs/MR-PC4.png)

**MR-PC5**

![MR-PC5](images/pcs/MR-PC5.png)

**MR-PC6**

![MR-PC6](images/pcs/MR-PC6.png)

**MR-PC7**

![MR-PC7](images/pcs/MR-PC7.png)

**MR-PC8**

![MR-PC8](images/pcs/MR-PC8.png)

**MR-PC9**

![MR-PC9](images/pcs/MR-PC9.png)

</details>

> The address fields are **light grey** after DHCP: that is normal. Packet Tracer greys them because DHCP filled them in, not you.

> If you get `169.254.x.x` (*"DHCP failed. APIPA is being used"*), see [Troubleshooting](#11-troubleshooting). Click **Static** and then **DHCP** again to retry.

🎉 **The network is built.** `Ctrl + S`.

---

## 9. Step G: test everything

### I1. Ping tests

Open a PC → **Desktop** → **Command Prompt** and type the command. (The first ping often loses 1 packet while ARP works. That's normal.)

![Ping](images/33-pc-command-prompt-ping.png)

| # | From | Command | Expected | What it proves |
|---|---|---|---|---|
| 1 | TLV-PC4 | `ping 192.168.160.1` | Reply | VLANs + router-on-a-stick + HSRP |
| 2 | TLV-PC1 | `ping 192.168.13.1` | Reply | Tel Aviv → Yokneam: OSPF + BGP + EIGRP + redistribution |
| 3 | TLV-PC2 | `ping 192.168.210.1` | Reply | Tel Aviv → Mitzpe Ramon |
| 4 | MR-PC1 | `ping 192.168.13.1` | Reply | Mitzpe Ramon → Yokneam (not translated, thanks to the NAT ACL) |
| 5 | TLV-PC5 | `ping 8.8.8.8` | Reply | internet via BGP default route |
| 6 | MR-PC4 | `ping 8.8.8.8` | Reply | internet with **PAT** (on MR-R-MAIN: `show ip nat translations`) |
| 7 | YOK-PC1 | `ping 8.8.8.8` | Reply | internet through the **ASA** (on the ASA: `show nat` → hits) |
| 8 | TLV-PC8 | `ping www.starlink.com` | Reply from 8.8.8.8 | **DNS** works |
| 9 | TLV-PC7 (Customer Service) | `ping 192.168.100.11` | **Destination host unreachable** | the **ACL** blocks CS → Management ✔ |
| 10 | YOK-PC7 (Avionics) | `ping 192.168.10.11` | **unreachable** | Yokneam ACL ✔ |
| 11 | MR-PC7 (Satellite ctrl) | `ping 192.168.180.11` | **unreachable** | Mitzpe Ramon ACL ✔ |
| 12 | INTERNET-SRV → **Web Browser** | `http://200.0.0.10` | the Yokneam server's web page | **static NAT** + ASA ACL ✔ |

> In test 9–11 use the IP of a real PC in the management VLAN (`ipconfig` on TLV-PC1 shows it).

> **Test 12 says `Request Timeout` the first time?** That is normal, not a mistake in your configuration. The first time, every device on the way (ISP → ASA → YOK-R-MAIN → 2 switches → server) must first learn the MAC addresses of its neighbours (ARP), and the browser gives up before that is done. **Just click `Go` again**: the second time the Yokneam page opens (tested). If it still times out:
> 1. Click **Simulation** (bottom right, next to Realtime).
> 2. In the browser click **Go** again.
> 3. In the Simulation Panel click **Play** ▶ and wait 20–40 seconds: the page loads, and you can watch the envelopes go ISP → ASA → YOK-R-MAIN → YOK-SRV and back. Great to show the examiner!
> 4. Click **Realtime** to go back to normal.
>
> Proof that it is NAT: on `YOK-ASA` type `show xlate` → `NAT from inside:192.168.13.1/32 to outside:200.0.0.10/32`, and `show access-list` → the `eq www` line has `hitcnt` above 0.

![Static NAT test](images/35-internet-browse-static-nat.png)

### I2. SSH + RADIUS test

From **TLV-PC1** (Management VLAN) → Command Prompt:

```
ssh -l netadmin 192.168.100.254
Password: spacexAAA1          (the user is checked by TLV-SRV over RADIUS)
TLV-R-MAIN> enable
Password: spacexEN1
TLV-R-MAIN# show standby brief
```

![SSH](images/34-pc-ssh-radius.png)

From **TLV-PC4** (Sales) the same command gives `% Connection refused by remote host` ✔: that is `access-class 10`, SSH is accepted only from the Management VLAN.
From **TLV-PC7** (Customer Service) it gives `% Connection timed out; remote host not responding` ✔: here the Customer Service ACL drops the packets even before they reach the router.

### I3. Show commands to prove each feature

| Feature | Device | Command |
|---|---|---|
| VLANs / VTP | any switch | `show vlan brief`, `show vtp status` |
| Trunks | DIST1 | `show interfaces trunk` |
| STP root | DIST1 (TLV/MR), MLS (YOK) | `show spanning-tree vlan 120` → "This bridge is the root" |
| Port security | access switch | `show port-security` |
| DHCP snooping | access switch | `show ip dhcp snooping binding` |
| HSRP | MAIN / BKP | `show standby brief` |
| OSPF | TLV-R-MAIN | `show ip ospf neighbor`, `show ip route` |
| EIGRP | YOK-R-MAIN | `show ip eigrp neighbors`, `show ip route` |
| BGP | ISP / EDGE | `show ip bgp summary`, `show ip bgp` |
| PAT | MR-R-MAIN | `show ip nat translations` (right after a ping to 8.8.8.8) |
| ASA | YOK-ASA | `show nat`, `show xlate`, `show route`, `show access-list` |
| NTP | any MAIN / BKP | `show ntp status` → "Clock is synchronized, stratum 2, reference is" the branch server: `192.168.160.1` (TLV), `192.168.13.1` (YOK), `192.168.210.1` (MR) (takes a few minutes) |
| ACL | MAIN | `show access-lists` (the counters grow when traffic is blocked) |

**HSRP failover demo:** on `TLV-R-MAIN` type `configure terminal` → `interface g0/0` → `shutdown`.
On `TLV-R-BKP` `show standby brief` now says **Active**, and TLV-PC1 can still ping `192.168.160.1`.
Then `no shutdown` on MAIN, and MAIN becomes Active again (preempt).

### 📷 Every test in the tested build

These screenshots were taken on the network built **only with the commands of this guide**. Your screens should look the same (the PC addresses can differ by a few numbers, because DHCP gives the next free address).

**Test 1: TLV-PC4 `ping 192.168.160.1` → replies**

![Test 1: TLV-PC4 `ping 192.168.160.1` → replies](images/tests/t01-TLV-PC4.png)

**Test 2: TLV-PC1 `ping 192.168.13.1` → replies (Tel Aviv → Yokneam)**

![Test 2: TLV-PC1 `ping 192.168.13.1` → replies (Tel Aviv → Yokneam)](images/tests/t02-TLV-PC1.png)

**Test 3: TLV-PC2 `ping 192.168.210.1` → replies (Tel Aviv → Mitzpe Ramon)**

![Test 3: TLV-PC2 `ping 192.168.210.1` → replies (Tel Aviv → Mitzpe Ramon)](images/tests/t03-TLV-PC2.png)

**Test 4: MR-PC1 `ping 192.168.13.1` → replies**

![Test 4: MR-PC1 `ping 192.168.13.1` → replies](images/tests/t04-MR-PC1.png)

**Test 5: TLV-PC5 `ping 8.8.8.8` → replies (internet)**

![Test 5: TLV-PC5 `ping 8.8.8.8` → replies (internet)](images/tests/t05-TLV-PC5.png)

**Test 6: MR-PC4 `ping 8.8.8.8` → replies (PAT)**

![Test 6: MR-PC4 `ping 8.8.8.8` → replies (PAT)](images/tests/t06-MR-PC4.png)

**Test 6, on MR-R-MAIN: `show ip nat translations` → the PC's address is translated**

![Test 6, on MR-R-MAIN: `show ip nat translations` → the PC's address is translated](images/tests/t06b-MR-R-MAIN.png)

**Test 7: YOK-PC1 `ping 8.8.8.8` → replies (through the ASA)**

![Test 7: YOK-PC1 `ping 8.8.8.8` → replies (through the ASA)](images/tests/t07-YOK-PC1.png)

**Test 7, on YOK-ASA: `show nat` → `translate_hits` grew**

![Test 7, on YOK-ASA: `show nat` → `translate_hits` grew](images/tests/t07b-YOK-ASA.png)

**Test 8: TLV-PC8 `ping www.starlink.com` → replies from 8.8.8.8 (DNS)**

![Test 8: TLV-PC8 `ping www.starlink.com` → replies from 8.8.8.8 (DNS)](images/tests/t08-TLV-PC8.png)

**Test 9: TLV-PC7 `ping 192.168.100.11` → Destination host unreachable (ACL)**

![Test 9: TLV-PC7 `ping 192.168.100.11` → Destination host unreachable (ACL)](images/tests/t09-TLV-PC7.png)

**Test 10: YOK-PC7 `ping 192.168.10.11` → unreachable (ACL)**

![Test 10: YOK-PC7 `ping 192.168.10.11` → unreachable (ACL)](images/tests/t10-YOK-PC7.png)

**Test 11: MR-PC7 `ping 192.168.180.11` → unreachable (ACL)**

![Test 11: MR-PC7 `ping 192.168.180.11` → unreachable (ACL)](images/tests/t11-MR-PC7.png)

**Test 12, first click on Go: `Request Timeout` (the devices are still learning MAC addresses): click Go again**

![Test 12, first click on Go: `Request Timeout` (the devices are still learning MAC addresses): click Go again](images/tests/t12a-first-try-timeout.png)

**Test 12: INTERNET-SRV → Web Browser → `http://200.0.0.10` → Go a second time → the Yokneam web page (static NAT)**

![Test 12: INTERNET-SRV → Web Browser → `http://200.0.0.10` → Go a second time → the Yokneam web page (static NAT)](images/tests/t12-INTERNET-SRV.png)

**Test 12 the other way: the page loading in Simulation mode with Play**

![Test 12 the other way: the page loading in Simulation mode with Play](images/tests/t12b-simulation-panel.png)

**SSH test: TLV-PC1 `ssh -l netadmin 192.168.100.254` → logged in by RADIUS → `show standby brief`**

![SSH test: TLV-PC1 `ssh -l netadmin 192.168.100.254` → logged in by RADIUS → `show standby brief`](images/tests/t13-TLV-PC1.png)

**SSH test: TLV-PC7 → `Connection timed out` (Customer Service ACL)**

![SSH test: TLV-PC7 → `Connection timed out` (Customer Service ACL)](images/tests/t14-TLV-PC7.png)

**SSH test: TLV-PC4 → `Connection refused by remote host` (access-class 10)**

![SSH test: TLV-PC4 → `Connection refused by remote host` (access-class 10)](images/tests/t15-TLV-PC4.png)

---

## 10. Exam missions: practise what the examiner will ask

The network works, but **that's only half of the exam**. The examiner will:

1. ask you to **explain** a feature and **show** it in your project;
2. ask **"what happens if…"** and want you to show it live;
3. ask you to **add** something (a PC, a department, a rule…);
4. **break** something while you are not looking and ask you to **find and fix** it.

This section has a mission for each one. **Before every mission: `Ctrl + S`, then do `File` → `Save As` → `SpaceX-Amir-practice.pkt`**, so your real file stays clean.
After the missions, close the practice file **without saving** and open `SpaceX-Amir.pkt` again.

> **How to answer every question (4 parts, under one minute):**
> 1. **What it is** (one sentence) → 2. **Why** (which problem it solves) → 3. **Where** in my project (device + interface) → 4. **Show it** (type the `show` command, point at the line).
> More about the exam: [docs/exam-guide.md](../../docs/exam-guide.md).

### 10.1 Explain it and show it (30 questions)

Try to answer out loud first, **then** open the answer.

<details><summary><b>Q1. What is a VLAN and why did you use VLANs?</b></summary>

**What:** a VLAN splits one physical switch network into separate logical networks. **Why:** each department is its own broadcast domain, which means less broadcast traffic and more security (departments talk only through the router, where we can filter them with ACLs).
**Where:** Tel Aviv VLANs 100/120/140/160, Yokneam 10/11/12/13, Mitzpe Ramon 180/190/200/210.
**Show:** on `TLV-SW-DIST1`: `show vlan brief` → point at `120 STARLINK-SALES`.
</details>

<details><summary><b>Q2. What is a trunk? What is 802.1Q?</b></summary>

A trunk is a link that carries **many VLANs** over one cable. 802.1Q is the standard that adds a 4-byte **tag** with the VLAN number to every frame so the other side knows which VLAN it belongs to. (The native VLAN, VLAN 1 here, is sent without a tag.)
**Show:** `TLV-SW-DIST1`: `show interfaces trunk` → Fa0/1–4, Fa0/24, Gig0/1 trunking, `802.1q`.
</details>

<details><summary><b>Q3. What is VTP? Which switch is the server? What happens if you create a VLAN on a client?</b></summary>

VTP copies the VLAN list from the **server** to all **clients** in the same domain (same domain name and password). DIST1 is the server in every branch. On a client you **can't** create a VLAN: you get `VTP VLAN configuration not allowed when device is in CLIENT mode`.
**Show:** `TLV-SW-SALES`: `show vtp status` → `VTP Operating Mode : Client`, `VTP Domain Name : TLV`.
</details>

<details><summary><b>Q4. What is STP and why do you need it here?</b></summary>

Every department switch has **two** uplinks (DIST1 and DIST2). Two paths make a **loop**, and in a loop broadcasts circle forever (broadcast storm). STP blocks one uplink and opens it automatically if the other one breaks. We use **Rapid PVST+**: one tree per VLAN, converges in about a second.
**Show:** `TLV-SW-SALES`: `show spanning-tree vlan 120` → one uplink `Root FWD`, the other `Altn BLK`.
</details>

<details><summary><b>Q5. Which switch is the root bridge, and why did you choose it?</b></summary>

The root is the switch with the **lowest bridge ID** (priority + MAC). We set it ourselves with `spanning-tree vlan … root primary` (priority 24576) on **DIST1**, which is connected to **R-MAIN** (the active gateway), so traffic flows the shortest way. DIST2 is `root secondary` (28672), the backup root. In Yokneam the root is the 3560 **YOK-MLS-CORE**.
**Show:** `TLV-SW-DIST1`: `show spanning-tree vlan 120` → `This bridge is the root`.
</details>

<details><summary><b>Q6. What are PortFast and BPDU Guard?</b></summary>

**PortFast:** a PC port goes to forwarding at once instead of waiting through the STP states, so the PC gets DHCP fast. **BPDU Guard:** if a BPDU (an STP message, which means a **switch**) arrives on a PortFast port, the port goes **err-disabled**, so nobody can plug a switch into a PC port and create a loop or attack STP.
**Show:** `TLV-SW-SALES`: `show running-config interface fa0/1` → `spanning-tree portfast`, `spanning-tree bpduguard enable`.
</details>

<details><summary><b>Q7. What is port security? What do max 2 / sticky / shutdown mean?</b></summary>

Port security limits **which MAC addresses** may use a port. `maximum 2` = at most 2 devices. `sticky` = the switch learns the MAC addresses by itself and writes them into the running-config. `violation shutdown` = a third (foreign) MAC address shuts the port down (err-disabled).
**Show:** `TLV-SW-SALES`: `show port-security` and `show port-security address` (the learned MAC of TLV-PC4).
</details>

<details><summary><b>Q8. How does a PC get its IP address? (DHCP, DORA)</b></summary>

**D**iscover (PC broadcasts "is there a DHCP server?") → **O**ffer (server offers an address) → **R**equest (PC asks for it) → **A**ck (server confirms). Here the server is in another VLAN, so the router relays it (Q9).
**Show:** TLV-PC4 → Command Prompt → `ipconfig /all` → address `192.168.120.x`, gateway `192.168.120.254`, DNS `192.168.160.1`.
</details>

<details><summary><b>Q9. What is <code>ip helper-address</code>? Why is it needed?</b></summary>

Routers **don't forward broadcasts**, and the DHCP Discover is a broadcast. `ip helper-address 192.168.160.1` on the router's VLAN sub-interface turns the broadcast into a **unicast** to the server. The router writes its own address (e.g. `192.168.120.252`) in the request, and the server uses it to choose the right **pool** (the one whose gateway is in 192.168.120.0/24).
**Show:** `TLV-R-MAIN`: `show running-config | section 0.120`.
</details>

<details><summary><b>Q10. What is DHCP snooping and what attack does it stop?</b></summary>

It stops a **rogue DHCP server** (a fake server that gives the attacker's address as gateway → man-in-the-middle) and **DHCP starvation**. Only **trusted** ports (the uplinks towards the real server) may send DHCP Offers/Acks; untrusted ports (PCs) may only send requests. The switch also builds a **binding table** (MAC ↔ IP ↔ port).
**Show:** `TLV-SW-SALES`: `show ip dhcp snooping` (trusted ports = Gig0/1, Gig0/2) and `show ip dhcp snooping binding`.
</details>

<details><summary><b>Q11. What is router-on-a-stick?</b></summary>

One physical router port (`gi0/0`) is split into **sub-interfaces**, one per VLAN (`gi0/0.100`, `.120`, `.140`, `.160`). Each one has `encapsulation dot1Q <vlan>` and is the gateway of that VLAN. This is how traffic moves **between VLANs** (inter-VLAN routing).
**Show:** `TLV-R-MAIN`: `show ip interface brief` → the 4 sub-interfaces `up up`.
</details>

<details><summary><b>Q12. What is HSRP? Who is active, and why?</b></summary>

HSRP makes two routers share **one virtual gateway** (`.254`). The PCs use `.254`; if MAIN dies, BKP takes over the same address and the PCs don't notice. **MAIN is Active** because it has priority **110** (BKP has the default 100). `preempt` = when MAIN comes back it takes the Active role back. Hellos every 3 s, hold time 10 s.
**Show:** `TLV-R-MAIN`: `show standby brief` → `Active`, `local`, Virtual IP `192.168.120.254`. Live demo: [10.2 demo 1](#102-what-happens-if-live-demos).
</details>

<details><summary><b>Q13. Why does a switch have an IP address (SVI) if it's a layer-2 device?</b></summary>

The IP isn't used for switching. It's only so the **admin can manage** the switch remotely (SSH). It's on `interface vlan 100` (the MANAGEMENT VLAN), and `ip default-gateway 192.168.100.254` lets admins in other networks reach it.
**Show:** `TLV-SW-SALES`: `show ip interface brief` → `Vlan100 192.168.100.244 up`.
</details>

<details><summary><b>Q14. SSH vs Telnet. What does SSH need?</b></summary>

Telnet sends everything, **including passwords, in clear text**. SSH encrypts. SSH needs: a hostname, `ip domain-name`, **RSA keys** (`crypto key generate rsa`), a user, and `transport input ssh` on the VTY lines.
**Show:** `TLV-R-MAIN`: `show ip ssh` → `SSH Enabled - version 2.0`.
</details>

<details><summary><b>Q15. What is AAA? RADIUS vs TACACS+?</b></summary>

**A**uthentication (who are you?), **A**uthorization (what may you do?), **A**ccounting (what did you do?). Admin users are kept **centrally** on the server (one place to add/remove an admin). **RADIUS**: UDP, encrypts only the password, open standard (used here). **TACACS+**: TCP, encrypts the whole packet, Cisco, separates the three A's.
**Where:** `aaa new-model`, `radius-server host 192.168.160.1 key spacexRAD`, `aaa authentication login default group radius local` → RADIUS first, local user if the server doesn't answer.
**Show:** SSH from TLV-PC1 with `netadmin` (a user that exists **only** on the server).
</details>

<details><summary><b>Q16. How did you make sure only the IT people can manage the routers?</b></summary>

`access-list 10 permit 192.168.100.0 0.0.0.255` + `access-class 10 in` on `line vty 0 4`: SSH is accepted **only** from the MANAGEMENT VLAN. Plus `transport input ssh`.
**Show:** SSH from TLV-PC1 works; from TLV-PC4 (Sales) → `% Connection refused by remote host` (that is `access-class 10`). From TLV-PC7 (Customer Service) → `% Connection timed out` (the Customer Service ACL drops it even earlier).
</details>

<details><summary><b>Q17. Standard ACL vs extended ACL? Where do you put each?</b></summary>

**Standard** (1–99): checks **only the source** address → put it **close to the destination** (example: ACL 10 on the VTY lines). **Extended** (100–199 or named): source, destination, protocol, port → put it **close to the source** (example: `BLOCK-140-TO-MGMT` **in** on `gi0/0.140`, so blocked traffic is dropped as soon as it enters the router). Every ACL ends with an invisible `deny any`, which is why we wrote `permit ip any any`.
**Show:** `TLV-R-MAIN`: `show access-lists` → the counters `(n match(es))` grow after TLV-PC7 pings the MANAGEMENT VLAN.
</details>

<details><summary><b>Q18. What is OSPF? What are areas? What is the router-id?</b></summary>

OSPF is a **link-state** routing protocol: every router learns the full map of the area and calculates the shortest path (Dijkstra, cost = bandwidth). **Areas** limit the map size; area 0 is the backbone. Tel Aviv = area 0, Mitzpe Ramon = area 1. The **router-id** (`1.1.1.1`) is the router's name in OSPF.
**Show:** `TLV-R-MAIN`: `show ip ospf neighbor` → 1.1.1.2 (BKP) and 1.1.1.3 (EDGE) `FULL`.
</details>

<details><summary><b>Q19. What are the <code>O E2</code> routes in your routing table?</b></summary>

**External** OSPF routes: routes that came from **another protocol** (here BGP, redistributed on the EDGE with `redistribute bgp 100 subnets`). E2 = the cost stays the same inside the area (default for redistributed routes); E1 would add the internal cost. `O*E2 0.0.0.0/0` is the default route from `default-information originate`.
**Show:** `TLV-R-MAIN`: `show ip route` → `O E2 192.168.10.0/24 …`.
</details>

<details><summary><b>Q20. What is EIGRP? What are <code>D EX</code> routes? Why does EIGRP need a metric for redistribution?</b></summary>

EIGRP is Cisco's **advanced distance-vector** protocol (DUAL algorithm, keeps a backup route = feasible successor). Yokneam uses AS 20 (must match on all routers). `D EX` = external EIGRP routes (from BGP). EIGRP's metric uses bandwidth, delay, reliability, load and MTU, and a route from BGP has none, so we give one: `redistribute bgp 200 metric 1544 2000 255 1 1500`.
**Show:** `YOK-R-MAIN`: `show ip eigrp neighbors`, `show ip route` → `D EX`.
</details>

<details><summary><b>Q21. What is BGP? What is an AS? Why BGP and not OSPF to the ISP?</b></summary>

BGP is the routing protocol **between organizations** (autonomous systems). An **AS** is a network under one administration with its own number: TLV 100, YOK 200, MR 300, ISP 400. Neighbors in different AS = **eBGP**. We don't run OSPF with the ISP because we don't want to share our internal map, and BGP lets us **choose exactly what to advertise** (`network … mask …`: only our branch networks).
**Show:** `ISP`: `show ip bgp summary` → 3 neighbors, 4 prefixes each; `show ip bgp`.
</details>

<details><summary><b>Q22. How does Tel Aviv learn the Yokneam networks? Describe the whole path.</b></summary>

YOK-R-MAIN/BKP → (EIGRP) → YOK-R-EDGE → `network … mask` in BGP → (eBGP) → ISP → (eBGP) → TLV-R-EDGE → `redistribute bgp 100 subnets` into OSPF → TLV-R-MAIN sees `O E2 192.168.10.0/24`.
**Show:** on TLV-PC1 → Command Prompt → `tracert 192.168.13.1` → `192.168.100.252` (TLV-R-MAIN) → `200.1.0.2` (TLV-R-EDGE) → `200.3.0.2` (ISP) → `200.4.0.1` (YOK-R-EDGE) → YOK-R-MAIN → `192.168.13.1`.
</details>

<details><summary><b>Q23. What is NAT? Static vs dynamic vs PAT? Where is each in your project?</b></summary>

NAT changes private addresses (192.168.x.x, not routable on the internet) into public ones. **Static**: one private ↔ one public, always (YOK-SRV `192.168.13.1` ↔ `200.0.0.10` on the ASA, so the internet can reach it). **Dynamic**: from a pool of public addresses. **PAT (overload)**: many private → **one** public address, told apart by **port numbers** (on the ASA for Yokneam, on MR-R-MAIN/BKP for Mitzpe Ramon).
Inside local / inside global: the private address / the address the internet sees.
**Show:** `MR-R-MAIN`: `show ip nat translations` right after `ping 8.8.8.8` from MR-PC4; `YOK-ASA`: `show xlate`.
</details>

<details><summary><b>Q24. What is an ASA? What are security levels?</b></summary>

A **firewall**. Every interface has a `nameif` and a **security level** (0–100). Traffic from a **higher** to a **lower** level is allowed (inside 100 → outside 0); from lower to higher it's **blocked** unless an ACL allows it (`OUTSIDE-IN` allows only HTTP to the server and ping replies). The ASA is **stateful**: with `inspect icmp/http/dns` it remembers sessions and lets the answers back.
**Show:** `YOK-ASA`: `show nameif`, `show access-list`, `show nat`.
</details>

<details><summary><b>Q25. Why did you use Serial cables? What are DCE and DTE? Why <code>clock rate</code>?</b></summary>

Serial links simulate WAN lines between sites. One end is **DCE** (provider equipment, gives the clock = speed) and one end is **DTE**. `clock rate 2000000` is needed **on the DCE end**. In this build the first device clicked (EDGE / ISP) is the DCE.
**Show:** `TLV-R-EDGE`: `show controllers s0/0/0` → `DCE V.35, clock rate 2000000`.
</details>

<details><summary><b>Q26. Straight-through vs cross-over cable?</b></summary>

Straight-through connects **different** kinds of devices (PC↔switch, router↔switch). Cross-over connects the **same** kind (switch↔switch, router↔router, PC↔PC) because send and receive must be swapped. (Modern devices have Auto-MDIX, but the exam wants the classic rule.)
</details>

<details><summary><b>Q27. What is NTP and why do you need it? What is a stratum?</b></summary>

NTP synchronizes the clocks of all devices, so **log times are correct** (and certificates work). Stratum = distance from the reference clock: the server is stratum 1 here, the routers become stratum 2. We use NTP **authentication** (key 1) so nobody can give us a fake time.
**Show:** `TLV-R-MAIN`: `show ntp status` → `Clock is synchronized, stratum 2, reference is 192.168.160.1` (wait a few minutes after building).
</details>

<details><summary><b>Q28. What is Syslog? What are the severity levels?</b></summary>

All devices send their messages to one server, so the admin sees everything in one place. Levels 0–7: 0 emergency, 1 alert, 2 critical, 3 error, 4 warning, 5 notification, 6 informational, 7 debugging.
**Show:** TLV-SRV → Services → SYSLOG: the messages of TLV-R-MAIN (shut/no shut an unused sub-interface to create one).
</details>

<details><summary><b>Q29. What does DNS do? Show it.</b></summary>

Translates a **name** into an IP address (A record). **Show:** TLV-PC1 → `nslookup www.starlink.com` → `8.8.8.8`; Web Browser → `http://www.spacex.com`.
</details>

<details><summary><b>Q30. What is the "Gateway of last resort"?</b></summary>

The default route `0.0.0.0/0`: where a router sends packets for networks it doesn't know (the internet). On TLV-R-EDGE it's a static route to the ISP, and `default-information originate` gives it to MAIN/BKP by OSPF. In Yokneam YOK-R-MAIN has a static default to the ASA (`10.10.10.1`) and `redistribute static` gives it to the other Yokneam routers.
**Show:** `TLV-R-MAIN`: `show ip route` → `Gateway of last resort is 200.1.0.2`.
</details>

### 10.2 What happens if… (live demos)

Do every demo on the **practice file**. Each one: what to do, what you will see, and how to put it back.

#### Demo 1: the main router dies (HSRP)

1. Open `TLV-PC1` → Desktop → Command Prompt → type `ping -t 192.168.160.1` (`-t` = ping forever).
2. Open `TLV-R-MAIN` → CLI → log in → type:
   ```
   enable
   configure terminal
   interface gi0/0
    shutdown
   ```
3. **You see:** on the PC a few `Request timed out` (about 10 s, the HSRP hold time), then the replies **come back**. On `TLV-R-BKP`: `show standby brief` → **`Active`** on all 4 groups.
4. **Why:** BKP stopped hearing MAIN's hellos and took over the virtual address `.254`. The PCs didn't change anything.
5. **Put it back:** on TLV-R-MAIN `no shutdown`. After a few seconds MAIN is Active again (because of `preempt`). On the PC press `Ctrl + C` to stop the ping.

<details><summary>📷 Screenshots of this demo, from the tested build</summary>

**1. TLV-PC1 runs ping -t 192.168.160.1**

![1. TLV-PC1 runs ping -t 192.168.160.1](images/demos/d1-1-ping-running.png)

**2. TLV-R-MAIN: interface g0/0 shutdown**

![2. TLV-R-MAIN: interface g0/0 shutdown](images/demos/d1-2-main-shutdown.png)

**3. The PC loses a few pings, then the replies come back (BKP took over)**

![3. The PC loses a few pings, then the replies come back (BKP took over)](images/demos/d1-3-pc-timeouts-then-replies.png)

**4. TLV-R-BKP: show standby brief → Active**

![4. TLV-R-BKP: show standby brief → Active](images/demos/d1-4-bkp-active.png)

**5. TLV-R-MAIN: no shutdown → it takes Active back (preempt)**

![5. TLV-R-MAIN: no shutdown → it takes Active back (preempt)](images/demos/d1-5-main-back.png)

**6. Ctrl+C on the PC: only 4 of 112 pings were lost**

![6. Ctrl+C on the PC: only 4 of 112 pings were lost](images/demos/d1-6-ping-stopped.png)

</details>

#### Demo 2: an uplink cable is cut (STP)

1. On `TLV-SW-SALES`: `show spanning-tree vlan 120` → write down which uplink is `Root FWD` and which is `Altn BLK`.
2. On `TLV-PC4`: `ping -t 192.168.160.1`.
3. On `TLV-SW-DIST1`: `configure terminal` → `interface fa0/2` → `shutdown` (this is the cable to SALES).
4. **You see:** at most one or two lost pings. On TLV-SW-SALES `show spanning-tree vlan 120` → the uplink that was `BLK` is now **`Root FWD`**.
5. **Why:** Rapid STP opened the backup path because the main path disappeared.
6. **Put it back:** on DIST1 `no shutdown`.

<details><summary>📷 Screenshots of this demo, from the tested build</summary>

**1. TLV-SW-SALES before: Gi0/2 is Altn BLK**

![1. TLV-SW-SALES before: Gi0/2 is Altn BLK](images/demos/d2-1-sales-stp-before.png)

**2. TLV-SW-DIST1: the link to Sales is shut down**

![2. TLV-SW-DIST1: the link to Sales is shut down](images/demos/d2-2-dist1-shutdown.png)

**3. TLV-SW-SALES after: Gi0/2 is now Root FWD**

![3. TLV-SW-SALES after: Gi0/2 is now Root FWD](images/demos/d2-3-sales-stp-after.png)

**4. TLV-PC4 still pings (0% loss)**

![4. TLV-PC4 still pings (0% loss)](images/demos/d2-4-pc4-ping.png)

**5. TLV-SW-DIST1: no shutdown**

![5. TLV-SW-DIST1: no shutdown](images/demos/d2-5-dist1-restored.png)

</details>

#### Demo 3: a foreign laptop is plugged in (port security)

1. On `TLV-PC1` → **Config** tab → **FastEthernet0** → write down the **MAC Address**.
2. On `TLV-SW-MGMT`:
   ```
   configure terminal
   interface fa0/1
    switchport port-security maximum 1
   ```
   (for the demo we allow only one device, PC1, which is already learned)
3. On `TLV-PC1` → Config → FastEthernet0 → change the MAC Address to `0000.1111.2222` (this is now a "different computer") → Desktop → Command Prompt → `ping 192.168.100.254`.
4. **You see:** the ping fails and the link dot of PC1 turns **red**. On TLV-SW-MGMT: `show port-security interface fa0/1` → `Port Status : Secure-shutdown`, `Security Violation Count : 1`.
5. **Put it back:** set the PC's MAC address back to the one you wrote down. On the switch:
   ```
   interface fa0/1
    switchport port-security maximum 2
    shutdown
    no shutdown
   ```
   An err-disabled port **only comes back with `shutdown` + `no shutdown`**.

<details><summary>📷 Screenshots of this demo, from the tested build</summary>

**1. TLV-PC1 → Config → FastEthernet0: the real MAC address**

![1. TLV-PC1 → Config → FastEthernet0: the real MAC address](images/demos/d3-1-pc1-mac.png)

**2. TLV-SW-MGMT: maximum 1 → Port Status Secure-up, the PC's MAC is learned**

![2. TLV-SW-MGMT: maximum 1 → Port Status Secure-up, the PC's MAC is learned](images/demos/d3-2-max1.png)

**3. TLV-PC1: MAC changed to 0000.1111.2222 (a "different computer")**

![3. TLV-PC1: MAC changed to 0000.1111.2222 (a "different computer")](images/demos/d3-3-pc1-new-mac.png)

**4. The ping fails**

![4. The ping fails](images/demos/d3-4-pc1-ping-fails.png)

**5. The switch: PSECURE_VIOLATION, the port is err-disabled → Secure-shutdown, Violation Count 1**

![5. The switch: PSECURE_VIOLATION, the port is err-disabled → Secure-shutdown, Violation Count 1](images/demos/d3-5-secure-shutdown.png)

**6. Put it back: MAC restored, maximum 2, shutdown + no shutdown → Secure-up**

![6. Put it back: MAC restored, maximum 2, shutdown + no shutdown → Secure-up](images/demos/d3-7-restored.png)

**7. TLV-PC1 pings again**

![7. TLV-PC1 pings again](images/demos/d3-8-pc1-ping-works.png)

</details>

#### Demo 4: a fake DHCP server (DHCP snooping)

1. Place a new **Server** next to TLV-SW-SALES, name it `ROGUE`. Cable: **Copper Straight-Through** `ROGUE FastEthernet0` → `TLV-SW-SALES FastEthernet0/4`. (If you already used Fa0/4 for Mission 1, take any free port, for example Fa0/6, and use that number below.)
2. On `TLV-SW-SALES` open the port (it was shut as unused):
   ```
   configure terminal
   interface fa0/4
    switchport mode access
    switchport access vlan 120
    no shutdown
   ```
3. `ROGUE` → Desktop → IP Configuration → Static `192.168.120.200` / `255.255.255.0`. Services → DHCP → **On** → edit `serverPool`: Default Gateway `192.168.120.200`, Start IP `192.168.120.150` → **Save**.
4. On `TLV-PC4` → IP Configuration → click **Static**, then **DHCP** again.
5. **You see:** PC4 still gets gateway **`192.168.120.254`** (from the real server), never `.200`. On the switch: `show ip dhcp snooping` → Fa0/4 is **not** trusted.
6. **Why:** the rogue server's Offers arrive on an **untrusted** port, so the switch drops them.
7. **Put it back:** delete `ROGUE` (select → `Delete`), and on the switch `interface fa0/4` → `shutdown`.

<details><summary>📷 Screenshots of this demo, from the tested build</summary>

**1. A Server placed under TLV-SW-SALES**

![1. A Server placed under TLV-SW-SALES](images/demos/d4-1-rogue-placed.png)

**2. Config → Display Name ROGUE**

![2. Config → Display Name ROGUE](images/demos/d4-2-rename.png)

**3. Cabled to TLV-SW-SALES Fa0/4**

![3. Cabled to TLV-SW-SALES Fa0/4](images/demos/d4-3-rogue-cabled.png)

**4. TLV-SW-SALES: Fa0/4 opened in VLAN 120**

![4. TLV-SW-SALES: Fa0/4 opened in VLAN 120](images/demos/d4-4-sales-fa04.png)

**5. ROGUE: static IP 192.168.120.200**

![5. ROGUE: static IP 192.168.120.200](images/demos/d4-5-rogue-ip.png)

**6. ROGUE → Services → DHCP On, gateway .200, start .150 → Save**

![6. ROGUE → Services → DHCP On, gateway .200, start .150 → Save](images/demos/d4-6-rogue-dhcp-on.png)

**7. TLV-PC4 renews: still the real server's address (gateway 192.168.120.254), never .150/.200**

![7. TLV-PC4 renews: still the real server's address (gateway 192.168.120.254), never .150/.200](images/demos/d4-7-pc4-dhcp.png)

**8. TLV-SW-SALES: show ip dhcp snooping → Fa0/4 is not trusted, only the uplinks Gi0/1–2 are**

![8. TLV-SW-SALES: show ip dhcp snooping → Fa0/4 is not trusted, only the uplinks Gi0/1–2 are](images/demos/d4-8-snooping.png)

</details>

#### Demo 5: the RADIUS server is down (AAA fallback)

1. `TLV-SRV` → Services → **AAA** → **Off**.
2. `TLV-PC1` → Command Prompt → `ssh -l netadmin 192.168.100.254` → password `spacexAAA1` → **fails** (`netadmin` exists only on the server).
3. Now `ssh -l admin 192.168.100.254` → password `spacexADM1` → **works**. Be patient: it takes 15–30 seconds, because the router first waits for the RADIUS server to answer, and only then tries its local users.
4. **Why:** `aaa authentication login default group radius local`: if RADIUS doesn't answer, the router uses its **local** user. That's why we always keep a local admin.
5. **Put it back:** AAA → **On**.

<details><summary>📷 Screenshots of this demo, from the tested build</summary>

**1. TLV-SRV → Services → AAA → Off**

![1. TLV-SRV → Services → AAA → Off](images/demos/d5-1-aaa-off.png)

**2. ssh -l netadmin → % Login invalid**

![2. ssh -l netadmin → % Login invalid](images/demos/d5-2-netadmin-fails.png)

**3. ssh -l admin → works (local user); show users**

![3. ssh -l admin → works (local user); show users](images/demos/d5-3-local-admin-works.png)

</details>

#### Demo 6: a branch loses its internet line (BGP)

1. On `TLV-R-EDGE`: `configure terminal` → `interface s0/1/0` → `shutdown`.
2. **You see:** on `ISP` the message `%BGP-5-ADJCHANGE: neighbor 200.3.0.1 Down Interface flap` (Packet Tracer may still list the neighbor in `show ip bgp summary` for a while: the message is the proof). From TLV-PC1: `ping 192.168.160.1` **works** (inside the branch), `ping 192.168.13.1` and `ping 8.8.8.8` **fail**.
3. On TLV-R-MAIN `show ip route`: the `O E2` routes to the other branches are gone.
4. **Put it back:** `no shutdown`. BGP needs up to a minute to come back; check with `show ip bgp summary`.
5. **If the internet doesn't come back:** after the flap Packet Tracer sometimes forgets the default route on `TLV-R-MAIN` (`show ip route | include 0.0.0.0` shows nothing, and `ping 8.8.8.8` gives `Destination host unreachable`). Fix: on `TLV-R-MAIN` (and `TLV-R-BKP` if it has the same problem) type `clear ip ospf process` → `yes`, wait 30 seconds, and `O*E2 0.0.0.0/0` is back.

<details><summary>📷 Screenshots of this demo, from the tested build</summary>

**1. TLV-R-EDGE: interface s0/1/0 shutdown**

![1. TLV-R-EDGE: interface s0/1/0 shutdown](images/demos/d6-1-edge-shutdown.png)

**2. ISP: %BGP-5-ADJCHANGE neighbor 200.3.0.1 Down**

![2. ISP: %BGP-5-ADJCHANGE neighbor 200.3.0.1 Down](images/demos/d6-2-isp-bgp-down.png)

**3. TLV-PC1: its own branch works, other branches and the internet fail**

![3. TLV-PC1: its own branch works, other branches and the internet fail](images/demos/d6-3-pc1-pings.png)

**4. TLV-R-MAIN: the O E2 routes are gone**

![4. TLV-R-MAIN: the O E2 routes are gone](images/demos/d6-4-main-routes-gone.png)

**5. no shutdown → BGP neighbor Up again**

![5. no shutdown → BGP neighbor Up again](images/demos/d6-5-isp-bgp-back.png)

**6. If the default route is missing: clear ip ospf process on TLV-R-MAIN → O*E2 0.0.0.0/0 is back**

![6. If the default route is missing: clear ip ospf process on TLV-R-MAIN → O*E2 0.0.0.0/0 is back](images/demos/d6-6-main-clear-ospf.png)

</details>

#### Demo 7: prove the ACL is working

1. On `TLV-R-MAIN`: `show access-lists` → write down the matches of the `deny` line.
2. From `TLV-PC7` (Customer Service): `ping 192.168.100.11` → `Destination host unreachable`.
3. `show access-lists` again → the number of **matches grew**. That's the proof the ACL dropped the packets.

<details><summary>📷 Screenshots of this demo, from the tested build</summary>

**1. TLV-R-MAIN: show access-lists (before)**

![1. TLV-R-MAIN: show access-lists (before)](images/demos/d7-1-acl-before.png)

**2. TLV-PC7 → 192.168.100.11: blocked**

![2. TLV-PC7 → 192.168.100.11: blocked](images/demos/d7-2-pc7-blocked.png)

**3. show access-lists again: the deny line's matches grew**

![3. show access-lists again: the deny line's matches grew](images/demos/d7-3-acl-after.png)

</details>

#### Demo 8: the internet visits the Yokneam web server (static NAT)

1. `INTERNET-SRV` → Desktop → **Web Browser** → `http://200.0.0.10` → **Go** → the YOK-SRV web page. (If it says `Request Timeout`, click **Go** a second time: the first time the devices are still learning each other's MAC addresses. See Step G test 12.)
2. On `YOK-ASA`: `show xlate` → `192.168.13.1` ↔ `200.0.0.10`. `show access-list` → the `eq www` line has hits.

<details><summary>📷 Screenshots of this demo, from the tested build</summary>

**YOK-ASA: show xlate (192.168.13.1 ↔ 200.0.0.10) and show access-list**

![YOK-ASA: show xlate (192.168.13.1 ↔ 200.0.0.10) and show access-list](images/demos/d8-2-asa-xlate-acl.png)

**INTERNET-SRV → http://200.0.0.10 → the YOK-SRV page (second click on Go)**

![INTERNET-SRV → http://200.0.0.10 → the YOK-SRV page (second click on Go)](images/tests/t12-INTERNET-SRV.png)

</details>

### 10.3 Build missions (the examiner asks you to add something)

Do it yourself first, **then** check the solution.

#### Mission 1: add a new PC to STARLINK-SALES

*Task:* add `TLV-PC10` to the Sales department, on TLV-SW-SALES port Fa0/4. It must get an address by DHCP and have the same security as the other PCs.

<details><summary>Solution</summary>

1. Place a PC, name it `TLV-PC10`. Cable **Copper Straight-Through**: `TLV-PC10 FastEthernet0` → `TLV-SW-SALES FastEthernet0/4`.
2. On `TLV-SW-SALES` (the port is shut as unused, so we configure it like the other PC ports and open it):
   ```
   configure terminal
   interface fa0/4
    switchport mode access
    switchport access vlan 120
    switchport port-security
    switchport port-security maximum 2
    switchport port-security mac-address sticky
    switchport port-security violation shutdown
    spanning-tree portfast
    spanning-tree bpduguard enable
    no shutdown
   end
   write memory
   ```
3. TLV-PC10 → Desktop → IP Configuration → **DHCP** → `192.168.120.x`, gateway `192.168.120.254`.
4. Test: `ping 192.168.160.1` ✔, `ping 8.8.8.8` ✔.
</details>

<details><summary>📷 Screenshots of this mission, from the tested build</summary>

**1. End Devices → PC dragged onto the workspace**

![1. End Devices → PC dragged onto the workspace](images/demos/m1-1-pc10-placed.png)

**2. Config tab → Display Name TLV-PC10**

![2. Config tab → Display Name TLV-PC10](images/demos/m1-2-rename.png)

**3. Copper Straight-Through → click TLV-PC10 → FastEthernet0**

![3. Copper Straight-Through → click TLV-PC10 → FastEthernet0](images/demos/m1-3-cable-pc-port.png)

**4. Click TLV-SW-SALES → FastEthernet0/4**

![4. Click TLV-SW-SALES → FastEthernet0/4](images/demos/m1-4-cable-switch-port.png)

**5. The link is red: the port is still shut**

![5. The link is red: the port is still shut](images/demos/m1-5-cabled-red.png)

**6. TLV-SW-SALES: the port configuration → line protocol up**

![6. TLV-SW-SALES: the port configuration → line protocol up](images/demos/m1-6-sales-fa04-config.png)

**7. TLV-PC10: DHCP request successful, 192.168.120.x**

![7. TLV-PC10: DHCP request successful, 192.168.120.x](images/demos/m1-7-pc10-dhcp.png)

**8. TLV-PC10: ping 8.8.8.8 replies**

![8. TLV-PC10: ping 8.8.8.8 replies](images/demos/m1-9-pc10-internet.png)

</details>

#### Mission 2: add a new department (VLAN 150 STARSHIP-RND) in Tel Aviv

*Task:* create a new department "Starship R&D", VLAN 150, network `192.168.150.0/24`, with DHCP, HSRP, routing to the other branches, and one PC (`TLV-PC11` on TLV-SW-SALES Fa0/5).

<details><summary>Solution</summary>

1. **VLAN** (once, on the VTP server) `TLV-SW-DIST1`:
   ```
   configure terminal
   vlan 150
    name STARSHIP-RND
    exit
   ip dhcp snooping vlan 100,120,140,150
   end
   write memory
   ```
   Check on any client: `show vlan brief` → VLAN 150 is there (VTP brought it).
2. **Access port** on `TLV-SW-SALES`: like Mission 1 but `interface fa0/5` and `switchport access vlan 150`; also `ip dhcp snooping vlan 100,120,140,150` in global config.
3. **Gateway**, `TLV-R-MAIN`:
   ```
   configure terminal
   interface gi0/0.150
    description STARSHIP-RND
    encapsulation dot1Q 150
    ip address 192.168.150.252 255.255.255.0
    standby 150 ip 192.168.150.254
    standby 150 priority 110
    standby 150 preempt
    ip helper-address 192.168.160.1
    exit
   router ospf 1
    network 192.168.150.0 0.0.0.255 area 0
   end
   write memory
   ```
   `TLV-R-BKP`: the same with `ip address 192.168.150.253 255.255.255.0`, `standby 150 ip 192.168.150.254`, **without** `priority 110` (BKP keeps the default priority 100, so MAIN stays Active). You can also add `standby 150 preempt` like on BKP's other groups; it changes nothing while MAIN has the higher priority.
4. **To the other branches**, `TLV-R-EDGE`:
   ```
   configure terminal
   router bgp 100
    network 192.168.150.0 mask 255.255.255.0
   end
   write memory
   ```
5. **DHCP pool** on TLV-SRV → Services → DHCP: Pool Name `STARSHIP-RND`, Gateway `192.168.150.254`, DNS `192.168.160.1`, Start `192.168.150.11`, Mask `255.255.255.0`, Max users `100` → **Add**.
6. **PC** `TLV-PC11` on Fa0/5 → DHCP → `192.168.150.x`.
7. **Test:** `ping 192.168.13.1` (Yokneam) ✔, `ping 8.8.8.8` ✔. On `ISP`: `show ip bgp` → `192.168.150.0` is there. On `TLV-R-MAIN`: `show standby brief` → group 150 is **Active**.

*Tip:* the console of TLV-R-MAIN / TLV-R-BKP asks `Username:` → `admin`, `Password:` → `spacexADM1`, and then **wait about 20 seconds** before typing anything (the router first asks the RADIUS server). Anything you type while it waits is taken as a new username.
</details>

<details><summary>📷 Screenshots of this mission, from the tested build</summary>

**1. TLV-SW-DIST1 (VTP server): VLAN 150 created, DHCP snooping list extended**

![1. TLV-SW-DIST1 (VTP server): VLAN 150 created, DHCP snooping list extended](images/demos/m2-01-dist1-vlan150.png)

**2. TLV-SW-SALES: show vlan brief → VLAN 150 STARSHIP-RND arrived by VTP**

![2. TLV-SW-SALES: show vlan brief → VLAN 150 STARSHIP-RND arrived by VTP](images/demos/m2-02-sales-vlan-brief.png)

**3. TLV-SW-SALES: Fa0/5 in VLAN 150 with the same security as the other PC ports**

![3. TLV-SW-SALES: Fa0/5 in VLAN 150 with the same security as the other PC ports](images/demos/m2-03-sales-fa05.png)

**4. TLV-R-MAIN: sub-interface .150, HSRP 150 (priority 110, preempt), helper, OSPF → HSRP becomes Active**

![4. TLV-R-MAIN: sub-interface .150, HSRP 150 (priority 110, preempt), helper, OSPF → HSRP becomes Active](images/demos/m2-04-main-sub150.png)

**5. TLV-R-BKP: the same, .253, without priority 110**

![5. TLV-R-BKP: the same, .253, without priority 110](images/demos/m2-05-bkp-sub150.png)

**6. TLV-R-EDGE: network 192.168.150.0 in BGP**

![6. TLV-R-EDGE: network 192.168.150.0 in BGP](images/demos/m2-06-edge-bgp.png)

**7. TLV-SRV → DHCP: pool STARSHIP-RND added**

![7. TLV-SRV → DHCP: pool STARSHIP-RND added](images/demos/m2-07-tlv-srv-pool.png)

**8. TLV-PC11 placed, Copper Straight-Through to TLV-SW-SALES FastEthernet0/5**

![8. TLV-PC11 placed, Copper Straight-Through to TLV-SW-SALES FastEthernet0/5](images/demos/m2-08-cable-fa05.png)

**9. TLV-PC11 → DHCP: 192.168.150.x, gateway 192.168.150.254**

![9. TLV-PC11 → DHCP: 192.168.150.x, gateway 192.168.150.254](images/demos/m2-09-pc11-dhcp.png)

**10. TLV-PC11 reaches Yokneam (192.168.13.1) and the internet (8.8.8.8)**

![10. TLV-PC11 reaches Yokneam (192.168.13.1) and the internet (8.8.8.8)](images/demos/m2-10-pc11-pings.png)

**11. ISP: show ip bgp → 192.168.150.0/24 learned from Tel Aviv (path 100)**

![11. ISP: show ip bgp → 192.168.150.0/24 learned from Tel Aviv (path 100)](images/demos/m2-11-isp-bgp.png)

**12. TLV-R-MAIN: show standby brief → group 150 Active**

![12. TLV-R-MAIN: show standby brief → group 150 Active](images/demos/m2-12-main-standby.png)

</details>


#### Mission 3: a new security rule

*Task:* Starlink Sales (VLAN 120) may **not** reach Customer Service (VLAN 140). Everything else stays allowed.

<details><summary>Solution</summary>

Extended ACL, **close to the source** (in on the Sales sub-interface), on **both** MAIN and BKP (if MAIN fails, BKP must enforce it too):
```
configure terminal
ip access-list extended BLOCK-SALES-TO-CS
 deny ip 192.168.120.0 0.0.0.255 192.168.140.0 0.0.0.255
 permit ip any any
 exit
interface gi0/0.120
 ip access-group BLOCK-SALES-TO-CS in
end
write memory
```
Test: on TLV-PC7 type `ipconfig` to see its address (in the tested build `192.168.140.11`). TLV-PC4 → `ping 192.168.140.11` → **works before** the ACL and is **unreachable after** it; `ping 192.168.160.1` → still works. On TLV-R-MAIN `show access-lists BLOCK-SALES-TO-CS` → the deny line has matches.
</details>

<details><summary>📷 Screenshots of this mission, from the tested build</summary>

**1. Before: TLV-PC4 (Sales) pings TLV-PC7 (Customer Service)**

![1. Before: TLV-PC4 (Sales) pings TLV-PC7 (Customer Service)](images/demos/m3-1-pc4-to-cs-before.png)

**2. TLV-R-MAIN: the ACL, applied in on gi0/0.120**

![2. TLV-R-MAIN: the ACL, applied in on gi0/0.120](images/demos/m3-2-main-acl.png)

**3. TLV-R-BKP: the same ACL**

![3. TLV-R-BKP: the same ACL](images/demos/m3-3-bkp-acl.png)

**4. After: Sales → Customer Service is unreachable, Sales → server still works**

![4. After: Sales → Customer Service is unreachable, Sales → server still works](images/demos/m3-4-pc4-after.png)

**5. show access-lists: the deny line counted the blocked pings**

![5. show access-lists: the deny line counted the blocked pings](images/demos/m3-5-main-acl-matches.png)

</details>


#### Mission 4: a new web name

*Task:* `starbase.spacex.com` must open the Tel Aviv web site.

<details><summary>Solution</summary>

1. TLV-SRV → **Services** → **DNS** → Name `starbase.spacex.com`, Type `A Record`, Address `192.168.160.1` → **Add**.
2. (Optional, so the examiner sees your own page) **HTTP** → in the File Manager click **(edit)** next to `index.html` → replace the text, for example:
   ```
   <html><center><font size='+2' color='blue'>SpaceX Starbase</font></center><hr>Welcome to Starbase: the SpaceX Tel Aviv web site.</html>
   ```
   → **Save** → "There is already a file with the same name, overwrite?" → **Yes**.
3. Test: TLV-PC1 → Command Prompt → `nslookup starbase.spacex.com` → `192.168.160.1`. Then Web Browser → type `http://starbase.spacex.com` → click **Go** (pressing Enter is not enough). If the page stays white, click **Go** once more.
</details>

<details><summary>📷 Screenshots of this mission, from the tested build</summary>

**1. TLV-SRV → DNS: starbase.spacex.com → 192.168.160.1**

![1. TLV-SRV → DNS: starbase.spacex.com → 192.168.160.1](images/demos/m4-1-dns-record.png)

**2. HTTP → index.html edited**

![2. HTTP → index.html edited](images/demos/m4-2-index-html.png)

**3. Save → overwrite → Yes**

![3. Save → overwrite → Yes](images/demos/m4-3-overwrite-yes.png)

**4. TLV-PC1: nslookup starbase.spacex.com**

![4. TLV-PC1: nslookup starbase.spacex.com](images/demos/m4-4-nslookup.png)

**5. TLV-PC1 Web Browser: http://starbase.spacex.com shows the new page**

![5. TLV-PC1 Web Browser: http://starbase.spacex.com shows the new page](images/demos/m4-5-browser.png)

</details>


#### Mission 5: a new network administrator

*Task:* give the new admin `amir` (password `spacexAMIR1`) SSH access to the Tel Aviv routers, **without touching the routers**.

<details><summary>Solution</summary>

TLV-SRV → Services → AAA → User Setup → Username `amir`, Password `spacexAMIR1` → **Add**. Test from TLV-PC1: `ssh -l amir 192.168.100.254`. *This is exactly why we use AAA:* one change on the server, all routers know the user.
</details>

<details><summary>📷 Screenshots of this mission, from the tested build</summary>

**1. TLV-SRV → AAA → user amir added**

![1. TLV-SRV → AAA → user amir added](images/demos/m5-1-aaa-user-amir.png)

**2. TLV-PC1: ssh -l amir → works (show users)**

![2. TLV-PC1: ssh -l amir → works (show users)](images/demos/m5-2-ssh-amir.png)

</details>

#### Mission 6: change the enable password of every Tel Aviv switch

*Task:* the enable password of the 6 Tel Aviv switches (`TLV-SW-DIST1`, `TLV-SW-DIST2`, `TLV-SW-MGMT`, `TLV-SW-SALES`, `TLV-SW-CS`, `TLV-SW-SRV`) must become `spacexEN2`.

<details><summary>Solution</summary>

On **each** of the 6 switches (VTP does not copy passwords, so one by one):
```
configure terminal
enable secret spacexEN2
end
write memory
```
Show that it is encrypted: `show running-config | include enable secret` → `enable secret 5 $1$…` (the `5` means MD5-hashed: nobody can read it).
Prove it works: `disable` → `enable` → the old `spacexEN1` is refused (it asks `Password:` again) → `spacexEN2` → `#`.
</details>

<details><summary>📷 Screenshots of this mission, from the tested build</summary>

**1. TLV-SW-DIST1: new enable secret, saved, shown encrypted**

![1. TLV-SW-DIST1: new enable secret, saved, shown encrypted](images/demos/m6-1-tlv-sw-dist1.png)

**2. TLV-SW-DIST2: new enable secret, saved, shown encrypted**

![2. TLV-SW-DIST2: new enable secret, saved, shown encrypted](images/demos/m6-2-tlv-sw-dist2.png)

**3. TLV-SW-MGMT: new enable secret, saved, shown encrypted**

![3. TLV-SW-MGMT: new enable secret, saved, shown encrypted](images/demos/m6-3-tlv-sw-mgmt.png)

**4. TLV-SW-SALES: new enable secret, saved, shown encrypted**

![4. TLV-SW-SALES: new enable secret, saved, shown encrypted](images/demos/m6-4-tlv-sw-sales.png)

**5. TLV-SW-CS: new enable secret, saved, shown encrypted**

![5. TLV-SW-CS: new enable secret, saved, shown encrypted](images/demos/m6-5-tlv-sw-cs.png)

**6. TLV-SW-SRV: new enable secret, saved, shown encrypted**

![6. TLV-SW-SRV: new enable secret, saved, shown encrypted](images/demos/m6-6-tlv-sw-srv.png)

**7. disable → enable: spacexEN1 is refused, spacexEN2 works (privilege level 15)**

![7. disable → enable: spacexEN1 is refused, spacexEN2 works (privilege level 15)](images/demos/m6-7-new-password-test.png)

</details>


### 10.4 Find the fault (the examiner breaks something)

Ask a friend to do **one** of these on the practice file without telling you which. Then find it using only the symptom and `show` commands. Always work from the PC towards the internet: **PC → switch → router → EDGE → ISP**.

<details><summary><b>Fault 1.</b> Symptom: TLV-PC4 gets an address <code>192.168.140.x</code> instead of <code>192.168.120.x</code>.</summary>

*Broken by:* `interface fa0/1` → `switchport access vlan 140` on TLV-SW-SALES.
*Find:* `show vlan brief` on TLV-SW-SALES → Fa0/1 is in VLAN 140.
*Fix:* `interface fa0/1` → `switchport access vlan 120`; on the PC click Static → DHCP again.
</details>

<details><summary><b>Fault 2.</b> Symptom: Yokneam PCs can't reach the Tel Aviv Customer Service VLAN, but can reach all other Tel Aviv VLANs.</summary>

*Broken by:* on TLV-R-EDGE `router bgp 100` → `no network 192.168.140.0 mask 255.255.255.0`.
*Find:* on `ISP`: `show ip bgp` → `192.168.140.0` is missing. On TLV-R-EDGE `show running-config | section bgp`.
*Fix:* put the `network` line back.
</details>

<details><summary><b>Fault 3.</b> Symptom: Yokneam can't ping 8.8.8.8, but Tel Aviv can.</summary>

*Broken by:* on YOK-ASA `no access-list OUTSIDE-IN extended permit icmp any any echo-reply`.
*Find:* the ASA shows translations (`show xlate`), so the pings go out; the replies are blocked: `show access-list` → the echo-reply line is gone.
*Fix:* `access-list OUTSIDE-IN extended permit icmp any any echo-reply`.
</details>

<details><summary><b>Fault 4.</b> Symptom: Tel Aviv can't reach any other branch or the internet. Inside the branch everything works.</summary>

*Broken by:* on TLV-R-EDGE `interface s0/1/0` → `shutdown`.
*Find:* `show ip interface brief` on TLV-R-EDGE → `Serial0/1/0 administratively down`. On TLV-R-MAIN: no `O E2` routes and no gateway of last resort.
*Fix:* `no shutdown`.
</details>

<details><summary><b>Fault 5.</b> Symptom: all new PCs in Tel Aviv get <code>169.254.x.x</code>.</summary>

*Broken by:* TLV-SRV → Desktop → IP Configuration → Default Gateway deleted.
*Find:* the DHCP requests reach the server through the routers (from `.252`/`.253`, another network), so the server must **answer through its gateway**. Check the server's IP Configuration.
*Fix:* Default Gateway `192.168.160.254`.
</details>

<details><summary><b>Fault 6.</b> Symptom: TLV-PC1's link dot is red, and the PC can't ping anything.</summary>

*Broken by:* a port-security violation or BPDU guard (Demo 3).
*Find:* TLV-SW-MGMT: `show interfaces status` → `err-disabled` on Fa0/1; `show port-security interface fa0/1`.
*Fix:* remove the cause, then `interface fa0/1` → `shutdown` → `no shutdown`.
</details>

<details><summary><b>Fault 7.</b> Symptom: SSH with <code>netadmin</code> fails, but <code>admin</code> works.</summary>

*Broken by:* on TLV-SRV → AAA, the client `TLV-R-MAIN` was given the wrong Secret (or wrong IP).
*Find:* the router falls back to its local user because RADIUS doesn't accept it. Compare the server's client list with `show running-config | include radius` on the router.
*Fix:* Secret `spacexRAD`, Client IP `192.168.160.252`.
</details>

<details><summary><b>Fault 8.</b> Symptom: <code>show standby brief</code> shows MAIN <b>and</b> BKP Active for VLAN 120.</summary>

*Broken by:* on TLV-SW-DIST2 `interface gi0/1` → `switchport mode access` (the link to BKP is not a trunk any more).
*Find:* `show interfaces trunk` on DIST2 → Gig0/1 is missing. The two routers can't hear each other's hellos, so both think they are alone.
*Fix:* `interface gi0/1` → `switchport mode trunk`.
</details>

### 10.5 Your 3-minute opening (say this at the start of the exam)

> "This is the SpaceX Israel network: headquarters in **Tel Aviv** and branches in **Yokneam** and **Mitzpe Ramon**, connected through an **ISP** with **BGP**; every branch is its own autonomous system.
> Every branch has four departments in **VLANs**, shared with **VTP** and carried on **802.1Q trunks**. Loops are prevented by **Rapid PVST+** with a root I chose. Access ports are protected with **port security**, **PortFast + BPDU Guard** and **DHCP snooping**.
> Every branch has two routers with **HSRP**, so the gateway never fails, doing **router-on-a-stick**. Tel Aviv and Mitzpe Ramon route with **OSPF** (areas 0 and 1), Yokneam with **EIGRP**; the EDGE routers redistribute BGP.
> The branch server gives **DHCP, DNS, Web, Mail, NTP, Syslog** and **RADIUS** for **AAA**. Management is **SSH only**, only from the management VLAN.
> Yokneam's internet goes through an **ASA firewall** with **PAT**, and its web server is published with **static NAT**. Mitzpe Ramon uses **PAT** on its routers.
> Let me show you…" → then do the ping table of step G.

---

## 11. Troubleshooting

| Problem | Most likely reason | Fix |
|---|---|---|
| Serial cable stays red | no `no shutdown`, or `clock rate` on the wrong side, or cable connected on wrong ports | `show ip interface brief`; `show controllers s0/0/0` shows DCE/DTE; put `clock rate 2000000` on the DCE side |
| `Serial0/0/0` doesn't exist | HWIC-2T in the wrong slot | power off, move the card to the **right** slot (slot 0) |
| PC gets 169.254.x.x | DHCP not reaching the server | check: PC port VLAN (`show vlan brief`), trunks, `ip helper-address`, pool gateway = `.254`, `ip dhcp snooping trust` on server port + uplinks, `no ip dhcp snooping information option` |
| Access switch has no VLANs | VTP domain/password typo, or no trunk | `show vtp status` must show the same domain as DIST1 |
| HSRP both "Active" | trunk between the router and the switches is broken | `show interfaces trunk` on DIST1/DIST2 |
| Port is `err-disabled` | port-security or BPDU guard triggered | `interface fa0/x` → `shutdown` → `no shutdown` |
| Can ping inside the branch but not other branches | BGP not up or no redistribution | `show ip bgp summary` on the EDGE; `show ip route` on MAIN must show O E2 / D EX routes |
| Yokneam can't ping 8.8.8.8 | ASA missing route/NAT/echo-reply | `show route`, `show nat`, `show access-list` on the ASA; YOK-R-MAIN must have `ip route 0.0.0.0 0.0.0.0 10.10.10.1` |
| SSH login fails with netadmin | AAA client IP/key wrong on the server | client IPs must be `.252` and `.253` **in the SERVERS VLAN**, key `spacexRAD` |
| `% Invalid input` on the ASA | you typed `exit` after `object network` | type `configure terminal` and continue |
| Everything is lost after reopening the file | you didn't `write memory` | always `end` + `write memory` |
| The router is "still booting" | you just powered it on | wait ~30 seconds |
| Inside the branch works, but `ping 8.8.8.8` gives `Destination host unreachable` after an internet link went down and up | Packet Tracer sometimes forgets the OSPF default route on MAIN/BKP after a flap | on TLV-R-MAIN `show ip route \| include 0.0.0.0`; if it is empty: `clear ip ospf process` → `yes`, wait 30 s (see Demo 6) |
| Web Browser says `Request Timeout` the first time | the devices on the way are still learning MAC addresses (ARP) | click **Go** a second time (see Step G test 12) |

**After many changes or reloads, pings fail or routing neighbors go up and down?** Save (`Ctrl + S`), close Packet Tracer and open the file again. All devices start fresh from their saved configuration (that's why `write memory` is so important). Then click the ⏩ **Fast Forward Time** button (bottom left) 5–6 times and test again. We saw exactly this while testing: after resetting 29 devices one by one, the Yokneam pings failed. After reopening the file, everything worked.

---

## 12. What is covered from your proposal

| Your proposal says | In this build |
|---|---|
| 3 branches + HQ (Tel Aviv, Yokneam, Mitzpe Ramon) | ✔ |
| VLANs, VTP, 802.1Q trunks | ✔ all branches |
| STP (Rapid PVST+), manual root, PortFast, BPDU Guard | ✔ |
| DHCP Snooping, Port Security | ✔ |
| OSPF (Tel Aviv) | ✔ area 0 (and area 1 in Mitzpe Ramon) |
| EIGRP (Yokneam) | ✔ EIGRP 20 |
| HSRP redundancy | ✔ MAIN/BKP in every branch |
| eBGP from every branch to the ISP, only branch networks advertised | ✔ AS 100/200/300 ↔ ISP AS 400 |
| NAT: static / dynamic / overload | ✔ static NAT + PAT (overload) on the ASA, PAT on the MR routers. ✘ dynamic NAT with a pool of public addresses is not built (Q23 explains it; you can add it as an extra) |
| ASA with zones | ✔ inside/outside in Yokneam |
| Servers: DHCP, DNS, Mail, Web, NTP, Syslog, AAA | ✔ in every branch |
| SSH + AAA, management only from the management VLAN | ✔ RADIUS + `access-class` |
| ISP with DNS + web server | ✔ INTERNET-SRV |
| IPv6 / OSPFv3 in Mitzpe Ramon, Wi-Fi, EtherChannel, VPN, DMZ, Dynamic ARP Inspection | ✘ not in this base build. These are **extra points** you can add after everything above works (ask your teacher which ones) |

**Extra ideas (only after the base works and is saved!):**
* **EtherChannel** between TLV-SW-DIST1 and TLV-SW-DIST2: add a second **Copper Cross-Over** cable `Fa0/23` ↔ `Fa0/23`, then on **both** switches: `interface range fa0/23 - 24` → `switchport mode trunk` → `channel-group 1 mode active` → `no shutdown` (Fa0/23 was shut as unused). Check: `show etherchannel summary` → `Po1(SU)`.
* **Site-to-site IPsec VPN** between TLV-R-EDGE and MR-R-EDGE (needs `license boot module c1900 technology-package securityk9`, reload, then crypto map).
* **IPv6 dual stack** in Mitzpe Ramon (`ipv6 unicast-routing`, `ipv6 address …` on the sub-interfaces, `ipv6 ospf 1 area 0`).
* **Wireless** for guests in Tel Aviv (an Access Point in a new GUEST VLAN).

---

## 13. Appendix: configuration files

The full configuration of every device is also in [`configs/`](configs/), one file per device, ready to paste:

* [`configs/TLV-SW-DIST1.txt`](configs/TLV-SW-DIST1.txt)
* [`configs/TLV-SW-DIST2.txt`](configs/TLV-SW-DIST2.txt)
* [`configs/TLV-SW-MGMT.txt`](configs/TLV-SW-MGMT.txt)
* [`configs/TLV-SW-SALES.txt`](configs/TLV-SW-SALES.txt)
* [`configs/TLV-SW-CS.txt`](configs/TLV-SW-CS.txt)
* [`configs/TLV-SW-SRV.txt`](configs/TLV-SW-SRV.txt)
* [`configs/YOK-SW-DIST1.txt`](configs/YOK-SW-DIST1.txt)
* [`configs/YOK-MLS-CORE.txt`](configs/YOK-MLS-CORE.txt)
* [`configs/YOK-SW-MGMT.txt`](configs/YOK-SW-MGMT.txt)
* [`configs/YOK-SW-SOFT.txt`](configs/YOK-SW-SOFT.txt)
* [`configs/YOK-SW-AVIO.txt`](configs/YOK-SW-AVIO.txt)
* [`configs/YOK-SW-SRV.txt`](configs/YOK-SW-SRV.txt)
* [`configs/MR-SW-DIST1.txt`](configs/MR-SW-DIST1.txt)
* [`configs/MR-SW-DIST2.txt`](configs/MR-SW-DIST2.txt)
* [`configs/MR-SW-MGMT.txt`](configs/MR-SW-MGMT.txt)
* [`configs/MR-SW-GROUND.txt`](configs/MR-SW-GROUND.txt)
* [`configs/MR-SW-SAT.txt`](configs/MR-SW-SAT.txt)
* [`configs/MR-SW-SRV.txt`](configs/MR-SW-SRV.txt)
* [`configs/TLV-R-MAIN.txt`](configs/TLV-R-MAIN.txt)
* [`configs/TLV-R-BKP.txt`](configs/TLV-R-BKP.txt)
* [`configs/YOK-R-MAIN.txt`](configs/YOK-R-MAIN.txt)
* [`configs/YOK-R-BKP.txt`](configs/YOK-R-BKP.txt)
* [`configs/MR-R-MAIN.txt`](configs/MR-R-MAIN.txt)
* [`configs/MR-R-BKP.txt`](configs/MR-R-BKP.txt)
* [`configs/TLV-R-EDGE.txt`](configs/TLV-R-EDGE.txt)
* [`configs/YOK-R-EDGE.txt`](configs/YOK-R-EDGE.txt)
* [`configs/MR-R-EDGE.txt`](configs/MR-R-EDGE.txt)
* [`configs/ISP.txt`](configs/ISP.txt)
* [`configs/YOK-ASA.txt`](configs/YOK-ASA.txt)

---

*Prepared for Amir Shahin. Structure: last year's best project; names and requirements: Amir's SpaceX proposal. Built and tested in Cisco Packet Tracer 9.0.*
