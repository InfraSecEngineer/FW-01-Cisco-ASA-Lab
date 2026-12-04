Network Topology

1. Lab Overview

This lab simulates an enterprise network environment protected by a Cisco ASA firewall.

The network is divided into three security zones: Management, Inside, and Outside.

2. Network Architecture

              Management PC
                    |
                  VMnet2
                    |
             Management0/0
                Cisco ASA
              /           \
          VMnet3           VMnet4
            |                |
       Inside Server    External Server

3. Network Interfaces

ASA Interface| Network| IP Address| Security Level
Management0/0| VMnet2| 192.168.1.117| 100
GigabitEthernet0/0| VMnet3| 192.168.10.1| 100
GigabitEthernet0/1| VMnet4| 192.168.20.1| 90

4. Security Zones

Management Zone

- VMware Network: VMnet2
- Dedicated to firewall administration.
- Management-only is enabled.

Inside Zone

- VMware Network: VMnet3
- Represents the internal enterprise network.
- Contains the internal server.

Outside Zone

- VMware Network: VMnet4
- Represents an external network.
- Contains the external server.

5. Virtualization Environment

- Hypervisor: VMware Workstation
- Firewall: Cisco ASAv 9.3(1)
- Management Interface: Cisco ASDM 7.3
- Network Type: Host-Only

6. Security Design Notes

The lab uses isolated virtual networks to safely test firewall configurations and network security policies.

The Outside security level is currently configured as 90. This setting will be reviewed during the firewall policy implementation stage.

7. Project Status

In Progress
