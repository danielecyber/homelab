# Daniele’s Cybersecurity HomeLab

[![Hypervisor: KVM/QEMU](https://img.shields.io/badge/Hypervisor-KVM%2FQEMU-blue)]()
[![Host: Linux](https://img.shields.io/badge/Host-Linux-darkgreen)]()
[![Focus: Cybersecurity](https://img.shields.io/badge/Focus-Cybersecurity-red)]()
[![Status: Active](https://img.shields.io/badge/Lab_Status-Active-brightgreen)]()

## Overview
This is my personal HomeLab, built to study Linux, networking, virtualization, and the fundamentals of penetration testing.  
The environment is intentionally minimal, stable, and fully isolated, allowing safe experimentation without external exposure.

## Virtualization Stack
**Hypervisor:** KVM/QEMU (Virt-Manager)  
**Host:** TUXEDO InfinityBook Pro 14 running Linux

## Network Layout
A dedicated and isolated internal network:

- pfSense for routing, NAT, and segmentation  
- No outbound exposure  
- Internal-only communication between VMs  

The goal is to simulate a realistic but controlled small-scale corporate network.

## Virtual Machines

### Kali Linux — Attacker
- Tools: Nmap, Nikto, Metasploit, BurpSuite  
- Focus: enumeration, scanning, vulnerability testing

### pfSense — Firewall & Router
- NAT, DNS, DHCP  
- Internal routing and packet filtering  
- Traffic visualization

### Ubuntu Server — Linux Target
- Services: SSH, Apache, DVWA  
- Used for Linux attack paths and privilege escalation practice

### Windows 11 — Windows Target
- SMB, RDP, PowerShell  
- Used for Windows enumeration and lateral movement testing

## Lab Objectives
- Strengthen Linux and networking skills  
- Practice real-world pentesting workflows  
- Create reproducible testing environments  
- Build foundations for future certifications (Security+, Pentest+, OSCP mindset)

## Screenshots
*(Add terminal shots, pfSense UI, VM overview, etc.)*

## Notes
This lab evolves over time: new services, new snapshots, new network segments, and more advanced setups.  
It acts as a long-term training environment for cybersecurity development.

## Upcoming Additions
- Windows Server  
- Ansible automation  
- Centralized logging (ELK / Graylog)  
- Grafana monitoring dashboard  
- Reverse-proxy experiments  
Add README for HomeLab
