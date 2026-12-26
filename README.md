# Netsupport-rat-traffic-analysis
SOC-style malware traffic investigation using Wireshark, focusing on NetSupport RAT detection, PCAP analysis, endpoint identification, and suspicious HTTP artifacts

# Malware Traffic Analysis & Incident Investigation Using Wireshark

## 1. Project Overview

This project demonstrates a practical SOC-style network security investigation using Wireshark.

The investigation is based on a November 10, 2026 Malware Traffic Analysis exercise involving suspected NetSupport RAT activity.

The objective was to analyze a provided PCAP file, investigate suspicious network communication, identify the affected Windows endpoint, and document malware-related network indicators.

## 2. Investigation Objectives

- Investigate suspected NetSupport RAT network activity.
- Identify the potentially infected Windows endpoint.
- Extract endpoint information from network packets.
- Analyze DNS, HTTP, Kerberos and other relevant traffic.
- Investigate suspicious HTTP requests and downloaded objects.
- Document indicators of compromise (IOCs).
- Prepare an incident investigation report.

## 3. Tools Used

- Wireshark
- PCAP / PCAPNG analysis
- VirusTotal (reference from the published exercise analysis)

## 4. Investigation Process

### Step 1: PCAP Analysis
Loaded and examined the provided packet capture to understand network communication and identify relevant traffic.

### Step 2: Endpoint Identification
Investigated network packets to identify the affected Windows client's IP address, MAC address, hostname and user account.

### Step 3: Kerberos Investigation
Examined Kerberos authentication traffic to identify the Windows user account.

### Step 4: HTTP Traffic Investigation
Analyzed HTTP requests and identified suspicious communication associated with the investigation.

### Step 5: Exported Object Investigation
Examined HTTP objects exported from the PCAP and reviewed the exercise's malware analysis findings.

## 5. Key Findings

- Investigated suspected NetSupport RAT traffic.
- Identified the affected Windows endpoint.
- Identified the hostname and user account.
- Found suspicious HTTP communication.
- Identified a script reported as malicious by multiple VirusTotal vendors in the exercise analysis.
- Distinguished a downloaded MP4 file from the malicious script.

## 6. Indicators of Compromise (Sanitized)

| Indicator | Value |
|---|---|
| Threat | NetSupport RAT |
| Destination IP | 93.152.209[.]36 |
| Destination Port | 443 |
| Suspicious domain | vericheckusgo[.]com |
| Additional IP | 96.62.224[.]200 |
| Downloaded file | 5555.mp4 |

## 7. Skills Demonstrated

- Network traffic analysis
- PCAP investigation
- Wireshark display filters
- Endpoint identification
- DNS and Kerberos analysis
- HTTP traffic investigation
- IOC identification
- Basic malware traffic investigation
- Security incident documentation

## 8. Conclusion

This exercise provided practical experience in investigating suspicious network activity and understanding how SOC analysts use packet analysis to investigate potential malware infections.

**Disclaimer:** Educational lab exercise using an externally provided PCAP and published exercise analysis. Findings are specific to the exercise environment and do not represent an investigation of a real production network.
