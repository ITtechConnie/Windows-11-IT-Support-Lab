# Lab 003 – Linux Network Configuration & Troubleshooting

## Objective

Inspect a Linux Mint virtual machine's network configuration, verify local and external connectivity, analyze network routes, and clear and verify the DNS resolver cache.

## Environment

- **Operating system:** Linux Mint (MintyFresh)
- **Virtualization platform:** Oracle VirtualBox
- **Virtual network mode:** NAT
- **Network interface:** `enp0s3` (Ethernet)

## Tools Used

- Linux Mint Network Settings
- `ip addr`
- `ip route`
- `nmcli device show`
- `ping`
- `nslookup`
- `traceroute`
- `mtr`
- `resolvectl`

## Procedure and Results

### 1. Inspect network properties

Reviewed the active wired connection in Linux Mint Network Settings. The adapter showed as connected at 1000 Mb/s. The displayed default route was `10.0.2.2`, and the DNS4 server was `10.0.2.3`.

**Result:** The virtual Ethernet connection was active.

![Network properties](Screenshots/01-Network-Properties.webp)

### 2. Inspect IP configuration

Executed:

```bash
ip addr
ip route
nmcli device show
```

Key observations:

- Interface: `enp0s3`
- Interface state: `UP` / connected
- IPv4 address: `10.0.2.15/24`
- Default gateway: `10.0.2.2`
- DNS4 server reported by NetworkManager: `10.0.2.3`
- The loopback interface used `127.0.0.1/8`.

**Result:** The VM had an active IPv4 configuration and a default route through its VirtualBox NAT gateway.

![IP configuration](Screenshots/02-IP-Configuration.webp)

### 3. Test connectivity and DNS resolution

Executed the following tests:

```bash
ping -c 4 127.0.0.1
ping -c 4 10.0.2.2
ping -c 4 8.8.8.8
nslookup google.com
```

**Results:**

- Loopback test: 4 packets received, 0% packet loss.
- Default gateway test: 4 packets received, 0% packet loss.
- External IP test to `8.8.8.8`: 4 packets received, 0% packet loss.
- DNS lookup for `google.com`: successful; the resolver returned multiple IPv4 and IPv6 addresses.

The `nslookup` output identified the local DNS stub resolver as `127.0.0.53`. NetworkManager separately reported `10.0.2.3` as the configured DNS4 server.

**Result:** Local networking, gateway reachability, external IP connectivity, and DNS name resolution were successful during testing.

![Connectivity tests](Screenshots/03-Connectivity-Tests.webp)

### 4. Analyze network routes

Executed:

```bash
traceroute google.com
mtr -rw -c 10 google.com
```

**Results:**

- `traceroute` reached the VirtualBox gateway (`10.0.2.2`) as the first hop. Subsequent hops did not return probe responses and appeared as `* * *`.
- `mtr` completed 10 samples for the responding destination shown in the output, reporting 0.0% packet loss and an average round-trip time of approximately 12.1 ms.

**Troubleshooting observation:** Missing traceroute responses after the first hop do not, by themselves, establish a connectivity failure. Intermediate routers may filter or not respond to traceroute probes. The successful ping and DNS tests provided separate evidence of working connectivity.

![Route analysis](Screenshots/04-Route-Analysis.webp)

### 5. Inspect and flush the DNS cache

Initially ran `resolvectl statistics` without elevated privileges. The command returned a permission-denied message when querying the resolver monitoring service.

Retried with administrator privileges:

```bash
sudo resolvectl statistics
sudo resolvectl flush-caches
sudo resolvectl statistics
```

**Results:**

- Running the statistics command with `sudo` succeeded.
- The DNS cache flush command completed without an error message.
- The subsequent statistics output showed a current cache size of `0`.
- The displayed failure and timeout counters were `0`.

**Result:** The DNS resolver cache was flushed and the zero cache size was verified.

![DNS cache flush verification](Screenshots/05-DNS-Cache-Flush.webp)

## Troubleshooting Observations

- Verified the VM's NAT interface and gateway before testing connectivity.
- Distinguished a resolver permission issue from a network connectivity issue; DNS lookups had already succeeded.
- Used `sudo` to obtain resolver statistics and perform cache maintenance.
- Interpreted unanswered traceroute hops cautiously rather than treating them as proof of an outage.
- Confirmed the DNS cache flush by checking that the reported current cache size was zero.

## Skills Demonstrated

- Linux network configuration inspection
- IPv4 addressing, subnet, gateway, and DNS identification
- Network interface and routing-table inspection
- Connectivity testing with `ping`
- DNS troubleshooting with `nslookup` and `resolvectl`
- Route analysis with `traceroute` and `mtr`
- Privilege-aware Linux administration
- Evidence capture and technical documentation

## Conclusion

Successfully inspected the Linux Mint VM's network configuration, verified local and external connectivity, resolved a resolver-permission issue by using elevated privileges, analyzed route responses, and flushed and verified the DNS cache. The lab provided hands-on practice with foundational Linux network troubleshooting in an Oracle VirtualBox NAT environment.
