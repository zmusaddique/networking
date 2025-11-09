# LXD  Home Lab - Break/Fix Scenarios

## Overview

A virtual homelab built with lxd containers on Ubuntu to simulate and troubleshoot common enterprise network and service issues. This project demonstrates practical sysadmin/DevOps skills through controlled break-fix scenarios.

## Objectives

- Build a multi-container virtual lab environment
- Simulate real-world infrastructures failures
- Practice systematic troubleshooting methodologies
- Document problem-solving processes for common IT issues

## Lab Architecture

![network architecture](./images/architecture.png)


### Container Specifications

| Container     | Role               | IP Address                            | Purpose                  |
|---------------|--------------------|---------------------------------------|--------------------------|
| router        | Network Gateway    | 192.168.5.2 (eth0) 10.205.54.1 (eth1) | Routing between networks |
| linux-server  | Application Server | 192.168.5.215                         | Main service host        |
| monitor       | Monitoring         | IPv6                                  | Network Monitoring       |
| base-template | Template           | N/A                                   | Container template       |


## Break/Fix Scenarios Executed

### 1. DNS Resolution Failure

#### Break Method

- Disabled systemd-resolved service
- Configured invalid DNS servers in /etc/resolv.conf

#### Symptoms

- `ping google.com`: Temporary failure in name resolution
- `nslookup google.com`: Connection timed out
  
Troubleshooting Process:
```bash
resolvectl status
```

![output](./images/image.png)

```bash
cat /etc/resolv.conf
```

![output](./images/cat_resolv.conf.png)
This is in invalid ip address and does not link to the upstream


Fix

```bash
systemctl start systemd-resolved
rm /etc/resolv.conf
ln -sf /run/systemd/resolve/stub-resolv.conf /etc/resolv.conf
resolvectl dns eth0 192.168.5.2 8.8.8.8
```

Result

![output](./images/resolvectl_status.png)

![output](./images/ping_google.png)

**Root Cause**: Static /etc/resolv.conf overriding system DNS configuration

## 2. SSH Service Blocked by Firewall

### Break Method

```bash
iptables -A INPUT -p tcp --dport 22 -j DROP
```

This silently drops the packets at port 22 eventually timing out

### Symptoms

- SSH connection timeouts
- Port 22 showing as filtered in nmap scans
- Local services unaffected

### Troubleshooting Process

```bash
iptables -L -n
systemctl status ssh
telnet localhost 22
```

![output](./images/iptables_break.png)

```bash
# Fix
iptables -D INPUT -p tcp --dport 22 -j DROP
```

**Root Cause**: Overly restrictive host-based firewall rules

# 3. Incorrect Routing Table

### Break Method

```bash
p route del default
ip route add default via 192.168.5.100  # Invalid gateway
```

### Symptoms

- No internet connectivity
- Local network access maintained
- External IPs unreachable

### Troubleshooting Process

```bash
# Diagnosis
ip route
ping 8.8.8.8
ping 192.168.5.2

# Fix
ip route del default
ip route add default via 192.168.5.2 dev eth0
```

**Root Cause**: Misconfigured default gateway

## 4. VPN Tunnel Simulation (Route Conflicts)

### Break Method

```bash
ip route add 10.100.200.0/24 via 192.168.5.100 dev eth0
```

### Symptoms

- Specific subnet unreachable
- General connectivity unaffected
- Routing table conflicts

### Troubleshooting Process

```bash
# Diagnosis
ip route show
traceroute 10.100.200.1

# Fix
ip route del 10.100.200.0/24
Root Cause: Conflicting static routes for VPN subnets
```


# 5. Database Service Unreachable (Firewall)

### Break Method:

```bash
# Simulated database service
nc -l -p 3306 &
# Block access
iptables -A INPUT -p tcp --dport 3306 -j DROP
```

### Symptoms

- Database connection timeouts
- Service running locally
- Network-level blockage

### Troubleshooting Process:

```bash
# Diagnosis
netstat -tlnp | grep 3306
iptables -L -n
telnet localhost 3306

# Fix
iptables -D INPUT -p tcp --dport 3306 -j DROP
```

**Root Cause**: Host firewall blocking database port