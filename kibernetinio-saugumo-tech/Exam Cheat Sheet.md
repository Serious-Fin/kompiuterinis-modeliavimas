Resources from course page at VMA:
- Books:
	- [The Web Application Hacker's Handbook: Finding and Exploiting Security Flaws](https://www.amazon.com/dp/1118026470?lv=shuf&channelId=425&plpRedirect=mhFallback&th=1)
	- [The Hacker Playbook 2: Practical Guide To Penetration Testing](https://www.amazon.com/dp/1512214566?lv=shuf&channelId=425&plpRedirect=mhFallback&th=1)
	- [Android Forensics: Investigation, Analysis and Mobile Security for Google Android](https://www.amazon.com/dp/1597496510?lv=shuf&channelId=500&plpRedirect=mhFallback&th=1)
	- [Cybercrime, Digital Forensics and Jurisdiction](https://www.amazon.com/dp/B0DF5BPZ3D?lv=shuf&language=he&channelId=500&plpRedirect=mhFallback)
	- [Cybersecurity Dilemmas: Technology, Policy, and Incentives](https://www.amazon.com/dp/B075FW18J3?lv=shuf&channelId=500&plpRedirect=mhFallback)
	- [Security+ Guide to Network Security Fundamentals](https://www.amazon.com/dp/1428340661?lv=shuf&channelId=500&plpRedirect=mhFallback&th=1)
- Online Databases:
	- [Database of Vulnerabilities](https://vuldb.com/)
- Communities:
	- [Free and Open Software Security Community](https://owasp.org/)
- Articles and papers:
	- [ENISA CYBERSECURITY THREAT LANDSCAPE METHODOLOGY](https://www.enisa.europa.eu/sites/default/files/publications/ENISA%20CTL%20Methodology%20RECAST.pdf)
	- [NATO's Hybrid Flanks](https://emokymai.vu.lt/pluginfile.php/136173/mod_resource/content/1/Jacobs_Lasconjarias.pdf)
	- [Russia's Hybrid Warfare](https://emokymai.vu.lt/pluginfile.php/136174/mod_resource/content/1/Reisinger_Golts.pdf)
	- [Understanding Cyberwarfare](https://emokymai.vu.lt/pluginfile.php/136117/mod_resource/content/0/Understanding-Cyberwarfare.pdf)
	- [The 2008 Russian Cyber-Campaign Against Georgia](https://emokymai.vu.lt/pluginfile.php/136116/mod_resource/content/0/SIT_SHAKARIAN-RussiaCyber-MilRev.pdf)
	- [Interagency Cooperation on Cyber Security: The Estonian Model](https://emokymai.vu.lt/pluginfile.php/136177/mod_resource/content/1/Estonia_Cybersecurity%20Management.pdf)
	- [The Menace of Unreality: How the Kremlin Weaponizes Information, Culture and Money](https://emokymai.vu.lt/pluginfile.php/136176/mod_resource/content/1/The_Menace_of_Unreality_Final.pdf)
	- [Report on Cyber Crisis Cooperation and Management](https://emokymai.vu.lt/pluginfile.php/136178/mod_resource/content/1/Report%20on%20Cyber%20Crisis%20Cooperation%20and%20Management.pdf)
	- 

## Commands from tips and tricks page
| **Linux directory map** | Meaning |
|---|---|
| `tree -L 1 /` | List entries under the root / to depth 1 (-L 1), adding -d for directories only. |
| `/bin` · `/sbin` | Essential commands such as ls live in /bin and system administration tools in /sbin. |
| `/boot` | Kernel, initial RAM filesystem and bootloader files needed for startup. |
| `/dev` | Device files such as /dev/sda (disk) and /dev/null (discards writes). |
| `/etc` | System-wide configuration files for the OS and applications. |
| `/home` · `/root` | Users’ home directories are under /home, while /root is the root user’s home. |
| `/lib` | Essential shared libraries and kernel modules used by the system. |
| `/media` · `/mnt` | Use /media for removable drives and /mnt for temporary manual mounts. |
| `/opt` | Optional add-on software, often in one directory per package. |
| `/proc` · `/sys` | Virtual filesystems for process and kernel data (/proc) and devices and drivers (/sys). |
| `/run` · `/tmp` | Runtime state since boot, such as PID files (/run), and temporary application files (/tmp). |
| `/usr` · `/usr/local` | System programs, libraries and docs (/usr) and locally installed software (/usr/local). |
| `/var` · `/var/log` | Look in /var for changing data such as caches and in /var/log for system logs. |

| **Files & directories** | Meaning |
|---|---|
| `pwd` · `cd dir` | Print the current directory’s full path or change to dir. |
| `cd ~` · `cd .` · `cd ..` · `cd -` | Go home (also cd), stay here, move up one level or return to the last directory. |
| `ls -al` · `ls -lah` | List details (-l) including hidden entries (-a), with optional human-readable sizes (-h). |
| `mkdir -p a/b` | Create a directory and any missing parent directories (-p). |
| `touch file` | Update timestamps or create an empty file if it is missing. |
| `cp a b` · `cp -r src dst` · `mv old new` | Copy a file, copy a directory tree (-r) or move/rename a file or directory. |
| `rm f` · `rm -r d` · `rm -f f` · `rm -rf d` | Delete files, recurse into directories (-r), skip prompts (-f) or combine both (-rf). |
| `ln file link` · `ln -s target link` | Create a hard link to the same inode or a symbolic link to a path (-s). |
| `file report` · `locate report` | Identify a file’s type or look up a path in a prebuilt index. |
| `find /home/john -name 'prefix*'` | Find files and directories under /home/john whose names start with prefix. |
| `find /home -type f -size +100M` | Find regular files (-type f) larger than 100 MiB under /home. |
| `diff -u a b` · `cmp a b` | Show line changes with context or report the first differing byte. |
| `mount /dev/sdb1 /mnt` · `umount /mnt` | Attach a filesystem at /mnt or detach it by mount point. |
| `/net/host/path` | Access a network export on systems with a /net automounter. |

| **Permissions & accounts** | Meaning |
|---|---|
| `#!/bin/sh` · `./script` | Choose /bin/sh on the first line of a script or run it from this directory. |
| `chmod +x script` · `chmod u+x script` | Add execute permission or limit the change to the owner (u). |
| `chmod 755 dir` | Set owner/group/others to rwx/r-x/r-x (add read 4, write 2, execute 1). |
| `chmod 644 file` · `chmod 777 file` | Give the owner rw and everyone else r (644), or everyone rwx (777). |
| `sudo -u alice cmd` · `whoami` | Run cmd as alice or print your current effective username. |
| `/etc/passwd` · `/etc/shadow` | Find account details in passwd and password hashes and expiry in shadow. |

| **Search & text processing** | Meaning |
|---|---|
| `cat file` · `cat > file` | Print a file or write typed input to a file until EOF (Ctrl+D on an empty line). |
| `more file` · `less file` | Page through text (less supports scrolling both ways, / to search, q to quit). |
| `head -n 5 file` · `tail -n 5 file` | Show the first or last five lines (default 10). |
| `tail -f app.log` | Show the last 10 lines, then display new lines as the file grows. |
| `tail -n 100 /var/log/messages` | Print the last 100 lines (some systems use /var/log/syslog or the system journal). |
| `grep -in 'fail' /var/log/auth.log` | Find matching log lines, ignoring case (-i) and showing line numbers (-n). |
| `grep -r 'TODO' .` · `grep -v 'ok' log` | Search directories recursively (-r) or select nonmatching lines (-v). |
| `grep -E 'cat\|dog' file` · `egrep` | Match cat or dog using extended regex (-E, formerly egrep). |
| `grep -Eo '[0-9]+' file` | Print only matching digit sequences (-o). |
| `cut -d '=' -f 2` · `cut -c 1-16` | Take field 2 separated by = or characters 1 through 16. |
| `tr 'aA' '4'` · `tr -d '\n'` | Map a and A to 4 or delete newline characters (-d). |
| `awk -F ',' '{print $2}' file` | Print the second field of each line using a comma as the separator. |
| `sed 's/old/new/g' file` | Print edited text with every match replaced (g), leaving the file unchanged. |
| `printf 'a\nb\n' \| xargs echo` | Turn input items into command arguments, here printing a b on one line. |

| **Archives & installation** | Meaning |
|---|---|
| `tar -cf a.tar dir` · `tar -tf a.tar` | Create (-c) or list (-t) an archive named by -f. |
| `tar -xvzf a.tar.gz` | Extract (-x), show names (-v) and use gzip (-z) or bzip2 (-j). |
| `tar -xkf a.tar` · `tar -cf a.tar -T f` | Keep existing files (-k), read names from a list (-T) or ask first (-w). |
| `gzip file` · `gzip -d file.gz` | Compress to .gz or decompress (-d), replacing the input by default. |
| `./configure` · `make` · `make install` | Configure the build, compile it, then install it on projects using this workflow. |

| **Help, disks & storage** | Meaning |
|---|---|
| `man 5 passwd` · `info ls` | Open section 5 of the manual (file formats) or read GNU Info documentation. |
| `which ssh` · `whereis ssh` | Find the executable on PATH or locate binaries, source and manual pages. |
| `df -h` · `du -sh dir` | Report space on filesystems (df) or a directory’s total disk usage (du -s). |
| `lsblk` · `lsblk -f` | List disks and partitions, adding filesystem types, labels and UUIDs with -f. |
| `sudo hdparm -i /dev/sda` | Show identification data the kernel recorded for a supported ATA drive. |
| `sudo hdparm -tT /dev/sda` | Benchmark device reads (-t) and reads from the system cache (-T). |
| `sudo badblocks -s /dev/sda` | Scan for unreadable blocks in the default read-only mode and show progress (-s). |

<div style="break-after: page"></div>

| **System information & hardware** | Meaning |
|---|---|
| `uname -a` · `uname -r` · `lsb_release -a` | Show system details, kernel release (-r) or Linux distribution and version. |
| `hostname` · `hostname -I` | Print the host name or list configured non-loopback IP addresses (-I). |
| `w` · `date` · `cal` | Show logged-in users and activity, current date and time or this month’s calendar. |
| `uptime` · `time cmd` | Show time since boot and load averages, or measure how long cmd takes. |
| `last reboot` | List past system reboots recorded in the login history. |
| `dmesg` | Read the kernel ring buffer for messages such as hardware detection and driver errors. |
| `cat /proc/cpuinfo` · `cat /proc/meminfo` | Read processor information or detailed memory statistics. |
| `free -h` · `free -m` · `free -g` | Show RAM and swap in human-readable units (-h), MiB (-m) or GiB (-g). |
| `ls -al /dev` · `cat /proc/devices` | List device files or show device types and major numbers in the kernel. |
| `lspci -tv` · `lsusb -tv` | Show PCI or USB devices in a tree (-t) with extra detail (-v). |
| `sudo dmidecode` | Read hardware information reported by the firmware via DMI/SMBIOS. |

| **Processes, jobs & monitoring** | Meaning |
|---|---|
| `ps` · `ps aux` · `ps -ef` | List your terminal processes or all processes with CPU/RAM (aux) or full details (-ef). |
| `ps -ef \| grep nginx` | Filter the process list for nginx (the grep command may also appear). |
| `top` · `htop` | Monitor and manage processes interactively, including CPU and memory use. |
| `mpstat 1` · `vmstat 1` · `iostat 1` | Report CPU, virtual memory or device I/O statistics at one-second intervals. |
| `lsof` · `lsof -u alice` | List open files and sockets visible to you, optionally limited to one user (-u). |
| `kill 1234` · `kill -9 1234` | Request termination (SIGTERM) or force it without cleanup (-9, SIGKILL). |
| `killall name` | Send SIGTERM to all permitted processes with that name on Linux. |
| `jobs -l` · `program &` · `echo $!` | List jobs with process IDs, start a background job or print its PID. |
| `fg %1` · `bg %1` | Bring job 1 to the foreground or resume it in the background. |
| `watch df -h` · `watch -n 1 df -h` | Refresh filesystem usage every two seconds by default or every second with -n 1. |

| **Shells, history & shortcuts** | Meaning |
|---|---|
| `bash` · `tcsh` · `chsh -s /bin/bash` | Start Bash or tcsh, or change your login shell to Bash. |
| `alias ll='ls -l'` · `clear` · `exit` | Define a Bash shortcut, clear the screen or leave the shell. |
| `set -x` · `set +x` · `read -s x` | Enable or disable Bash command tracing, or read input without echoing it. |
| `set x = 5` · `setenv X 5` | In tcsh, set a shell variable or an environment variable for child processes. |
| `x=$(cmd)` · `echo "$x"` · `export x` | Capture output, print its value or pass the variable to child processes. |
| `history` · `!42` · `!!` | List command history, rerun entry 42 or repeat the last command. |
| `!:2` · `!$` | Reuse argument 2 or the last argument of the previous command in Bash. |
| `Ctrl+C` · `Ctrl+Z` · `Ctrl+D` | Interrupt, suspend or signal end of input on an empty line (may exit the shell). |
| `Ctrl+R` · `Ctrl+W` · `Ctrl+U` | Search history backward, erase the previous word or erase to the line’s start. |

| **Pipes, redirection & control flow** | Meaning |
|---|---|
| `A \| B` · `cmd \| grep 'OK'` | Pipe A’s standard output to B’s input, here keeping lines containing OK. |
| `cmd > f` · `cmd >> f` · `cmd < f` | Overwrite f, append to f or read input from f. |
| `cmd 2> err` · `cmd > log 2>&1` | Send errors to err or send both output (1) and errors (2) to log. |
| `cmd >& log` · `cmd &> log` | In Bash, both forms redirect standard output and errors to the same file. |
| `A ; B` · `A && B` · `A \|\| B` | Run B after A regardless of status, only on success (0) or only on failure. |
| `while ! cmd; do sleep 3; done` | Negate the exit status with ! and retry every three seconds until cmd succeeds. |

| **SSH & networking** | Meaning |
|---|---|
| `ssh -p 2222 user@host cmd` | Run cmd on SSH port 2222 (default 22) or omit cmd for an interactive shell. |
| `scp -P 2222 -r dir user@host:/tmp/` | Copy a directory recursively over SSH with uppercase -P for the port. |
| `ssh -L 13389:pc:3389 proxy` | Forward local port 13389 through proxy to RDP port 3389 on pc. |
| `ssh -D 1080 proxy` | Start a local SOCKS proxy on port 1080 over SSH. |
| `ssh-keygen -t ed25519 -a 100` | Generate an Ed25519 key pair (-t) with 100 passphrase derivation rounds (-a). |
| `ssh-keygen -f key -C "label"` | Choose the private key filename (-f) and attach a comment (-C). |
| `ssh-add ~/.ssh/id_ed25519` | Load a private key into the local agent (the .pub file is public). |
| `ssh-copy-id user@host` | Install your public key in the remote account’s authorized_keys. |
| `~/.ssh/known_hosts` | Store known server keys so SSH can detect identity changes. |
| `tcpdump -i eth0 'port 80'` | Show packets on eth0 to or from port 80, or omit the filter for all captured traffic. |
| `ping -c 4 host` · `telnet host 23` | Send four ICMP echo requests or open an unencrypted Telnet connection. |
| `nslookup host` · `dig +short host` | Query DNS records or show a concise DNS answer. |
| `dig -x 192.0.2.1` · `whois example.org` | Look up a name from an IP address or query domain registration details. |
| `wget -c URL` · `wget -r URL` | Resume a download (-c) or retrieve linked pages recursively (-r). |
| `curl -s URL` · `curl -o file URL` | Fetch a URL quietly (-s) or save its response to a file (-o). |

| **OpenNebula & Docker** | Meaning |
|---|---|
| `onetemplate instantiate NAME` | Create a virtual machine from a template. |
| `onevm show ID` | Display the VM’s state, resources and network details. |
| `ONE_XMLRPC` · `~/.one/one_auth` | Set the API endpoint with ONE_XMLRPC and store credentials in one_auth. |
| `docker ps` · `docker ps -a` | List running containers or include stopped ones (-a). |
| `docker ps -q --filter status=exited` | Return only the IDs of exited containers. |
| `docker rm -v ID` | Remove a stopped container and its anonymous volumes. |
| `docker images -aq` | List all local images (-a) by ID only (-q). |
| `docker image rm ID` · `docker rmi ID` | Remove an image by name or ID with either form (-f forces removal). |
Nybble - half of a byte (4 bits or 1 hex).

# IPv6 address types and prefixes

Match the leading bits. If two rows match, use the more specific one. IPv4 entries show similar uses.

| IPv6 prefix | Closest IPv4 match | Type and purpose |
|---|---|---|
| `::/128` | `0.0.0.0` | **Unspecified** — A host can use this as its source before it has an address. |
| `::1/128` | `127.0.0.1` | **Loopback** — Traffic stays on this host, as in ping -6 ::1. |
| `fe80::/10` | `169.254.0.0/16` | **Link-local unicast** — Works on one link only. Routers never forward it to another link. |
| `fc00::/7` | `10.0.0.0/8`<br>`172.16.0.0/12`<br>`192.168.0.0/16` | **Unique local (ULA)** — Used inside private networks. Locally generated addresses start with fd and can cross internal routers. |
| `2000::/3` | Public IPv4 | **Global unicast** — Usually a public address starting with 2 or 3. Check for narrower special-purpose blocks below. |
| `ff00::/8` | `224.0.0.0/4` | **Multicast** — One destination reaches a group. For example, ff02::1 targets all IPv6 nodes on this link. |
| `::ffff:0:0/96` | None | **IPv4-mapped IPv6** — Software represents an IPv4 peer as an IPv6 address, as in ::ffff:192.0.2.47. |
| `64:ff9b::/96` | None | **NAT64** — A translator uses this well-known prefix to let IPv6 clients reach IPv4 destinations. |
| `2001:db8::/32`<br>`3fff::/20` | `192.0.2.0/24`<br>`198.51.100.0/24`<br>`203.0.113.0/24` | **Documentation** — Reserved for examples in textbooks, diagrams and configuration guides. |
| `2001:2::/48` | `198.18.0.0/15` | **Benchmarking** — Used to measure network performance in controlled tests. |
| `2001:0::/32` | None | **Teredo** — Carries IPv6 inside UDP over IPv4 to pass through NAT devices. |
| `2002::/16` | None | **6to4** — A legacy tunnel embeds the gateway’s IPv4 address in the next 32 bits. |
| `2001:10::/28`<br>`2001:20::/28` | None | **ORCHID and ORCHIDv2** — Identifiers for hosts or other entities. The first block is retired and the second is its replacement. |

## How to read a prefix

| Example              | Meaning                                                                                                           |
| -------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `128 bits`           | An IPv6 address has eight groups of 16 bits. Each hex digit is 4 bits. Expand :: with zero groups.                |
| `/n`                 | Compare the first n bits. A /128 matches one address, a /64 fixes four groups and /0 matches all.                 |
| `ff00::/8`           | Only the first 8 bits (ff) must match, so ff02::1 is multicast even though it starts with ff02.                   |
| `fc00::/7`           | Both fc (11111100) and fd (11111101) share the first 7 bits. For example, fd12:3456::1 is a unique local address. |
| `2000::/3`           | The first 3 bits are 001. Both 2 (0010) and 3 (0011) start with those bits, so either first digit fits.           |
| `2001:db8:8:4::2/64` | The subnet is 2001:db8:8:4::/64. Its first 32 bits match 2001:db8::/32, so it is a documentation address.         |
| `Anycast`            | Uses unicast addresses. Routing sends traffic to one of several hosts, so the prefix alone cannot identify it.    |

# ASNs

- **ISP (Internet Service Provider)** – an organization providing Internet connectivity.
- **AS (Autonomous System)** – a collection of IP networks operating under a common routing policy.
- **ASN (Autonomous System Number)** – a number identifying an autonomous system.
- **IP prefix** – a range of IP addresses that can be announced by an AS.

AS (Autonomous System) - is a single entity that administers a set of public and private routers (and other hardware, like, switches, servers). Our requests pass through those routers when going from point A to point B.

ASN ranges:
- Initially 16-bit (2-byte) numbers. Range: 1 - 65535
- From 2007 switched to 32-bit (4-byte) numbers. Range: 65536 - 4'294'967'295

ASN range purposes:
- `0` - reserved
- `1-65534` - Original 16-bit space, including special-purpose ranges
- `64496-64511` - Documentation and examples
- `64512-65534` - Private use
- `65535` - Reserved
- `65536-65551` - Documentation and examples
- `4200000000-4294967294` - Private use
- `4294967295`- Reserved

AS Numbers are:
- Public - always unique. Identify agencies that administer the AS
- Private (64512 - 65534) - rarely used, essentially an implementation detail

To register an ASN you need to submit an application to Regional Internet Registries (RIRs):
- RIPE NCC (Europe, Middle East, Central Asia)
- ARIN (North America, Caribbean)
- APNIC (Asia-Pacific)
- AFRINIC (Africa)
- LACNIC (Latin America, Caribbean)

IP address allocation:
1. IANA (Internet Assigned Numbers Authority)
2. RIR (Regional Internet Registry)
3. ISP/LIR (Internet Service Provider/Local Internet Registry)
4. Customer

Types of AS:
1. Stub ASN - self-servicing AS. They provide no transit, no traffic passes through them. They also connect to ISP upstream.
![[Pasted image 20261229133255.png]]
2. Multihomed ASN - doesn't provide transit, doesn't contribute to overall internet communication. Usually provided for larger companies (as compared to Stub AS). Connects to multiple ISPs.
![[Pasted image 20261229133651.png]]
3. Transit AS - provides internet transit for a pay. Usually ISPs or bigger cloud companies such as AWS or Google. 

ASNs connect together using BGP (Border Gateway Protocol):
- eBGP - external BGP. Connects different AS together for transit.
- iBGP - communication within one AS

BGP uses `AS_PATH` that looks like `789 456 123`. Which means `AS789 -> AS456 -> AS123`.
Also `NEXT_HOP` is used

## Border Gateway Protocol (BGP)
It is policy-based path-vector routing protocol operating over TCP port 179. Routes packets between ASs.

It uses path vector protocol (alternative is link-stake protocol, when a single node knows the whole layout of the network). Distance-vector protocol is only concerned with passing packet to next (closest) node.

BGP selects the "best" path that is:
- Shortest path
- If that path meets the policy (for example, a plane avoids certain airspaces even if it is the shortest path).

## Practical ASN

Questions that different layers answer:

| Concept       | Question it answers                                               | Example for `154.18.197.35`        |
| ------------- | ----------------------------------------------------------------- | ---------------------------------- |
| IP allocation | which organization received this address space?                   | `154.18.0.0/16` Cogent             |
| IP assignment | which customer or organization was assigned a particular portion? | `154.18.196.0/23` Ping Networks PH |
| Original ASN  | Which AS currently originates the route?                          | `AS142271`                         |
| BGP prefix    | Which advertised network contains this IP?                        | `154.18.197.0/24`                  |
| Geolocation   | Where might the IP currently be used?                             | US                                 |
| Clocking CIDR | Which addresses should our firewall block?                        | -                                  |

ASN lookup commands:

| Command            | Meaning                                                                     |
| ------------------ | --------------------------------------------------------------------------- |
| `asn -n IP`        | ASN, BGP prefix, organization, country and reputation without path tracing. |
| `asn AS123`        | AS information and announced prefixes.                                      |
| `whois IP`         | Address allocation and registration information.                            |
| `dig -x IP +short` | Reverse DNS lookup (PTR record).                                            |
**WHOIS fields:** `inetnum` - allocated range, `netname` - network name, `org` - organization, `origin` - origin ASN, `route` - registered prefix, `abuse-c` - abuse contact.

### CIDR (Classless Inter-Domain Routing) & blocking

IPv4 address count = `2^(32-prefix length)`

| CIDR | /32 | /30 | /28 | /26 | /24 | /20  | /16   |
| ---- | --- | --- | --- | --- | --- | ---- | ----- |
| IPs  | 1   | 4   | 16  | 64  | 256 | 4096 | 65536 |

- **Longest prefix match** - most specific matching route wins (`/24` over `/16`).
- Block smallest justified range. Single IP `/32` (IPv6 `/128`), widespread subnet abuse may justify `/24`.
- Consider report count, recency, independent sources, abusive neighbors and collateral damage.
- Same ASN/country doesn't imply same attacker. WHOIS contacts aren't necessarily IP users.

### BGP security

- **BGP hijacking** – unauthorized prefix announcement, potentially redirecting traffic.
- **Route leak** – propagation of routes beyond intended routing policy.
- **RPKI** – verifies whether an ASN is authorized to announce a prefix using Route Origin Authorizations (ROAs). States: Valid, Invalid, NotFound.

# TLP (Traffic Light Protocol) v2.0
Used to indicate the sharing boundaries to be applied by the recipients
**FIRST (Forum of Incident Response and Security Teams)** is an international cybersecurity organization, which defines how sensitive information may be shared and with whom.

- `TLP:RED` - Individual recipients only (e.g. meeting attendees). No further disclosure due to significant risks to privacy, reputation or operations.
- `TLP:AMBER+STRICT` - Sharing restricted to members of the recipient’s own organization, strictly on a need-to-know basis.
- `TLP:AMBER` - Sharing permitted within the recipient’s organization and its clients, only on a need-to-know basis to protect them and prevent further harm.
- `TLP:GREEN` - Sharing permitted with peers and partner organizations within the community, but never through public channels. Defaults to the cybersecurity/defense community if unspecified.
- `TLP:CLEAR` - Information carries minimal or no foreseeable risk of misuse. May be shared publicly without restriction, subject to standard copyright rules.

# Threat Intelligence (TI)
| Abbreviation | Meaning                                                                                                         |
| ------------ | --------------------------------------------------------------------------------------------------------------- |
| CTI          | Cyber Threat Intelligence - analyzed threat information used for detection, prevention and adversary emulation. |
| IOC          | Indicator of Compromise - observable evidence of compromise, e.g. IPs, domains, file hashes, registry entries.  |
| TTP          | Tactics, Techniques and Procedures - describes adversary behaviour.                                             |
| APT          | Advanced Persistent Threat - sophisticated adversary maintaining long-term access to a target.                  |
| ISAC         | Information Sharing and Analysis Center - organization sharing threat intelligence within a sector.             |
| CERT         | Computer Emergency Response Team                                                                                |
| RRT          | Rapid Reaction Team                                                                                             |
| C2 / C&C     | Command and Control - communication with compromised systems.                                                   |

**TTP breakdown:**
- **Tactic** – WHY? Goal (Credential Access).
- **Technique** – HOW? Method (Keylogging).
- **Procedure** – Specific implementation of a technique by an adversary.
IOCs are generally easier for attackers to change than TTPs.

### Frameworks
- **MITRE ATT&CK** (Adversarial Tactics, Techniques and Common Knowledge) - knowledge base categorizing adversary behavior. Navigator visualizes mapped techniques.
- **TIBER-EU** - Threat Intelligence-Based Ethical Red Teaming, European framework for testing cyber resilience.
- **OST Map** - visualizes relationships between threat actors and TTPs.
- **TTP mapping** - assigning known adversary techniques to attack phases for detection or adversary emulation.

### Lockheed Martin Cyber Kill Chain

| Phase                    | Purpose / example                             |
| ------------------------ | --------------------------------------------- |
| 1. Reconnaissance        | Gather information about target.              |
| 2. Weaponization         | Prepare malicious payload.                    |
| 3. Delivery              | Deliver payload, e.g. phishing email.         |
| 4. Exploitation          | Trigger vulnerability or malicious execution. |
| 5. Installation          | Establish foothold and persistence.           |
| 6. Command & Control     | Communicate with compromised systems.         |
| 7. Actions on Objectives | Achieve goal, e.g. data exfiltration.         |

**Kill Chain** describes attack stages chronologically. **MITRE ATT&CK** categorizes adversary behaviour without requiring a fixed sequence.

## Reconnaissance
**Reconnaissance** – gathering information about a target to understand its infrastructure, technologies and potential attack surface.

**OSINT (Open-Source Intelligence)** – intelligence derived from publicly available information.

|Type|Description|
|---|---|
|Passive|No interaction with target infrastructure. Uses existing third-party data, archives and public records.|
|Semi-passive|Third-party services perform checks against the target on your behalf (lecturer's terminology).|
|Active|Direct interaction with target infrastructure, e.g. port scanning. Potentially detectable and logged.|
DNS and email infrastructure:

|Record|Purpose|
|---|---|
|**A / AAAA**|Maps a domain name to an IPv4 (A) or IPv6 (AAAA) address. Tells your computer which IP address to connect to when visiting a website.|
|**CNAME**|Canonical Name – creates an alias for another domain name. For example, `shop.example.com` points to `example.com`, allowing both to share the same destination without duplicating IP records.|
|**MX**|Mail Exchange – specifies which mail servers receive emails addressed to the domain (e.g. `user@example.com`). Multiple servers can be specified for redundancy, with lower priority numbers tried first.|
|**NS**|Name Server – specifies which DNS servers are responsible for providing the official (authoritative) DNS records of a domain. Can reveal which DNS provider an organization uses.|
|**TXT**|Text Record – stores arbitrary text associated with a domain. Commonly used to prove domain ownership to third-party services and publish email security policies.|
|**SPF**|Sender Policy Framework – lists servers authorized to send emails on behalf of a domain. Receiving servers check whether the sender's IP is authorized by the envelope sender's domain.|
|**DKIM**|DomainKeys Identified Mail – outgoing emails are digitally signed using a private key. The recipient retrieves the public key from DNS to verify the signature and detect modifications to signed content.|
|**DMARC**|Domain-based Message Authentication, Reporting and Conformance – checks whether SPF or DKIM passes and aligns with the visible sender's domain. Specifies what to do on failure: `none` (monitor), `quarantine` (spam folder), `reject` (refuse delivery).|
Stopped at "analyze HTTP headers"