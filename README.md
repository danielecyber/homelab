# Daniele’s Cybersecurity HomeLab

[![Hypervisor: KVM/QEMU](https://img.shields.io/badge/Hypervisor-KVM%2FQEMU-blue)]()
[![Host: Linux](https://img.shields.io/badge/Host-Linux-darkgreen)]()
[![Focus: Cybersecurity](https://img.shields.io/badge/Focus-Cybersecurity-red)]()
[![Status: Active](https://img.shields.io/badge/Lab_Status-Active-brightgreen)]()

## 📸 HomeLab Overview (Real Setup)

![My HomeLab Setup](homelabphoto.png)

---

## Overview
This is my personal HomeLab, built to study Linux, networking, virtualization, and the fundamentals of penetration testing.  
The environment is intentionally minimal, stable, and fully isolated, allowing safe experimentation without external exposure.

## Virtualization Stack
**Hypervisor:** KVM/QEMU (Virt-Manager)  
**Host:** TUXEDO InfinityBook Pro 14 running Linux

## Network Layout
A dedicated and isolated internal network:

- pfSense for routing, NAT and segmentation  
- No outbound exposure  
- Internal-only communication between VMs  

This simulates a small-scale but realistic corporate environment.

## Virtual Machines

### 🐉 Kali Linux — Attacker
- Tools: Nmap, Nikto, Metasploit, BurpSuite  
- Focus: enumeration, scanning, vulnerability testing

### 🛡️ pfSense — Firewall & Router
- NAT, DNS, DHCP  
- Internal routing  
- Packet filtering & monitoring

### 🐧 Ubuntu Server — Linux Target
- Services: SSH, Apache, DVWA  
- Used for enumeration, privilege escalation, web exploitation

### 🪟 Windows 11 — Windows Target
- SMB, RDP, PowerShell  
- Used for Windows enumeration and lateral movement practice

## Lab Objectives
- Strengthen Linux and networking fundamentals  
- Practice real-world pentesting workflows  
- Build reproducible testing environments  
- Prepare for Security+, Pentest+ and OSCP-style methodologies

## Notes
This lab evolves continuously with new snapshots, services and configurations.  
It acts as a long-term training environment for cybersecurity development.

## Upcoming Additions
- Windows Server  
- Ansible automation  
- Centralized logging (ELK / Graylog)  
- Grafana monitoring dashboard  
- Reverse-proxy experiments  
