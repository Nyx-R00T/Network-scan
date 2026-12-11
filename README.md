# Task 1 – Local Network Port Scan

## Objective
Discover open ports on devices in my own lab/home network to understand network exposure.

## Environment
- Kali Linux (VM, bridged network)
- Nmap 7.x, Wireshark (optional)
- Scope: my own private network only. All IPs below are sanitized.

## Methodology
1. Identified network range (`ip a`) → `<NETWORK>/24`
2. Host discovery: `nmap -sn <NETWORK>/24`
3. TCP SYN scan: `sudo nmap -sS <NETWORK>/24 -oA syn_scan`
4. (Optional) Captured the scan in Wireshark with filter `tcp.flags.syn==1 && tcp.flags.ack==0`
5. Researched services and assessed risk

## Findings
(Your table here)

## Recommendations
- Close or firewall unused ports
- Change default credentials on routers/IoT devices
- Keep services patched; disable legacy protocols (SMBv1, Telnet)

## Interview Questions
(Short answers to the 8 questions from the task sheet)

## Files
- `scans/scan_results.txt` – sanitized Nmap output
- `scans/scan_results.html` – sanitized HTML report
- `screenshots/` – cleaned screenshots

## Disclaimer
Performed only on networks I own. IPs/MACs/hostnames redacted.
