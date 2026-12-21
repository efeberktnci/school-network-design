# Segmented Network Design for a Small School

Final project for my Network Technologies course: a school network split into four subnets, built and tested in Cisco Packet Tracer.

![Network diagram: four routers around a central router and server](assets/network-diagram.png)

## Design

Each area has its own subnet, switch and router. The four routers connect to a central router over serial links, and a central server hands out addresses for the areas.

| Area | Subnet | Gateway | PCs |
|---|---|---|---|
| Classroom 1 | 192.168.69.0/26 | 192.168.69.1 | 10 |
| Classroom 2 | 192.168.69.64/26 | 192.168.69.65 | 10 |
| Laboratory | 192.168.69.128/26 | 192.168.69.129 | 15 |
| Principal's Office | 192.168.69.192/26 | 192.168.69.193 | 1 |
| Links between routers | 192.168.72.0/30 to 192.168.75.0/30 | | |

- **Routing:** RIPv2 on all five routers, with automatic summarisation off so that the /26 subnets are advertised correctly.
- **Addressing:** one DHCP pool per area on the server (192.168.69.254). The routers forward DHCP requests to it with `ip helper-address`.
- **Web:** HTTP runs on the same server.
- **Hardware:** Cisco 2911 routers and Cisco 2960 switches.

## Tests

The report shows `ipconfig`, `ping` between the classrooms, the laboratory and the server, and `show ip route` on the central router.

## Known issues

The Packet Tracer file is kept as it was submitted. It has three mistakes:

- The server's network and the Principal's Office both use 192.168.69.192/26, so the central router cannot route to the office. Splitting the range into two /27 subnets solves it.
- Both ends of the link to the Principal's Office have the address 192.168.75.2. The central router should use 192.168.75.1, as in the diagram.
- DNS is part of the design and the DHCP pools point to it, but the service is switched off in the saved file.

## Files

| File | What it is |
|---|---|
| [Report](report/network-design-report.pdf) | Addressing plan, router configuration, tests and conclusions |
| [Packet Tracer file](packet-tracer/school-network.pkt) | The network itself. Needs Packet Tracer 9.0 or newer |

---

Efeberk Tancı · [Portfolio](https://efeberktnci.vercel.app)
