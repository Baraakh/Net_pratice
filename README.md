*This project has been created as part of the 42 curriculum by bkhilo.*

# NetPractice

## Description

NetPractice is a practical introduction to computer networking. Its goal is to
understand how TCP/IP addressing works by repairing small networks that do not
function properly.

The project has 10 levels. Each one displays a simulated network diagram in the
browser, with one or more goals such as "host A needs to communicate with host
B". To complete a level, the editable IP addresses, subnet masks and routes must
be corrected until every goal is reached.

This repository contains my exported configuration for each level.

## Instructions

There is nothing to compile. You need a web browser, and Python 3 if you start
the server manually.

### Run the training interface

The interface is not included in this repository. It is provided on the
project's page on the 42 intranet.

1. Download the file attached to the project's page and extract it.
2. From the extracted folder, run the script, which starts a local web server
   and opens the browser:

   ```bash
   ./run.sh
   ```

3. If the script does not work, start the server manually:

   ```bash
   python3 -m http.server 49242
   ```

   Then open <http://localhost:49242>. Any other free port also works.

4. In the **Training** tab, enter your intranet login and click **Start!**. The
   **Evaluation** tab generates a random configuration instead.

### Solve a level

1. Read the goals at the top of the page.
2. Edit the unshaded fields; the shaded ones are fixed.
3. Click **Check again** to test the configuration.
4. If a goal fails, read the logs at the bottom of the page. They show where the
   packet stopped, for example because of a missing route or an invalid IP.

### Export a configuration

Once a level is solved, click **Get my config** to download its configuration
file **before** clicking **Next level**. Then place the file at the root of this
repository.

### Submission details

- **10 exported configuration files, one per level, must be placed at the root
  of the repository**: `level1.json` to `level10.json`.
- The login must be entered in the interface before exporting the files.
- During the defense, three random levels must be solved in a limited time.
  External tools are not allowed, except a simple calculator such as `bc`.

## Resources

### Networking concepts studied

- **TCP/IP addressing**: an IPv4 address is a 32-bit number, split into a
  network part and a host part. Two interfaces on the same network need
  different addresses.
- **Subnet masks**: the mask defines which bits belong to the network part. For
  example, `255.255.255.192` is `/26`: 64 addresses, of which 62 are usable by
  hosts, because the first is the network address and the last is the broadcast
  address.
- **Default gateways**: the router address a device sends packets to when no
  more specific route matches. It must be directly reachable from the device.
- **Routing tables**: each route associates a destination network with a next
  hop. `0.0.0.0/0` (or `default`) matches every destination. Replies need a
  valid route back too.
- **Routers and switches**: a switch connects devices within one network, while
  a router connects different networks and has one interface in each. The
  networks on a router's interfaces must not overlap.
- **Private and public addresses**: `10.0.0.0/8`, `172.16.0.0/12` and
  `192.168.0.0/16` are reserved for private networks and are not routed on the
  Internet.
- **OSI layers**: a 7-layer model of network communication. Switches work
  mainly at layer 2 (data link), while IP addressing and routing belong to
  layer 3 (network).

### References

- [RFC 791 - Internet Protocol](https://www.rfc-editor.org/rfc/rfc791)
- [RFC 950 - Internet Standard Subnetting Procedure](https://www.rfc-editor.org/rfc/rfc950)
- [RFC 1918 - Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918)
- [RFC 4632 - Classless Inter-domain Routing (CIDR)](https://www.rfc-editor.org/rfc/rfc4632)
- [Cloudflare - What is the OSI model?](https://www.cloudflare.com/learning/ddos/glossary/open-systems-interconnection-model-osi/)
- [Cloudflare - What is a subnet?](https://www.cloudflare.com/learning/network-layer/what-is-a-subnet/)
- [Wikipedia - Default gateway](https://en.wikipedia.org/wiki/Default_gateway)
