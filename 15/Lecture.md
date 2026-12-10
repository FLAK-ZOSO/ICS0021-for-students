# Linux Administration - Week 15

## Services

Here we ask the class to make examples of IT services.

- Web
- databases
- DNS
- DHCP
- LDAP
- Kerberos
- NAS
- SSH
- ...

We will focus on Web and databases.

### Web servers

What Web servers do.

- process source code
- serving Web pages
- serving file tree explorer
- serving certificates
- listening for incoming connections
- load balancing
- serving as reverse proxy
- mention common vulnerabilities/attacks to the server (path traversal, SSRF, DoS, RCE)

We will see the configuration in the practice session.

### Databases

What databases do.

- store information
- support CRUD operations (for relational MySQL-like databases)
- AAA for users

The configuration is given as an hometask after the practice session, just following straightforward documentation.

## Containers

- at what layer of the tech stack the virtualization for a container lives (i.e. uses the host kernel, lives as a single process, emulates all the rest)
  - make sure to compare to a VM
- what is the original point of containers: reproducible environment without dependencies
- images -> containers
- internal networking
- explain what Docker compose (multiple services to compose an application) does
- explain what Kubernetes/Docker Swarm (orchestration) does
- mention security risks (Docker runs them as root, but for example Podman doesn't) like [these](https://security.stackexchange.com/questions/169642/is-docker-more-secure-than-vms-or-bare-metal?noredirect=1&lq=1) and [these](https://security.stackexchange.com/questions/152978/is-it-possible-to-escalate-privileges-and-escaping-from-a-docker-container)

If time is left, we do Q&A before the exam.

---

## [Practice session](./Practice.md)
