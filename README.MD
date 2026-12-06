Enterprise Infrastructure Lab

Overview

This project documents the design, implementation, monitoring and troubleshooting of a simulated enterprise IT environment built using Windows Server 2022, Windows 11 and Ubuntu 22.04.



The lab was designed to develop practical skills commonly used in Infrastructure, Systems Administration and 2nd Line Support roles.



Technologies Used

Microsoft Infrastructure

Active Directory Domain Services (AD DS)

DNS

Group Policy

RRAS VPN

Shared Drives and Permissions

Windows Server Backup

IIS

Linux Infrastructure

Ubuntu 22.04 LTS

Grafana

Prometheus

Monitoring \& Operations

Service Monitoring

Infrastructure Dashboards

Incident Response

Backup \& Recovery

Network Architecture

See:



Architecture/enterprise-infrastructure-network-diagram.png



IP Addressing Plan

Device	IP Address	Purpose

DC01	192.168.0.10	Domain Controller, DNS, RRAS

Windows 11 Client	192.168.0.20	Domain Joined Workstation

Ubuntu 22.04	192.168.0.30	Grafana \& Prometheus

NAT Interface	10.0.3.15	Internet Connectivity

Monitoring Platform

Monitoring was implemented using:



Grafana

Prometheus

The platform monitors infrastructure health and was used during troubleshooting exercises and incident simulations.



Incident Response Scenarios

The following incidents were simulated, investigated and resolved:



DNS Resolution Failure

User unable to resolve internal resources

Root cause identified

Service restored and verified

Grafana Monitoring Platform Outage

Monitoring service failure

Service recovery

Dashboard restoration

VPN Address Allocation Failure

RRAS VPN addressing issue

Investigation and remediation

Connectivity verification

Skills Demonstrated

Active Directory Administration

DNS Management

Group Policy

VPN Configuration \& Troubleshooting

Linux Administration

Infrastructure Monitoring

Backup \& Recovery

System Documentation

Root Cause Analysis

Incident Response

Documentation

Detailed documentation can be found in:



Architecture

Build Guides

Monitoring

Backup Recovery

Incident Response

Security

Future Improvements

Additional monitoring targets

DHCP deployment

Advanced alerting

Further infrastructure incident simulations

