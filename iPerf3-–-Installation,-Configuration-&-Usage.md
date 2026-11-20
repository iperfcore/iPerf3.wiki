iPerf3
Introduction

iPerf3 is an open-source command-line network performance measurement tool designed to test bandwidth, throughput, and connection quality between two network endpoints. It is widely used by network administrators, system engineers, DevOps specialists, and IT professionals to evaluate network infrastructure, troubleshoot connectivity issues, and identify performance bottlenecks. The software operates in a client-server architecture, allowing users to measure TCP and UDP network performance across local networks, corporate environments, data centers, and remote connections.

The primary purpose of iPerf3 is to generate controlled network traffic and measure how efficiently data travels between two hosts. It provides detailed statistics, including bandwidth, data transfer volume, transmission intervals, packet loss, and jitter. TCP testing helps evaluate achievable throughput and the impact of network congestion, while UDP testing is useful for analyzing packet delivery, latency variation, and network reliability under specified traffic conditions.

The application supports configurable test duration, transmission rates, parallel connections, buffer sizes, and reporting intervals. These options make it possible to simulate different network workloads and compare performance under consistent testing conditions. iPerf3 also supports IPv4 and IPv6, bidirectional testing, JSON output, and integration with automated monitoring and benchmarking workflows.

Unlike graphical network speed test services, this utility provides direct control over traffic generation and measurement parameters. Its command-line interface makes it suitable for Linux, Windows, and macOS environments, as well as remote infrastructure testing. By running repeatable network benchmarks, IT specialists can verify link capacity, investigate throughput degradation, validate network upgrades, and assess the performance of switches, routers, firewalls, VPN connections, and other network components.

How to Install and Use iPerf3 for Network Speed and Bandwidth Testing

iPerf3 uses two operating modes: server and client. The server listens for incoming test connections, while the client initiates measurements and generates network traffic. Both endpoints must have compatible iPerf3 installations and network connectivity. By default, the server listens on TCP port 5201, which must be accessible through intermediate firewalls and security policies.

Start the server on the remote computer:

bash
iperf3 -s


Run a TCP bandwidth test from the client:

bash
iperf3 -c 192.168.1.100


Replace the example IP address with the actual server address. The result displays the amount of transferred data and measured bandwidth for individual intervals and the entire test.

For more controlled network performance testing, several options are available:

-t 30 runs the test for 30 seconds.
-P 4 creates four parallel client connections.
-p 5202 specifies a custom server port.
-i 1 displays measurement results every second.
-R reverses the data transfer direction, measuring server-to-client throughput.
-6 forces IPv6 operation.
-J produces machine-readable JSON output.

For example, the following command measures TCP throughput using four parallel connections over a 30-second period:

bash
iperf3 -c 192.168.1.100 -P 4 -t 30 -i 1


To evaluate upload and download performance separately, perform a standard test and then repeat it with reverse mode enabled. This approach helps identify asymmetric bandwidth limitations, routing problems, and differences between transmission directions.

TCP and UDP Network Performance Testing, Jitter, and Packet Loss Analysis

iPerf3 supports TCP and UDP traffic generation, making it useful for analyzing different network performance characteristics. TCP tests measure achievable throughput using a reliable, connection-oriented transport protocol. Results are influenced by congestion control, receiver window size, packet retransmissions, network latency, and available link capacity.

UDP testing provides additional insight into packet delivery quality, making it particularly useful for evaluating VoIP, video conferencing, streaming, and other latency-sensitive applications. Unlike TCP, UDP does not automatically retransmit lost packets or regulate transmission according to network congestion. This allows administrators to test network behavior under a predefined traffic load.

Start a UDP bandwidth test with a target transmission rate of 100 Mbps:

bash
iperf3 -c 192.168.1.100 -u -b 100M -t 30


The output includes throughput, datagram loss, and jitter measurements. Packet loss indicates how many transmitted datagrams failed to reach the receiver, while jitter represents variation in packet transit delay. High jitter or packet loss can indicate congestion, insufficient bandwidth, wireless interference, or overloaded network equipment.

To test a higher UDP transmission rate, increase the -b parameter gradually and observe how the receiver statistics change. For example, compare tests at 50 Mbps, 100 Mbps, and 200 Mbps to identify the approximate traffic level at which packet delivery starts degrading.

For IT infrastructure diagnostics, these measurements are useful when validating QoS configurations, investigating VPN performance, testing WAN links, and checking network readiness for real-time applications. TCP throughput, UDP bandwidth, packet loss, and jitter should be evaluated together rather than treated as interchangeable indicators of network quality.