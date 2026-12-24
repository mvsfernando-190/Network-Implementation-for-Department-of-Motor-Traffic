# Network Implementation for the Department of Motor Traffic (DMT)

**Institution:** National Institute of Business Management (NIBM)  
**School:** School of Computing  
**Course:** Diploma in Network Engineering  
**Batch:** CODNE242F  
**Project Type:** Group Project  
**Year:** 2025

## 1. Project Overview

This project focuses on designing and implementing a secure, scalable, and highly available network infrastructure for the Department of Motor Traffic (DMT), Sri Lanka.

The proposed network is designed to support the department's operational requirements by improving network performance, departmental communication, security, centralized management, and service availability.

The design covers multiple departments across three floors, using network segmentation, redundancy, automated IP addressing, and centralized monitoring.

## 2. Project Objectives

- Design a structured network infrastructure for multiple departments.
- Implement VLAN-based network segmentation.
- Configure inter-VLAN routing.
- Improve network bandwidth using EtherChannel.
- Implement gateway redundancy using HSRP.
- Automate IP address allocation using DHCP.
- Secure network access using ACLs and port security.
- Enable centralized network monitoring using Syslog.
- Configure secure remote administration using SSH.
- Implement dynamic routing and NAT/PAT.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Cisco Routers | Network routing and connectivity |
| Layer 3 Switches | Inter-VLAN routing and redundancy |
| Layer 2 Switches | Departmental network connectivity |
| VLAN | Network segmentation |
| DHCP | Automatic IP address allocation |
| HSRP | Gateway redundancy |
| EtherChannel (LACP) | Link aggregation and bandwidth improvement |
| EIGRP | Dynamic routing |
| ACL | Network traffic filtering |
| NAT/PAT | Internet connectivity |
| SSH | Secure remote administration |
| Syslog | Centralized network logging |
| VMware | Virtual server implementation |
| Windows Server | DHCP server environment |

## 4. Network Design

The proposed infrastructure supports multiple departments across three floors of the DMT building.

The network includes:

- Vehicle Registration Department
- Driving Licence Department
- Technical Division
- Legal Division
- IT Division
- HR Department
- Finance Department
- Management Office
- IP Phones
- CCTV Cameras
- Printers
- Wireless Access Points

Each department is assigned a separate VLAN and IP address range to improve network organization, security, and traffic management.

## 5. Network Architecture

The infrastructure follows a hierarchical network design consisting of:

- **Routers:** Provide external connectivity and routing.
- **Active Layer 3 Switch:** Handles inter-VLAN routing and primary network operations.
- **Backup Layer 3 Switch:** Provides network gateway redundancy.
- **Layer 2 Switches:** Connect departmental devices.
- **Windows Server:** Provides centralized DHCP services.
- **Syslog Server:** Collects network device logs.

Redundancy is implemented using HSRP, while EtherChannel provides aggregated links between switches.

## 6. Implementation Areas

| Area | Implementation |
|---|---|
| Network Design | Network topology, IP addressing, rack diagrams, floor plans and Wi-Fi heat maps |
| Router Configuration | Hostname, NAT/PAT, dynamic routing and SSH |
| Layer 3 Switches | VLANs, inter-VLAN routing, SVI, HSRP and ACLs |
| Layer 2 Switches | VLAN assignment, EtherChannel and port security |
| Server Implementation | VMware and Windows Server DHCP configuration |
| Network Monitoring | Centralized Syslog configuration |
| Evaluation | Configuration verification and connectivity testing |

## 7. Security Implementations

The following security mechanisms are incorporated:

- VLAN-based network isolation.
- ACL-based traffic restrictions.
- Switch port security.
- SSH-based device administration.
- Centralized network logging.
- Restricted access to critical servers.
- Gateway redundancy for improved availability.

## 8. Testing and Evaluation

The implemented network was evaluated through configuration verification and practical testing.

The evaluation covered:

- VLAN configuration and verification.
- Inter-VLAN connectivity.
- Routing configuration.
- HSRP redundancy.
- EtherChannel operation.
- ACL functionality.
- Switch port security.
- Network connectivity.
- Router and switch configuration verification.

## 9. Project Outcomes

The project demonstrates how a structured network infrastructure can improve departmental communication, network performance, security, availability, and centralized administration.

It also provides practical experience in enterprise network design, Cisco device configuration, network troubleshooting, redundancy, and infrastructure management.

## 10. Project Disclaimer

This project was developed for academic purposes as part of the Diploma in Network Engineering at NIBM. The proposed network represents an educational network infrastructure design for the Department of Motor Traffic and does not imply that the infrastructure was deployed in the actual government department.
