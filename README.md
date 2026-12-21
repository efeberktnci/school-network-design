# Segmented Network Design for a Small School

Final project for my Network Technologies course: a school network split into four subnets, built and tested in Cisco Packet Tracer.

![Network diagram: four routers around a central router and server](assets/network-diagram.jpg)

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

## Corrections after submission

The submitted file has three mistakes. They are changed in `school-network-corrected.pkt`:

| Mistake in the submitted file | Change |
|---|---|
| The server's network and the Principal's Office both use 192.168.69.192/26 | Split into two /27 subnets: 192.168.69.192/27 for the office, 192.168.69.224/27 for the server |
| Both ends of the link to the Principal's Office have the address 192.168.75.2 | The central router uses 192.168.75.1, as in the diagram |
| The DNS service is switched off | Switched on, with a record for `school.local` |

The diagram above shows the corrected network, with the central router's G0/0 label fixed as well (192.168.69.253). The addressing table under Design, the report and its test screenshots describe the submitted version.

### Test of the corrected file

Run in Packet Tracer 9.0.1:

- PC31 in the Principal's Office gets 192.168.69.194/27 from the DHCP server.
- From PC31, `ping` reaches the server, `school.local` and the Classroom 1 router with 0% loss.
- PC1 in Classroom 1 gets its address by DHCP, reaches PC31 and opens `http://school.local`.

![Address and ping results on PC31](assets/test-principal-office.jpg)

![PC1 opening school.local in the browser](assets/test-web-page.jpg)

## Files

| File | What it is |
|---|---|
| [Report](https://efeberktnci.github.io/school-network-design/report/network-design-report.pdf) | Addressing plan, router configuration, tests and conclusions |
| [Corrected Packet Tracer file](packet-tracer/school-network-corrected.pkt) | The network with the three corrections |
| [Submitted Packet Tracer file](packet-tracer/school-network.pkt) | The network as I handed it in |

The `.pkt` files need Packet Tracer 9.0 or newer.

---

Efeberk Tancı · [Portfolio](https://efeberktnci.vercel.app)
