# Modbus TCP Sniffer

Simple Go program that captures Modbus TCP traffic (port 502) and prints
decoded header fields.

## What it does

-   Captures live packets using pcap
-   Filters traffic on port 502
-   Extracts and prints:
    -   Transaction ID
    -   Protocol ID
    -   Length
    -   Unit ID
    -   Function Code
    -   Raw Data
