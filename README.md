# Homelab

## Objetivo
- Crear un Homelab seguro para aprender y aplicar conocimientos de redes, virtualizacion, sef ofensiva, seg defensiva, monitoreo y siem.
- Manteniendo estandares o funcionalidades empresariales como la division de redes o hardenizacion de equipos, mientras al mismo tiempo se proyectan un uso domestico como un FileServer personal o un sandbox.
- La idea es no tener nada expuesto al internet y todo sea accesible unicamente por VPN de forma remota.
- Administrar de forma segura mi huella digital centralizando en un PasswordManager mis accesos.

## Arquitectura de red (resumen)
- ISP
- Raspberry Pi 4 2019 (OpenWrt): router/firewall, subredes lógicas, DHCP/DNS, VPN (WireGuard)
- TP-Link AX73: Access Point (SSID Main + SSID Guest, OneMesh)
- Subredes:
  - 192.168.10.0/24 → 
  - 192.168.20.0/24 → 
  - 192.168.30.0/24 →
  - 192.168.30.0/24 →
  - 192.168.30.0/24 → 

## Roadmap
- Hardenizar equipos personales
- Configurar red
- Instalar servidor ProxmoxVE
- Configurar Sistema de monitoreo
- Seguir avanzando con Kubernetes, Docker, Ansible, Jenkins, Terraform, etc

## Documentación
- Red:
- Hardening EndPoint:
- Virtualización:
- Monitoreo y SIEM:
- IoT/Cámaras:
- DevOps:
- Identidad:
  
# Roadmap

## Fase 1 – GitHub + Documentación inicial
- Repo, estructura base, estándares definidos.
- Diagrama inicial (draw.io y Mermaid).
- Plan IPAM (gestion de direcciones).

## Fase 2 – Hardening endpoints
- Pc Win11
- Pc Debian
- Notebook Win11

## Fase 3 – Red
- RPi4: OpenWrt, DHCP/DNS, subredes, WireGuard.
- AX73: AP (Main/Guest)
- Reglas firewall: (Aislar IOT, magis y tvbox)
- VPN

## Fase 4 – Servidor/Virtualización
- Proxmox VE:
  - Dev
  - Wazuh
  - Siem
  - Plex
  - Sandbox
  - Fileserver (copyparty)

## Fase 5 – Monitoreo y SIEM
- Grafana + Prometheus/Influx.
- Wazuh

## Fase 6 – restructurar huella digital
- Bitwarden + FIDO2
- Google 2fa
- Dividir correos

## Fase 7 – DevOps/K8s (AVERIGUAR ABSOLUTAMENTE TODO PORQUE NO SE NADA DE ESTO, LO COPIE Y LO PEGUE SOBRE POSIBLES TEMAS INTERESANTES)
- Docker/Compose, Ansible, Terraform (Proxmox provider), Jenkins.
- k3s/microk8s single-node y despliegues básicos.
