# Christopher W Hull

LA PORTE, INDIANA | UNITED STATES
[christopherwhull@hotmail.com](mailto:christopherwhull@hotmail.com) | 219 613 3785
[www.christopherwhull.com](http://www.christopherwhull.com/)

## Network Architecture & Engineering — F5 Subject Matter Expert

## Executive Technical Summary

Senior Network Architect and F5 Subject Matter Expert with 30+ years of hands-on experience architecting, deploying, and operating enterprise-scale infrastructure in highly regulated environments (financial services, healthcare, manufacturing). Proven track record of leading large-scale technical transformations including platform migrations (Appliance → VIPRION → VELOS), automation adoption (Ansible/Terraform IaC), and zero-downtime security modernization initiatives. Direct CIO-level engagement in architectural decision-making, budget planning, and strategic technology roadmaps.

**Architecture Scale:** Managed environments supporting 10,000+ servers, 2,000+ virtual IPs across 35+ load balancer clusters, 8,000+ network devices globally, and 200+ international sites with downtime costs exceeding tens of thousands of dollars per minute.

**Technical Leadership:** Led cross-functional teams of 20+ engineers, established automation standards integrating multiple sources of truth (Infoblox DDI, Cisco ISE, SolarWinds, DHCP/DNS), pioneered AI-assisted development workflows for infrastructure code, and drove enterprise adoption of DevOps practices in traditionally change-averse environments.

## Technical Competencies & Architecture Expertise

### F5 Load Balancing & Application Delivery

- **Platform Architecture:** Complete lifecycle management from physical appliances through VIPRION chassis to VELOS modular architecture; designed and executed multi-generation migrations across 3 data centers with zero business impact
- **Modules & Features:** Expert-level implementation of LTM (Local Traffic Manager), GTM/DNS (Global Traffic Manager), ASM/Advanced WAF (Web Application Firewall), APM (Access Policy Manager with dynamic ACLs based on identity), AAM (Application Acceleration Manager)
- **Remote Access (APM/VPN):** F5 APM SSL VPN design and operation: endpoint posture checking (OS, antivirus, firewall, and domain membership checks), BIG-IP Edge Client setup and rollout, Active Directory integration for authentication and group-based access policies, and identity-based Layer 4/7 access control
- **High Availability:** Active-active and active-standby HA pair configurations, GTM-based GSLB (Global Server Load Balancing) with health monitoring, sub-second failover mechanisms, 99.99% uptime SLA achievement
- **Automation & Orchestration:** AS3 (Application Services 3) declarative configuration, Declarative Onboarding (DO), TMSH scripting for bulk operations, BIG-IQ centralized management for 35+ device clusters
- **Custom Development:** iRules development for complex traffic steering and content manipulation, iApps template creation for standardized application deployments, REST API integration for CI/CD pipelines
- **Performance Optimization:** SSL/TLS offload at scale, HTTP/2 and QUIC protocol support, RAM caching strategies, traffic compression, connection pooling, OneConnect profiles
- **Migration Expertise:** Cisco ACE → F5 conversion scripting and validation, Cisco 4700 → F5 migration planning, NetScaler interoperability and hybrid environments

### Cisco Data Center & Campus Architecture

- **ACI Fabric Design:** Multi-tenant architecture (Tenants/VRFs/Bridge Domains/EPGs), contract-based microsegmentation, L3Out for external connectivity, EVPN/VXLAN overlay networks, Multi-Site Orchestrator for geographically distributed fabrics, Remote Leaf deployments
- **Automation Interfaces:** YANG data models, NETCONF/RESTCONF API integration with Ansible, ACI Cobra SDK for Python-based automation, Terraform ACI provider for infrastructure-as-code
- **Nexus Platforms:** Nexus 7000 (Fab1/Fab2 supervisors), Nexus 5000/6000, Nexus 2000 FEX, Nexus 9000 (ACI spine/leaf and standalone NX-OS), VDC (Virtual Device Context) segmentation
- **Routing Protocols:** iBGP/eBGP for security zone isolation and WAN connectivity, OSPF multi-area designs, EIGRP named mode, route filtering and policy-based routing, VRF-Lite and MPLS Layer 3 VPN
- **Multicast & Video Transport:** IP multicast design and troubleshooting (PIM, IGMP), carrier video head-end and multicast distribution for 200k subscribers, Cisco CDS and SeaChange VOD
- **Identity & Access:** Cisco ISE (Identity Services Engine) 2.x through 3.x, 802.1X/MAB authentication, TrustSec/SGT tagging, pxGrid integration with firewalls and SIEM, profiling engines, TACACS+ device administration, EAP-TLS certificate-based authentication, PKI integration

### Wireless Infrastructure

- **Enterprise Deployments:** End-to-end campus and branch wireless implementations; site surveys, RF planning/validation, coverage analysis, spectrum management
- **Controller Platforms:** Cisco WLC (Wireless LAN Controller) 5500/8500 series, Cisco Catalyst 9800, Aruba Controllers, Meraki cloud-managed, Mist AI-driven wireless
- **Captive Portals:** Guest and business network AUP sign-off workflows, client device qualification agents, integration with Beambox/Cisco/Aruba portal engines, SSO integration (wired and wireless clients)
- **Integration:** NAC integration with Cisco ISE, dynamic VLAN assignment, AAA/RADIUS backend, LWAP (Lightweight Access Point Protocol) tunneling

### Security & Compliance Architecture

- **Firewall Platforms:** Cisco ASA (all models, multi-context mode), Checkpoint (SmartCenter, Quantum Maestro), Palo Alto NGFW, Juniper SRX, Cisco FWSM blade
- **Policy Management:** Tufin/SecureTrack policy orchestration, FireMon Policy Planner automation, entire lifecycle management (design, implementation, audit, decommission)
- **Compliance Frameworks:** PCI-DSS (Payment Card Industry Data Security Standard), HIPAA, DOE/DOD requirements, FedRAMP cloud security, NIST/ISO alignment
- **TLS/Cipher Enforcement:** Enterprise-wide TLS 1.0/1.1 elimination under federal mandate, cipher suite hardening, certificate lifecycle management, PKI infrastructure
- **DMZ Architecture:** Multi-tier DMZ segmentation, application-specific security zones, microsegmentation strategies, zero-trust network principles

### Automation, DevOps & Infrastructure-as-Code

- **Ansible:** Playbook development for F5, Cisco ACI, ISE, and firewall automation; Ansible Tower/AWX for centralized orchestration; custom module development; dynamic inventory from multiple sources of truth
- **Terraform:** Provider usage for F5 (AS3/DO), Cisco ACI, Infoblox, cloud platforms (Azure); state management and remote backends; workspace strategies for environment separation
- **CI/CD Integration:** GitLab/GitHub Actions pipelines, automated linting (ansible-lint, tflint), validation testing, drift detection, automated rollback procedures
- **Scripting:** Python (network automation libraries: netmiko, NAPALM, paramiko), Perl, PowerShell, Bash; REST API consumption and development
- **AI-Assisted Development:** Developing with AI toolsets since 2024, including AI-assisted coding in VS Code with GitHub Copilot, Claude and Claude Code, Google Gemini, and Ansible, for accelerated code generation; established validation and peer review workflows; developed policies for responsible AI use in infrastructure automation
- **Multi-Source Truth Integration:** Automated synchronization between Infoblox DDI, Cisco ISE identity stores, SolarWinds CMDB, DNS/DHCP systems, and network device configurations
- **Version Control:** Git workflows (feature branching, pull requests, code reviews), GitOps principles, infrastructure change management

### VoIP & Unified Communications

- **Platforms:** Cisco Unified Communications Manager (CUCM) 2.x through 12.5, Webex Calling, Microsoft Teams (enterprise deployment), Avaya Communication Manager
- **Gateway Integration:** PSTN/POTS breakout, SIP trunking, MGCP and H.323 protocols, survivability and SRST
- **QoS:** End-to-end QoS design for voice and video, DSCP marking and trust boundaries, LLQ (Low Latency Queuing), call admission control
- **Monitoring:** NETSCOUT nGeniusOne for VoIP troubleshooting, Microsoft Teams Call Quality Dashboard, packet-level analysis with Wireshark

### Monitoring, Observability & Analytics

- **Network Performance Monitoring:** NETSCOUT nGeniusOne/InfiniStream (2005-2023), SolarWinds Orion NPM, Nagios, Cacti, Zabbix
- **Monitoring & ITSM:** SolarWinds (NPM/NCM) to ServiceNow integration, CMDB inventory audit and governance
- **Packet Capture:** Gigamon network TAPs and aggregation (HD8, HD4, 2404, GigaVUE), SPAN/RSPAN configuration, Wireshark/tcpdump expert-level analysis
- **Log Management:** ELK Stack (Elasticsearch, Logstash, Kibana) for network device logs, syslog aggregation, custom dashboards for operations teams
- **Application Performance:** EMC Smarts for service impact analysis, F5 iHealth diagnostics, application flow mapping
- **NetFlow/sFlow:** Traffic analysis, bandwidth monitoring, anomaly detection, security threat identification

### Enterprise Leadership & Operations

- **Change Management:** ITIL-aligned processes, change advisory board participation, risk assessment and mitigation strategies, rollback planning
- **24/7/365 Operations:** On-call escalation as final technical authority during enterprise outages, incident command and crisis management, post-incident reviews
- **Vendor Management:** Direct engagement with Cisco, F5, Checkpoint, Microsoft TAC/Professional Services; contract negotiation and SOW development; escalation management for critical issues
- **Team Development:** Mentorship of junior to senior engineers, technical training program development, interview and hiring responsibilities, performance management
- **Documentation:** Architecture runbooks, design documents, as-built diagrams (Visio/Lucidchart), SOPs (Standard Operating Procedures), knowledge base articles
- **Standards Development:** Configuration baselines, naming conventions, NIST/ISO compliance frameworks, security policy templates, code review processes

## Professional Experience

### SolarWinds, F5 & CMDB Subject Matter Expert

*Rolls-Royce North America (via 22nd Networks) | Sept 2026 – Current*

- **Return Engagement:** Rehired to the Rolls-Royce account as SME for SolarWinds monitoring, the F5 platform, and the CMDB, building on a prior engagement (2024–2025).
- **SolarWinds–ServiceNow Integration:** Integrate SolarWinds monitoring with ServiceNow to keep the CMDB and incident workflows in sync with live network data.
- **Inventory Audit:** Audit network and F5 inventory against the CMDB to find and correct gaps and stale records.
- **F5 Upgrade Automation:** Automate F5 BIG-IP upgrades through BIG-IQ to reduce manual effort and change risk.
- **Change Governance & Validation:** Help Rolls-Royce IT build effective pre- and post-change testing so changes are verified before and after cutover.

### Network Architecture Consultant

*Self-employed | May 2025 – Sept 2026*

- **Wireless Modernization:** Led a Cisco wireless upgrade of 2,200 access points for NIPSCO (Northern Indiana Public Service Company).
- **F5 Consulting:** F5 automation and upgrades for client environments.
- **NETSCOUT Consulting:** NETSCOUT deployment and performance monitoring engagements.

### NETSCOUT & F5 SME / Consultant

*CDW Enterprise Consulting | Aug 2025 – Feb 2026*

- **Product SME Consulting:** Provided subject matter expertise to enterprise clients for NETSCOUT nGeniusOne and F5 BIG-IP platforms; conducted architecture reviews, capacity planning, and optimization recommendations
- **Pre-Sales Engineering:** Developed Statements of Work (SOW) and Bills of Materials (BOM) for client engagements; solution architecture and sizing; proof-of-concept design and validation
- **Peer Supervision:** Reviewed and approved SOWs/BOMs created by consulting peers; ensured technical accuracy and alignment with client requirements and CDW capabilities

### Sr. Network Engineer, F5 Subject Matter Expert

*Rolls-Royce North America / British Telecom Federal (via Insight Global) | July 2024 – March 2025*

#### FedRAMP Hybrid Cloud Environment

- **Multi-Vendor Platform Operations:** Design, deployment, and operations for Cisco (wired/wireless/ISE), F5 (hardware and software), Checkpoint firewalls, Microsoft/Cloud DNS in FedRAMP-compliant environment
- **Branch Office Deployments:** Coordinated with client teams and vendors on branch builds integrating MPLS, DIA circuits, and cloud connectivity; standardized deployment templates and validation procedures
- **F5 Journey Migrations:** Executed F5 BIG-IP updates following journey methodology; hardware refreshes from legacy appliances to r-Series; software upgrades with comprehensive pre/post validation

#### Cloud-Native Automation

- **API-Driven Infrastructure:** Developed REST API integrations for cloud DNS provisioning, web server deployments, and F5 configuration management; implemented CI/CD pipelines for infrastructure changes
- **AI-Assisted Development:** Pioneered use of Claude (Anthropic) for generating outline code for Ansible playbooks, Python scripts, and C# applications; established validation workflows including linting, testing, and peer review before production deployment
- **Multi-Source Truth Integration:** Built automation bridging databases to Ansible, Python, Perl, and C# workflows; integrated DNS, DHCP, ISE identity data, SolarWinds CMDB, and live Cisco device APIs as authoritative sources

#### Compliance & Documentation

- **Audit Readiness:** Heavy focus on documentation for FedRAMP and internal audit requirements; maintained architecture diagrams, configuration baselines, and change records
- **IT Change Governance:** Applied change governance to F5, Cisco, and firewall work in a FedRAMP environment: CAB approval, and pre- and post-change validation.
- **Laptop Deployment:** Member of the enterprise laptop deployment development team, working with desktop engineering to package, test, and roll out the F5 BIG-IP Edge Client and VPN configuration to enterprise laptops.
- **Design Documentation:** Prepared, edited, and reviewed architecture impact assessments (AIAs) and low-level designs (LLDs), authoring the DMZ, network, and load-balancing architecture in each LLD, along with change designs and implementation runbooks.
- **Firewall Policy Management:** Conducted Checkpoint firewall policy audits; identified redundant/obsolete rules; documented security posture and recommended hardening measures

### Sr. Network Engineer (Contractor)

*Advocate Aurora Health (via HireTalent) | June 2024 – July 2024*

- **F5 & NetScaler Platform Engineering:** Designated architect for load balancing platforms in large healthcare system; evaluated and recommended strategic direction for F5 vs. Citrix NetScaler footprint
- **BIG-IQ Orchestration:** Designed BIG-IQ management architecture for 20+ BIG-IP devices; automated device onboarding and configuration synchronization
- **AppViewX Integration:** Implemented AppViewX ADC+ for certificate lifecycle management and multi-vendor ADC orchestration; integrated with enterprise PKI and ServiceNow CMDB

### Sr. Network Engineer, Transport Security Policy Engineering

*H3Technologies / Verizon (Contractor) | Sept 2023 – Jan 2024*

#### FireMon Policy Automation

- **Legacy Workflow Modernization:** Analyzed legacy ticket-based firewall change process requiring manual site visits; designed and implemented automated workflow using FireMon Policy Planner, Python, Node.js, and JavaScript
- **Technology Stack:** Ubuntu Server, MySQL database for state management, ELK Stack (Elasticsearch, Logstash, Kibana) for logging and dashboarding; eliminated dozens of manual site visits per week
- **Quantifiable Impact:** Reduced firewall change processing time from hours/days to minutes; freed engineering resources for strategic projects; improved audit trail and compliance

#### Enterprise IaC Adoption

- **Training Program Revision:** Rewrote training curriculum to incorporate lightweight automation (Python scripting, basic Ansible); prepared enterprise for HashiCorp Terraform and Ansible Tower adoption
- **Standards Development:** Created coding standards, Git workflows, and CI/CD pipeline templates for network automation; established peer review process

#### Vendor Escalation Management

- **TAC Liaison:** Served as escalation point for Cisco, F5, Palo Alto, and Riverbed TAC interactions; ensured timely and effective resolution of critical issues affecting operations
- **F5 BIG-IQ Expertise:** Provided advanced troubleshooting for BIG-IQ management platform; designed backup/recovery procedures and high-availability configurations

### Vice President – Network Applications Engineering, F5 Subject Matter Expert

*The Northern Trust | April 2015 – Aug 2023*
**Environment Scale:** Large financial institution with 10,000+ servers, 2,000+ virtual IPs (WIDEIPs), 35+ F5 load balancer clusters across 3 geographically distributed data centers. Direct CIO-level engagement on architecture and funding decisions for DMZ and internal network zones.

#### F5 Platform Architecture & Evolution

- **Multi-Generation Migrations:** Architected and executed complete platform evolution: physical appliances (i5000/i7000) → VIPRION chassis (B2200/B4200 blades) → VELOS modular platform; zero-downtime cutovers for production traffic
- **High Availability Design:** Active-active HA pair configurations with sub-second failover; GTM-based GSLB for cross-data center resiliency; achieved 99.99% uptime SLA over 8-year period
- **Module Deployments:** LTM for application load balancing; GTM for global traffic management and disaster recovery; ASM/Advanced WAF for application security; APM with dynamic Layer 4/7 ACLs based on user identity (LDAP/AD integration); AAM for application acceleration
- **Migration Automation:** Developed AS3/DO templates and TMSH scripts for automated onboarding of 2,000+ virtual servers; reduced configuration time from hours to minutes; eliminated human error
- **BIG-IQ Management:** Deployed and operated BIG-IQ Centralized Management for 35+ device clusters; implemented automated discovery, configuration backup, and compliance reporting
- **F5 Professional Services Coordination:** Managed F5 PS engagements for hardware refreshes to r-Series and i-Series platforms; developed project plans, risk mitigation strategies, and acceptance test procedures

#### Network Automation & DevOps Transformation

- **Automation Strategy Leadership:** Led enterprise-wide development of automation standards integrating Ansible and Terraform; established coding standards, Git workflows, and CI/CD pipelines
- **Cisco ACI Integration:** Deep integration with Cisco ACI fabric via YANG data models and NETCONF/RESTCONF APIs; automated VLAN, EPG, and contract provisioning synchronized with F5 virtual server deployments
- **Multi-Source Truth Architecture:** Designed and implemented automation platform integrating multiple authoritative data sources:
• Infoblox DDI for IP address management and DNS records
• Cisco ISE for identity and device profiling data
• BIG-IQ for F5 configuration state
• Tufin for firewall policy orchestration (Checkpoint backends)
• SolarWinds for CMDB and monitoring data
• Cloud REST APIs (Azure, AWS) for hybrid deployments
- **Ansible Tower Deployment:** Implemented Ansible Tower for role-based access control, job scheduling, and credential management; integrated with LDAP/AD for SSO authentication
- **Terraform Enterprise:** Deployed Terraform Enterprise with remote state backends (Azure Blob Storage); implemented workspace strategies for dev/test/prod environment separation

#### VoIP & Unified Communications Architecture

- **Multi-Platform Deployments:** Architected VoIP systems spanning Cisco Unified Communications Manager (CUCM), Webex Calling, and Microsoft Teams; designed SIP trunk integration and PSTN gateway failover
- **QoS & Performance:** End-to-end QoS design for voice/video traffic; DSCP marking policies; LLQ configuration; diagnosed and resolved latency, jitter, and packet loss issues impacting call quality
- **Cloud Integration:** Integrated cloud-based services (Webex, Teams) with on-premise telephony to deliver conventional handset experience; designed split-tunnel VPN policies for remote workers
- **Monitoring & Troubleshooting:** Implemented NETSCOUT nGeniusOne for VoIP traffic analysis; deployed Microsoft Teams Call Quality Dashboard; packet-level troubleshooting with Wireshark for RTP/SIP flows
- **Testing & Validation:** Developed comprehensive test plans for new VoIP products integrating with legacy environment; conducted load testing and failover validation

#### Security Modernization & Routing Protocol Migration

- **BGP-Only Architecture:** Led strategic initiative to transition routing architecture from mixed OSPF/EIGRP to iBGP/eBGP-only design; supported security modernization project requiring strict zone isolation
- **Routing Protocol Expertise:** Designed BGP route filtering, AS-path manipulation, and community tagging strategies; implemented OSPF multi-area designs and EIGRP named mode configurations in earlier phases
- **Checkpoint Firewall Deployment:** Designed and deployed Checkpoint firewall clusters; integrated with Tufin for policy management and change workflow automation
- **Infoblox DDI Platform:** Architected Infoblox DNS, DHCP, and IPAM platform; developed REST API integrations for automated IP allocation and DNS record management
- **Silver Peak WAN Optimization:** Designed and deployed Silver Peak appliances for WAN acceleration; validated application performance improvements

#### Large-Scale Wi-Fi & Captive Portal Deployments

- **Mist AI-Driven Wireless:** Led deployment of Mist wireless platform with AI-driven RF optimization and location services; integrated with Cisco ISE for 802.1X authentication
- **Captive Portal Development:** Designed public and private captive portal workflows for guest access and business network AUP sign-off; developed backend automation for device qualification and sponsor approval
- **Multi-Vendor Implementations:** Deployed wireless solutions from Beambox, Cisco (WLC and Meraki), and Aruba; maintained consistent user experience across platforms
- **SSO Integration:** Integrated client-side and server-side single sign-on for seamless wired and wireless network access; SAML and RADIUS-based authentication flows

#### TLS/Cipher Policy Enforcement (Major Project)

- **Federal Mandate Compliance:** Led enterprise-wide TLS 1.0/1.1 elimination project under federal mandate with aggressive 6-month timeline; 2+ years of prior investigation and planning
- **Application Impact Analysis:** Conducted comprehensive inventory of applications using legacy TLS; collaborated with application teams to remediate or mitigate risks
- **Cipher Suite Hardening:** Enforced PCI-compliant cipher suites across all internet-facing services; eliminated weak ciphers (3DES, RC4) and deprecated protocols (SSLv3)
- **Remediation Automation:** Developed automated scanning and remediation tools; provided dashboards showing compliance status and risk exposure
- **Certificate Management:** Implemented enterprise PKI with automated certificate lifecycle management; integrated with F5 APM and Checkpoint firewalls for mutual TLS authentication

#### Office 365 Messaging DMZ Migration (Major Project, 2021)

- **Project Challenge:** Transition to Office 365 cloud-based messaging while maintaining on-premise security controls; project had numerous consultants with limited progress
- **Architecture Design:** Designed Messaging DMZ architecture following Microsoft and Northern Trust security models; hybrid Exchange deployment with mail flow routing
- **Multi-Team Leadership:** Provided single-point technical leadership coordinating teams with divergent approaches; resolved architectural conflicts and established unified implementation path
- **Zero-Downtime Execution:** Successfully transitioned to Messaging DMZ (May-Sept 2021) with zero business impact; 30,000+ mailboxes migrated with transparent user experience
- **Risk Mitigation:** "Protected the enterprise from Microsoft Consulting" by identifying and preventing risky recommendations; established guardrails and validation procedures

#### Operational Excellence & Team Leadership

- **Change Management:** Supervised complex change processes across Load Balancers, Firewalls, DNS (Infoblox), and Proxies (Riverbed, Zscaler); trained operations teams on coexistence in multi-vendor environment
- **IT Change Governance:** Enforced change governance for network and application delivery changes: risk assessment, peer review, CAB approval, back-out plans, and post-change verification.
- **Laptop Deployment:** Member of the enterprise laptop deployment development team, working with desktop engineering to package, test, and roll out the F5 BIG-IP Edge Client and VPN configuration to enterprise laptops.
- **Design Documentation:** Prepared, edited, and reviewed architecture impact assessments (AIAs) and low-level designs (LLDs), authoring the DMZ, network, and load-balancing architecture in each LLD, along with change designs and implementation runbooks.
- **24/7/365 Support:** Final technical escalation point for enterprise outages; incident command during critical incidents; post-mortem facilitation and remediation tracking
- **Team Management:** Indirect management of 20+ engineers across multiple vendor teams; direct supervision of 5–10 engineers, including shifts and technical work assignments; mentored junior engineers to senior levels
- **Technical Interviewing:** Conducted technical interviews for infrastructure department hiring; assessed candidates across network, security, and automation domains
- **Process Improvement:** Active participant in review and rework of internal processes; championed automation adoption and DevOps culture transformation
- **Business Engagement:** Regular interaction with business units (non-IT) to explain technology improvements and align with enterprise goals; simplified business processes through proper IT management tool usage

#### Monitoring & Observability Platform

- **ELK Stack Deployment:** Deployed Elasticsearch, Logstash, and Kibana for network device log aggregation; designed proper network zoning and sizing for scale
- **Azure Dashboards:** Developed Azure and ELK dashboards for complex network monitoring; integrated with F5 iStats, Cisco ACI fabric health, and firewall logs
- **Packet Monitoring:** Led design of application definitions for packet-level monitoring across all lifecycle phases; integrated with NETSCOUT probes
- **Performance Analysis:** Packet-level troubleshooting with Wireshark for application performance issues; collaborated with development teams on optimization

#### DMZ Architecture & Application Consulting

- **DMZ Design Projects:** Architected new DMZs for specific application roles; delivered exquisite detail in implementation and design plans to operations teams; conducted hand-off training
- **Day-to-Day Consulting:** Advised application teams on DR (Disaster Recovery) and high availability design aligned with Northern Trust standards; provided strategic design guidance for hundreds of application deployments and reworks annually
- **Standard Lexicon:** Established enterprise-wide standard terminology for application layout descriptions; improved communication between architecture, operations, and application teams

### Network Design and Deployment Engineer

*77energy / Chesapeake Energy (via WWT/ABT Consulting) | March 2015 – April 2015*

- **Greenfield DMVPN Design:** From zero to production: architected dual-cloud DMVPN solution integrating new MPLS network with existing DIA and LTE technologies for redundant WAN connectivity
- **Rapid Delivery:** Completed architecture, design, and documentation in two weeks; provided turn-up support and troubleshooting before production cutover
- **Technology Stack:** Cisco ISR 4451-X and 4431 routers with DMVPN Phase 3, EIGRP named mode, IPsec encryption; Riverbed WAN optimization appliances

### Designated Network Engineer

*Whirlpool / IBM (via Alliance of Professionals & Consultants) | May 2014 – Feb 2015*

#### Global Service Provider Support

- **International MPLS Network:** Expert troubleshooting and process support for global service provider contract supporting 200+ sites across continents; downtime costs in tens of thousands of dollars per minute
- **Multi-Vendor Coordination:** Detailed oversight of provider relationships with AT&T, Tata Communications, and Verizon; escalation management and SLA enforcement
- **Reporting & Analytics:** Developed T-SQL scripts to integrate data from multiple monitoring products (SolarWinds, NetScout, Cisco) for CIO-suitable reports on uptime, performance, and top application usage

#### Monitoring Platform Consolidation

- **SolarWinds Architecture:** Built unified SolarWinds Orion platform (single database, multi-poller architecture) consolidating disparate monitoring systems; improved MTTR (Mean Time To Resolution) for incidents
- **Documentation Integration:** Integrated Visio diagrams and documentation into SolarWinds GUI; automated creation of network maps from discovery data
- **Wireless Inventory:** Developed inventory process for 2,700+ lightweight and standalone wireless access points; tracked serial numbers, locations, and configurations

#### Technology Migrations

- **Cisco 4700 ACE → F5 Migration:** Planned and scripted migration from Cisco ACE load balancers to F5 BIG-IP; developed conversion tools and validation procedures
- **NETSCOUT Deployment & Configuration:** Implemented and configured NETSCOUT probes, servers, and InfiniStream collectors for application performance monitoring; packet-level visibility into Citrix, web servers, database traffic
- **Network Stack:** Daily troubleshooting of LWAP controllers, Cisco 4700 load balancers, Nexus 7k/6k/5k/2k, ASR and classic routers; ASA firewalls of all sizes; VMware networking issues

### Network Rebuild Architect

*United Health / Golden Rule Insurance (via Experis) | Aug 2013 – March 2014*

Architected and delivered a complete rebuild of a 300-host data center in under 60 days from equipment delivery to production, using a Cisco Nexus 6001 core, 5548P distribution and Nexus 2000 FEX access, with significant space and power savings over a 7k/5k/2k design. Redesigned the F5 environment for active/active load balancing with GTM failover and introduced identity-based Layer 4/7 access control through F5 APM, replacing static IP rules. Also audited QoS, hardened ASA firewalls and cleaned up legacy spanning-tree and routing issues ahead of cutover.

### Network Acceleration and Optimization Consultant

*State Farm (via GDH Consulting) | July 2013 – Aug 2013*

Managed WAN acceleration across three data centers with Cisco WAAS, Akamai and F5 iApps, and used Gigamon-fed packet analysis (NETSCOUT, Wireshark) to troubleshoot application performance. Contributed to early SDN work with the F5 iControl API, including scripts to migrate Cisco ACE configurations to F5.

### F5 SME & ASA Architect

*Chicago Network Services / CSC | June 2011 – May 2013*

Served as the go-to F5 expert across LTM, GTM, APM, AAM and ASM: built standard templates, wrote and reviewed iRules, and made zero-downtime changes to high-value production sites. Owned the full lifecycle of Cisco ASA border and interior firewalls under DOE, DOD, HIPAA and PCI audit, including VPNs and a Check Point to ASA rule migration. Supported the move of Zurich/Farmers Insurance into a Chicago data center with 4,800+ Nexus ports in a multi-vendor Cisco, Juniper and Brocade environment.

### Video IP Engineering and Operations

*Frontier / Verizon FiOS | July 2010 – June 2011*

- **Video Head-End Operations:** Supported FiOS TV video head-end for 200k subscribers, delivering HD/SD channels over IP.
- **Multicast Distribution:** Engineered and operated IP multicast video transport (PIM, IGMP) on a Cisco 6500 fabric, including troubleshooting of stream loss and join/leave issues.
- **Video Platforms:** Supported Cisco CDS (Content Delivery System) and SeaChange video-on-demand servers.
- **Carrier Transition:** Managed the full restart of video infrastructure during the Verizon-to-Frontier spinoff (30% documentation, 30% architecture, 40% operations).

### Global IT Service Group: Network Team

*General Electric (via CompuCom) | May 2005 – June 2008*

Member of the global team responsible for 8,000 Cisco devices, 2,000 circuits and 30,000 users. Designed and deployed F5 LTM/GTM for the GE Appliances and GE Lighting global websites, deployed EMC Smarts for network and application monitoring, and led a zero-downtime DHCP upgrade for 15,000 devices across 250+ sites. Took part in GE's ITIL v3 adoption, helping introduce formal change, incident and problem management.

### Principal Architect & Consultant

*On Site Computer Company LLC | Aug 1997 – Dec 2003*

Designed Cisco networks for small and mid-size clients of up to 500 desktops and 20 locations, along with wireless MAN/WAN/LAN links for municipal and corporate customers. Ran a hosting operation for 50 websites and developed web applications on Microsoft and open-source platforms.

### Independent Consultant

*Various Clients | 1993 – 2010*

Provided expert staff augmentation for clients including Audiotapes.com and Lafarge North America, specializing in F5 support, Cisco architecture review, and VoIP/MPLS deployments.

## Key Technical Projects

### Office 365 Messaging DMZ Migration (Northern Trust, 2021)

- **Challenge:** Migrate 30,000+ mailboxes to Office 365 cloud while maintaining on-premise security controls; project stalled with numerous consultants producing limited results
- **Approach:** Designed hybrid Exchange/Office 365 architecture with Messaging DMZ; unified divergent team approaches; established clear technical path forward
- **Technologies:** Microsoft Exchange hybrid deployment, F5 LTM for mail flow load balancing, Checkpoint firewalls for DMZ security, Azure ExpressRoute for cloud connectivity
- **Outcome:** Zero-downtime migration completed May-Sept 2021; transparent user experience; eliminated risky Microsoft Consulting recommendations

### NIST SP 800-52r2 Compliance & TLS Modernization (Northern Trust, 2019-2020)

- **Challenge:** NIST SP 800-52 Revision 2 (published August 2019) mandated TLS 1.2 minimum with FIPS-based cipher suites for federal systems; financial institution required full compliance within 6 months. Existing environment had 2,000+ F5 virtual servers with mixed TLS configurations spanning TLS 1.0 through 1.2
- **Scope & Investigation:**
  - 2+ years of prior investigation completed: comprehensive application inventory, dependency mapping, and TLS version usage analysis
  - Identified 800+ applications requiring TLS 1.0/1.1 support; coordinated remediation with application teams
  - Catalogued weak cipher usage (3DES, RC4, DES, IDEA) across enterprise
  - Mapped SHA-1 certificate and signature usage for deprecation planning
- **Technical Implementation:**
  - **F5 SSL Profile Hardening:** Redesigned all Client SSL and Server SSL profiles to enforce TLS 1.2 minimum; eliminated TLS 1.0/1.1 protocol negotiation; configured FIPS 140-2 approved cipher suites only
  - **Cipher Suite Compliance:** Removed weak ciphers (3DES, RC4, DES, IDEA, EXPORT); enforced ECDHE and DHE for forward secrecy; mandated AES-GCM and AES-CBC for encryption; eliminated SHA-1 signatures
  - **Certificate Management:** Enterprise PKI reissuance where needed; integrated automated certificate lifecycle management; validated certificate profiles against NIST requirements
  - **iRules Updates:** Modified custom iRules handling SSL/TLS operations; updated redirect logic and header manipulation for TLS 1.2+ environments
- **Automation & Validation:**
  - Developed custom Python scripts for automated F5 configuration audits across all BIG-IP devices
  - Integrated Qualys SSL Labs API scanning for continuous compliance validation
  - Built dashboards showing real-time compliance status, risk exposure, and remediation progress
  - Automated nightly scans detecting configuration drift from NIST standards
- **Application Impact Management:**
  - Collaborated with 100+ application teams to test and validate TLS 1.2 compatibility
  - Identified and resolved application failures (Java 6/7 clients, legacy .NET frameworks, embedded systems)
  - Provided exception process for legacy systems requiring temporary TLS 1.0/1.1 support with compensating controls
  - Coordinated testing windows and rollback procedures for high-risk applications
- **Technologies Used:** F5 BIG-IP SSL/TLS profiles, TMSH scripting, Python (requests, paramiko, f5-sdk), Qualys SSL Labs API, OpenSSL testing tools, PKI certificate management systems, Splunk logging analysis
- **Outcome:**
  - 100% compliance with NIST SP 800-52r2 achieved by deadline
  - Zero unplanned business impact; all application compatibility issues resolved before production deployment
  - Eliminated all legacy weak ciphers (3DES, RC4, SSLv3, TLS 1.0, TLS 1.1) from enterprise
  - Reduced cipher suite attack surface by 70%; improved SSL Labs scores from B/C ratings to A/A+ across all internet-facing services
  - Established ongoing automated compliance validation preventing configuration drift
  - Created reusable framework for future cryptographic standard updates (positioned for TLS 1.3 adoption)

### Automation Platform Development (Northern Trust, 2018-2023)

- **Challenge:** Manual configuration processes error-prone and slow; lack of consistency across platforms; no integration between systems of record
- **Approach:** Developed enterprise automation standards using Ansible and Terraform; integrated multiple sources of truth (Infoblox, ISE, BIG-IQ, Tufin); established CI/CD pipelines
- **Technologies:** Ansible Tower, Terraform Enterprise, GitLab CI/CD, Python, YANG/NETCONF for Cisco ACI, F5 AS3/DO, REST APIs
- **Outcome:** Configuration time reduced from hours to minutes; human errors eliminated; drift detection and automated rollback; AI-assisted development adoption

### Blue Coat to Zscaler Proxy Migration (Northern Trust, 2020-2021)

- **Challenge:** Replace aging on-premise Blue Coat ProxySG infrastructure serving 30,000+ users globally with cloud-based Zscaler Internet Access (ZIA) platform; minimize user disruption while maintaining security posture and achieving significant CAPEX/OPEX savings
- **Scope:**
  - 15+ Blue Coat ProxySG appliances across 8 data centers globally (North America, Europe, Asia-Pacific)
  - Complex legacy PAC (Proxy Auto-Config) files with 10+ years of business logic embedded
  - Thousands of URL filtering rules, SSL inspection policies, DLP policies, and authentication integrations
  - Dependencies on 50+ applications requiring explicit proxy configuration
- **Technical Implementation:**
  - **PAC File Modernization:** Analyzed and refactored legacy PAC files; eliminated dead logic and obsolete rules; migrated business logic to Zscaler cloud policies where feasible; maintained backward compatibility during transition
  - **Policy Migration:** Converted Blue Coat CPL (Content Policy Language) rules to Zscaler URL filtering and cloud firewall policies; reconciled inconsistencies across regional deployments; consolidated 8 regional policy sets into unified global policy with location-specific exceptions
  - **SSL Inspection:** Replicated Blue Coat SSL interception policies in Zscaler; deployed enterprise CA certificates to 30,000+ endpoints via SCCM; configured SSL inspection bypass for sensitive applications (banking, healthcare, certificate pinning)
  - **Authentication Integration:** Integrated Zscaler with Azure AD and on-premise Active Directory; configured SAML SSO; implemented user/group-based policy enforcement replacing IP-based controls
  - **Network Routing:** Designed GRE tunnel and IPsec VPN architectures for data center egress to Zscaler cloud; configured PAC file fallback and direct internet breakout logic; optimized routing for Office 365 and other trusted SaaS platforms
  - **Change Management:** Coordinated phased migration across 20+ locations; managed testing with 500+ pilot users per region; established rollback procedures and emergency bypass mechanisms
- **Application Impact Management:**
  - Identified 50+ applications requiring explicit proxy settings (Java apps, .NET apps, CLI tools, embedded systems)
  - Worked with application teams to update proxy configurations or implement Zscaler App Connector for seamless transition
  - Resolved certificate trust issues for applications performing strict certificate validation
  - Created extensive documentation and knowledge base articles for support teams and end users
- **Technologies Used:** Blue Coat ProxySG (SGOS 6.x/7.x), Zscaler Internet Access (ZIA), Zscaler Private Access (ZPA), Azure AD SAML SSO, GRE/IPsec tunnels, PAC file JavaScript, Python automation for policy migration, SCCM for certificate deployment, Splunk for logging analysis
- **Change Management for Very Large Organizations:**
  - Developed comprehensive change management process coordinating 15+ teams (Network, Security, Infrastructure, Application, Desktop, Help Desk)
  - Managed executive steering committee updates and risk reporting; presented to VP and C-level stakeholders
  - Conducted weekly CAB (Change Advisory Board) presentations for 6+ months; maintained 95%+ on-time change success rate
  - Established communication plan reaching 30,000+ users through email, SharePoint, and town halls
  - Created detailed runbooks for operations teams covering day-2 support scenarios
  - Implemented automated health checks and monitoring dashboards showing migration progress and user impact metrics
- **Outcome:**
  - Successfully migrated 30,000+ users to Zscaler with zero major incidents
  - Eliminated 15 ProxySG appliances; achieved 60% CAPEX reduction and 40% OPEX savings on proxy infrastructure
  - Improved user experience with reduced latency (direct-to-cloud vs. backhauling through data centers)
  - Enhanced security posture with consistent global policy enforcement and real-time threat intelligence
  - Enabled cloud-first security model supporting remote workforce expansion during COVID-19 pandemic
  - Decommissioned on-premise Blue Coat infrastructure 3 months ahead of contract expiration

### Global SD-WAN Implementation (Northern Trust, 2021-2022)

- **Challenge:** Replace aging MPLS WAN infrastructure serving 200+ branch offices globally; reduce WAN costs while improving application performance and cloud connectivity; enable direct internet breakout for SaaS applications
- **Scope:**
  - 200+ branch offices across North America, EMEA, and Asia-Pacific regions
  - Mix of small offices (5-20 users) to large regional hubs (500+ users)
  - Replace traditional hub-and-spoke MPLS with hybrid SD-WAN (MPLS + broadband internet)
  - 3,000+ route entries across global routing table; complex BGP/OSPF routing design
- **Technical Implementation:**
  - **Platform Selection & Design:** Led vendor evaluation (Cisco Viptela, VMware VeloCloud, Silver Peak); selected Silver Peak Unity EdgeConnect based on performance, cost, and operational simplicity; designed dual-hub architecture for redundancy
  - **Transport Architecture:** Designed hybrid WAN with MPLS primary and broadband internet secondary; implemented active/active load balancing for non-critical traffic; configured dynamic path selection based on application SLA requirements (latency, jitter, packet loss)
  - **Application-Aware Routing:** Defined application policies for 100+ business-critical applications; configured Boost WAN optimization for latency-sensitive apps (VDI, voice, video); implemented QoS policies for voice/video prioritization
  - **Cloud Integration:** Established direct internet breakout for Office 365, Salesforce, and other trusted SaaS platforms; integrated with Zscaler for secure cloud access; configured Azure ExpressRoute and AWS Direct Connect for private cloud connectivity
  - **Zero-Touch Provisioning:** Implemented Silver Peak Orchestrator for centralized management; configured ZTP (Zero-Touch Provisioning) allowing plug-and-play deployments at remote sites; reduced on-site installation time from 8 hours to 30 minutes
  - **Security Integration:** Integrated SD-WAN with existing firewalls (Palo Alto NGFW); maintained consistent security posture across all transport paths; configured IPsec overlay encryption for all WAN traffic
  - **Routing Design:** Migrated from traditional BGP/OSPF to SD-WAN overlay with underlay routing; maintained BGP peering with ISPs for internet connectivity; configured OSPF for branch-to-branch communication; implemented route summarization reducing routing table size by 40%
- **Change Management for Very Large Organizations:**
  - Developed comprehensive project plan spanning 18 months; coordinated 20+ teams across IT, Telecom, Facilities, and regional operations
  - Established regional rollout strategy: pilot sites (5 locations), regional waves (20 locations per wave), final production rollout
  - Managed vendor coordination with 10+ telecom carriers for circuit provisioning (AT&T, Verizon, BT, Deutsche Telekom, NTT, etc.)
  - Conducted 50+ change advisory board (CAB) reviews; maintained detailed risk registers and mitigation plans
  - Established 24x7 war room during critical deployment windows; coordinated time-zone-based rollouts minimizing business impact
  - Created executive dashboards showing project health, budget tracking, and risk metrics; presented monthly to CIO and CFO
  - Developed training programs for Level 1/2 support teams; created 200+ pages of operational documentation
- **Technologies Used:** Silver Peak Unity EdgeConnect (now HPE Aruba EdgeConnect), Silver Peak Unity Orchestrator, MPLS (AT&T, Verizon), Broadband Internet (Comcast, Spectrum, regional ISPs), BGP/OSPF routing, IPsec VPN, Palo Alto NGFW integration, Zscaler cloud security, Azure ExpressRoute, AWS Direct Connect, SolarWinds NPM for monitoring
- **Outcome:**
  - Successfully deployed SD-WAN to 200+ locations over 18-month period
  - Achieved 50% reduction in WAN costs by replacing expensive MPLS circuits with hybrid broadband/MPLS
  - Improved application performance: 40% reduction in latency for SaaS applications via direct internet breakout
  - Enhanced WAN resilience: zero complete site outages during 12-month post-deployment period (vs. 15+ outages annually on legacy MPLS)
  - Reduced MPLS bandwidth requirements by 60% through WAN optimization and intelligent traffic steering
  - Enabled rapid site deployment: new office connectivity achievable in 2 weeks vs. 12+ weeks for MPLS provisioning
  - Positioned enterprise for cloud-first architecture with secure, scalable WAN connectivity

## Education

**Ball State University** — B.S., Physics

## Certifications

- **Juniper:** JNCIA Candidate (Junos OS)
- **Professional Development:** Train the Trainer (Learning Tree International)
- **Note:** While many formal certifications have reached obsolescence, hands-on expertise remains current through continuous professional engagement with latest platform versions and technologies

### Past Certifications

Cisco CCNP, CCDP, CCSP (Security), CCSP (Sales); F5 Certified Product Consultant (v9, v10), F5 Certified System Engineer (v9–v11); Microsoft Certified Engineer (1998), Microsoft Product Specialist (1999)

## Technical Toolset Summary

### Network Platforms (Detailed Experience)

- **F5 BIG-IP:** All physical appliances (i-Series, r-Series), VIPRION chassis (B2200/B4200 blades), VELOS modular platform; LTM, GTM, ASM, APM, AAM modules; versions 9.x through 17.x (2005-Current, 20 years)
- **Cisco Switches:** Catalyst 2900/3560/3750/4500/6500 (CatIOS and IOS) (1997-2025), Nexus 1000v/2000 FEX/4000/5000/6000/7000/9000 (NX-OS and ACI) (2010-2025), VSS (Virtual Switching System) (2009-2020)
- **Cisco Routers:** ISR 800/1800/2800/2900/3800/3900/4400/4500 (2000-2025), ASR 1000/9000 (2010-2025), Catalyst 4500-X/6500 MSFC (2005-2020), XR 12000 (IOS-XR with RPL) (2012-2020), 7200/7300/7400/7600 (2000-2015)
- **Cisco Data Center:** ACI fabric (spine/leaf), Nexus platforms, VDC/VRF segmentation, EVPN/VXLAN overlays, Multi-Site Orchestrator (2015-2025)
- **Firewalls:** Cisco PIX (1999-2013)/ASA (all models, multi-context) (2005-2025), Checkpoint (SmartCenter, Quantum Maestro) (2008-2025), Palo Alto NGFW (2015-2025), Juniper SRX 100-5800 (2011-2020), Cisco FWSM (2008-2015)
- **Wireless:** Cisco WLC 5500/8500 (2010-2020), Catalyst 9800 (2019-2025), Cisco Meraki (2015-2025), Aruba Controllers (2010-2020), Mist AI-driven (2020-2025), LWAP 802.11a/b/g/n/ac/ax (2005-2025)
- **Identity:** Cisco ISE 2.x/3.x (2015-2025), RADIUS/TACACS+ (2000-2025), 802.1X/MAB (2008-2025), TrustSec/SGT (2016-2025), pxGrid (2017-2025), certificate-based auth (2010-2025)

### Automation & Scripting

- **Configuration Management:** Ansible (playbooks, roles, Tower/AWX), Terraform (multiple providers), Git/GitLab/GitHub
- **Languages:** Python (netmiko, NAPALM, requests, paramiko), Perl, PowerShell, Bash, VBScript, C#, VB.NET
- **APIs:** REST (F5, Cisco ACI, Infoblox, Checkpoint, Azure, AWS), NETCONF/RESTCONF (YANG models), SOAP
- **Databases:** MS SQL Server (T-SQL stored procedures), MySQL, PostgreSQL, Oracle

### Monitoring & Analysis

- **NPM:** NETSCOUT nGeniusOne/InfiniStream (2005-2023, 18 years), SolarWinds Orion NPM (2008-2025), Nagios (2005-2015), Cacti (2005-2015), Zabbix (2012-2020)
- **Packet Capture:** Gigamon (HD8/HD4/2404) (2010-2023), Wireshark/tcpdump (expert-level) (2000-2025), SPAN/RSPAN (2000-2025)
- **Logging:** ELK Stack (Elasticsearch, Logstash, Kibana) (2016-2025), Splunk (2015-2025), syslog-ng (2005-2025)
- **APM:** EMC Smarts (2005-2015), F5 iHealth (2008-2025), NetFlow/sFlow (2005-2025), application flow mapping (2008-2025)

### Cloud & Virtualization

- **VMware:** vSphere (2008-Current), vMotion (2009-Current), distributed switches (2010-Current), NSX-T (2019-Current)
- **Cloud Platforms:** Azure (ExpressRoute, VNet, ARM templates) (2015-Current), AWS (VPC, Transit Gateway) (2018-Current)
- **Containers:** Docker (2018-Current), Kubernetes (basic operational knowledge) (2019-Current)

## Comprehensive Technology Index

Complete alphabetical listing of all technologies, platforms, vendors, and tools with relevant experience

### Network Equipment Vendors & Platforms

- **Aruba Networks:** Wireless Controllers, Access Points
- **Avaya:** Communication Manager 8300, VoIP platforms
- **Brocade:** Ethernet switches, SAN switches, Fabric OS
- **Checkpoint (Check Point Software Technologies):** SmartCenter, Quantum Maestro, Security Gateway, VPN-1, FireWall-1
- **Cisco Systems:**
  - **Switches:** Catalyst 1900/2900/2950/3560/3750/4000/4500/4500-X/6500 (CatIOS and IOS), Nexus 1000v/2000 FEX/4000/5000/5500/6000/7000/9000/9300/9500
  - **Routers:** 800/1600/1700/1800/1900/2500/2600/2800/2900/3800/3900/4000/4400/4431/4451-X/4500/7200/7300/7400/7600, ASR 1000/9000/9001/9922, ISR (Integrated Services Router), XR 12000
  - **Firewalls:** PIX (all models), ASA 500/5500/5580-40 (all sizes, multi-context mode), FWSM (Firewall Services Module), Firepower
  - **Load Balancers:** ACE (Application Control Engine) 4700 Chassis and Blade, CSS (Content Services Switch)
  - **Wireless:** WLC (Wireless LAN Controller) 4700/5500/8500 series, Catalyst 9800, Aironet Access Points (LWAP), Meraki (cloud-managed)
  - **Data Center:** ACI (Application Centric Infrastructure) fabric, Nexus spine-leaf architecture, Multi-Site Orchestrator, APIC (Application Policy Infrastructure Controller)
  - **Security/Identity:** ISE (Identity Services Engine) 2.x/3.x, Cisco Secure (TrustSec/SGT)
  - **Unified Communications:** Unified Communications Manager (CUCM/Call Manager) 2.x through 12.5, Unity, Webex Calling, Webex Meetings
  - **WAN Optimization:** WAAS (Wide Area Application Services) 5.1, WAE
  - **Video:** CDS (Content Delivery System), Video Surveillance Manager
  - **Management:** CiscoWorks, Prime Infrastructure, DNA Center
- **Citrix:** NetScaler (ADC/load balancer)
- **F5 Networks:**
  - **Platforms:** BIG-IP appliances (i-Series: i5000/i7000, r-Series), VIPRION chassis (B2200/B4200/B4300 blades), VELOS modular platform
  - **Modules:** LTM (Local Traffic Manager), GTM/DNS (Global Traffic Manager), ASM (Application Security Manager), Advanced WAF, APM (Access Policy Manager), AAM (Application Acceleration Manager)
  - **Management:** BIG-IQ Centralized Management
  - **Automation:** AS3 (Application Services 3), DO (Declarative Onboarding), TMSH (Traffic Management Shell), iControl REST API, iRules, iApps
- **Hewlett-Packard (HP) / HPE:** Switches, Virtual switching platforms
- **Juniper Networks:** M/T/E/J-Series routers, MX-Series, SRX 100/650/1400/5800 (firewalls), JunOS (Juniper Operating System)
- **Mist Systems (Juniper):** AI-driven wireless, cloud-managed access points, location services
- **Palo Alto Networks:** NGFW (Next-Generation Firewall), PA-Series, Panorama
- **Polycom:** Video conferencing systems, H.323 gateways
- **Proxim Wireless:** Tsunami (wireless backhaul)
- **Riverbed Technology:** Steelhead (WAN optimization), Cascade (network performance management)
- **SEACHANGE International:** Video-on-demand media servers
- **Silver Peak (HPE Aruba):** WAN optimization and SD-WAN

### Software & Application Platforms

- **3COM:** NBX Call Manager
- **Adobe:** Acrobat, Illustrator, PageMaker, Photoshop, Premiere
- **Akamai:** CDN (Content Delivery Network), application acceleration (2010-Current)
- **APC (Schneider Electric):** UPS management, power infrastructure
- **AppViewX:** ADC+ (certificate lifecycle management, multi-vendor ADC orchestration)
- **Autodesk:** AutoCAD (1989 onwards), Fusion 360 (2014-Current)
- **Beambox:** Captive portal solutions
- **Bluecoat (Symantec):** Proxy and security appliances
- **CA / Computer Associates:** ARCserve (backup software)
- **Cisco Network Registrar (CNR):** DNS and DHCP management
- **Dell EMC (EMC Corporation):** Smarts (network and application performance monitoring)
- **FireMon:** Policy Management tool, Policy Planner, SecureTrack
- **Gigamon:** Network TAPs, packet aggregation (HD8, HD4, 2404, GigaVUE)
- **Infoblox:** DDI (DNS, DHCP, IPAM), Grid Manager, REST API
- **IPSwitch:** WhatsUp Gold (v9-14) network monitoring, NetFlow, Active Script
- **LaGrand:** Structured cabling and power management
- **Leviton:** Network infrastructure
- **LibreOffice:** Document creation and editing
- **Metacreations:** Poser (3D modeling)
- **Microsoft:**
  - **Desktop OS:** Windows 3.1 (1993-1995), 95 (1995-2001), 98 (1998-2006), NT Workstation (1997-2004), 2000 (2000-2010, EOS 2010), XP (2001-2014, EOS 2014), Vista (2007-2012), 7 (2009-2020), 8/8.1 (2012-2016), 10 (2015-2025), 11 (2021-2025)
  - **Server OS:** NT 3.51/4.0 (1995-2004, EOS 2004), Server 2000 (2000-2010, EOS 2010), 2003 (2003-2015, EOS 2015), 2008/R2 (2008-2020, EOS 2020), 2012/R2 (2012-2023, EOS 2023), 2016 (2016-2025), 2019 (2019-2025), 2022 (2021-2025)
  - **Server Applications:** Exchange Server 6.0 onwards (2000-2021), SQL Server 6.0 through 2022+ (1997-2025), IIS (Internet Information Services) (1997-2025), Terminal Services/RDS (1998-2025), Active Directory (2000-2025), RAS (1997-2010), SMS/SCCM (2005-2025)
  - **Development:** Visual Studio 6.0 through 2024+ (1998-2025), Visual Studio Code (VSCode) (2017-Current; AI-assisted coding with Copilot and Claude Code since 2024), Visual Basic 6 (1998-2010), VB.NET (2002-2015), Visual C# (2005-2025), ASP (Active Server Pages) (1997-2010), ASP.NET (2002-2025)
  - **Office Suite:** Word 2.0 through current (1993-2025), Excel (1993-2025), Access (1995-2025), FrontPage (1997-2006, EOS 2006), Visio 2000 through current (2000-2025), PowerPoint (1995-2025)
  - **Unified Communications:** Teams (enterprise deployment) (2017-Current), Skype for Business (2015-2023)
  - **Cloud:** Azure (ExpressRoute, VNet, ARM templates, Blob Storage) (2015-Current), Office 365 (2013-Current), Entra ID (Azure AD) (2015-Current)
- **Network General:** Sniffer (acquired by Network Associates/McAfee 1997)
- **NETSCOUT:** nGeniusOne, nGenius, InfiniStream, K2, Probes, Traffic Classification
- **Novell:** NetWare servers
- **OpenOffice / LibreOffice:** Office productivity suite
- **Panduit:** Network infrastructure and cable management
- **Robert McNeel & Associates:** Rhino (3D modeling)
- **ServiceNow:** CMDB integration
- **Sev1 (Martello Technologies):** Network monitoring
- **SolidWorks:** 3D CAD software
- **SolarWinds:** Orion NPM (Network Performance Monitor), Orion Platform, Engineer's Toolset, Workbench
- **Swift Networks:** Network management
- **Symantec (NortonLifeLock, Gen Digital):** Antivirus Suites (1996+), Backup Exec (Veritas)
- **TippingPoint (Trend Micro):** IDS/IPS (Intrusion Detection/Prevention System)
- **Trend Micro:** Server Protect, Office Protect
- **Tufin:** SecureTrack, SecureChange, Orchestration Suite (firewall policy management, Checkpoint integration)
- **Veritas (Symantec):** Backup Exec
- **Webtrends:** Log Analyzer, Security Analyzer
- **Wolfram Research:** Mathematica
- **Zscaler:** Cloud proxy, secure web gateway, ZTNA (2020-Current)

### Operating Systems

- **BSD:** FreeBSD, OpenBSD, NetBSD (2000-2015)
- **Cisco:** IOS (Internetwork Operating System) (1997-2025), IOS-XE (2010-2025), NX-OS (Nexus) (2008-2025), IOS-XR (2012-2020), CatIOS (Catalyst OS) (2000-2015)
- **DEC:** VMS, OpenVMS (Alpha) (1993-2000)
- **Linux Distributions:**
  - **Red Hat Family:** Red Hat Enterprise Linux (RHEL), CentOS, Fedora (2000-2025)
  - **Debian Family:** Ubuntu Server/Desktop (2006-2025), Debian (2005-2025)
  - **Other:** Solaris compatibility layer (2005-2015)
- **Microsoft Windows:** See Microsoft section above - Desktop: 3.1 (1993-1995), 95 (1995-2001), 98 (1998-2006), 2000 (2000-2010, EOS 2010), XP (2001-2014, EOS 2014), Vista (2007-2012), 7 (2009-2020), 8/8.1 (2012-2016), 10 (2015-2025), 11 (2021-2025); Server: NT 3.51/4.0 (1995-2004, EOS 2004), 2000 (2000-2010, EOS 2010), 2003 (2003-2015, EOS 2015), 2008/R2 (2008-2020, EOS 2020), 2012/R2 (2012-2023, EOS 2023), 2016 (2016-2025), 2019 (2019-2025), 2022 (2021-2025)
- **Mobile:** Android (development experience) (2012-2020), iOS (operational) (2010-2025)
- **Novell:** NetWare (1995-2010, EOS ~2009)
- **Unix:** Solaris (Sun Microsystems/Oracle) (2000-2015), AIX (IBM) (2005-2015), HP-UX (2005-2012)

### Programming & Scripting Languages

- **Assembly:** Limited experience (1993-1995)
- **Bash:** Shell scripting (Unix/Linux) (2000-2025)
- **Borderland PASCAL:** Early development (1993-1995)
- **C#:** .NET development, network automation, API integration (2010-2025)
- **FORTRAN:** Scientific computing (historical) (1993-1995)
- **JavaScript:** Node.js, web automation, FireMon integration (1998-2025)
- **Perl:** Network automation, text processing, legacy script maintenance (2000-2025)
- **PHP:** Web development, database-driven applications (1999-2010)
- **PowerShell:** Windows automation, Azure/Office 365 management (2008-2025)
- **Python:** Network automation (netmiko, NAPALM, paramiko, requests), API integration, data processing, Ansible modules (2015-2025)
- **RPL (Routing Protocol Language):** Cisco IOS-XR route policy configuration (2012-2020)
- **SQL:** T-SQL (Microsoft SQL Server stored procedures), PL/SQL (Oracle), MySQL, PostgreSQL (1997-2025)
- **TCL:** Cisco IOS scripting (limited) (2005-2015)
- **VBScript:** Windows automation, legacy application integration (1998-2015)
- **Visual Basic (VB):** VB6, VB.NET, ASP, Windows application development (1996-2015)

### Automation & DevOps Tools

- **Ansible:** Playbooks, Roles, Ansible Tower, AWX, Galaxy, ansible-lint (2016-2025)
- **Docker:** Containerization (2018-2025)
- **Git:** Version control, GitHub, GitLab, Bitbucket (2012-2025)
- **GitHub:** GitHub Actions (CI/CD) (2020-2025), Copilot (AI-assisted coding) (2024-Current)
- **GitLab:** GitLab CI/CD pipelines, runners (2018-2025)
- **HashiCorp:**
  - **Terraform:** Infrastructure-as-Code, Terraform Enterprise, multiple providers (F5, Cisco ACI, Infoblox, Azure, AWS), tflint (2018-2025)
  - **Vault:** Secrets management (operational knowledge) (2020-2025)
- **Kubernetes:** Container orchestration (basic operational knowledge) (2019-2025)

### Monitoring, Logging & Analysis Tools

- **Cacti:** Network graphing and monitoring (RRDtool-based)
- **ELK Stack:** Elasticsearch, Logstash, Kibana (log management and dashboarding)
- **Nagios:** Open-source network monitoring
- **NET-SNMP:** SNMP agent and library
- **NMAP:** Network scanning and discovery
- **Qualys:** SSL Labs (certificate and TLS scanning)
- **Splunk:** Log management and SIEM
- **Syslog-ng:** Log aggregation
- **Wireshark / Ethereal:** Packet capture and analysis (expert-level), including captures taken on firewalls (Cisco ASA capture, Check Point fw monitor, Palo Alto packet capture) and F5 load balancers (tcpdump with TMM and client/server-side flow detail, ssldump for TLS decryption)
- **Zabbix:** Enterprise monitoring
- **Zenoss:** Network monitoring

### Database Systems

- **IBM:** AS/400 (1997-2010), DB2 (2005-2015), zSeries mainframe databases (2005-2010)
- **Microsoft:** SQL Server 6.0 through 2022+ (1997-2025), Access (1995-2025)
- **MySQL:** Open-source relational database (1999-2025)
- **Oracle:** Enterprise database, PL/SQL (2000-2020)
- **PostgreSQL:** Open-source object-relational database (2010-2025)

### Virtualization & Cloud Platforms

- **Amazon Web Services (AWS):** VPC, Transit Gateway, EC2, S3 (2018-Current)
- **Docker:** Container runtime (2018-Current)
- **Kubernetes:** Container orchestration (K8s) (2019-Current)
- **Microsoft Azure:** ExpressRoute, VNet, ARM templates, Blob Storage, Azure AD (Entra ID) (2015-Current)
- **Microsoft Hyper-V:** Hypervisor (operational knowledge) (2010-2020)
- **VMware:** vSphere, ESXi, vCenter, vMotion, distributed switches, NSX-T, VSS/VDS (2008-Current)

### Network Protocols & Standards

- **Application Layer (L7):** HTTP/HTTPS, HTTP/2, QUIC, DNS, DHCP, FTP, SMTP, IMAP, POP3, LDAP, SNMP, Syslog, NTP/SNTP
- **Presentation/Session (L5-6):** SSL/TLS (all versions), SSH, RDP
- **Transport Layer (L4):** TCP, UDP, SCTP
- **Network Layer (L3):** IPv4, IPv6, ICMP, IPsec, GRE, VXLAN
- **Data Link Layer (L2):** Ethernet (IEEE 802.3), VLAN (802.1Q), STP/RSTP/MSTP (802.1D/802.1w/802.1s), LACP (802.3ad), VTP, CDP, LLDP
- **Wireless (802.11):** 802.11a/b/g/n/ac/ax (Wi-Fi 6), 802.1X (NAC), LWAP/CAPWAP
- **Authentication:** RADIUS, TACACS+, 802.1X, EAP-TLS, PEAP, MAB, Kerberos, SAML, OAuth
- **Routing Protocols:** BGP (iBGP/eBGP), OSPF (v2/v3), EIGRP (classic and named mode), RIP, IS-IS, PIM (multicast)
- **WAN Protocols:** MPLS, Frame Relay, ATM, PPP, HDLC, DMVPN, GRE, IPsec VPN
- **VoIP/UC Protocols:** SIP, H.323, MGCP, RTP, RTCP, SRTP, SCCP (Skinny)
- **Data Center:** EVPN, VXLAN, FabricPath, vPC (Virtual Port Channel), OTV, FCoE
- **QoS:** DiffServ, IntServ, DSCP marking, LLQ, CBWFQ, WRED
- **Management Protocols:** NETCONF, RESTCONF, YANG data models, SNMP (v1/v2c/v3), REST APIs, SOAP

### Security & Compliance Frameworks

- **Compliance Standards:** PCI-DSS (Payment Card Industry Data Security Standard), HIPAA, DOE, DOD, FedRAMP, NIST, ISO 27001/27002, SOX
- **Methodologies:** ITIL (Information Technology Infrastructure Library), Zero Trust Architecture
- **Technologies:** PKI (Public Key Infrastructure), X.509 certificates, TLS/SSL, IPsec, AES encryption, Mutual TLS, TrustSec/SGT

### AI & Machine Learning Tools

Developing with AI toolsets since 2024.

- **Anthropic:** Claude and Claude Code (AI-assisted code generation, validation, and agentic development; used to build AirSquawk and to maintain this resume)
- **GitHub Copilot:** AI pair programming
- **Ansible:** AI-assisted Ansible playbook and task generation
- **Google:** Gemini (AI-assisted code generation and research)
- **OpenAI:** ChatGPT (operational use for research)

### Specialty & Legacy Technologies

- **Amateur Radio:** Packet radio networking (historical)
- **AS/400 (IBM i):** Midrange computing platform
- **Bankers Systems:** Rembrandt (banking software)
- **Betaflight:** Drone flight controller configuration
- **BIND:** Berkeley Internet Name Domain (DNS server)
- **DEC Alpha:** RISC processor platform
- **Frontier/Verizon FiOS:** Video distribution systems
- **IBM:** Tivoli Monitoring for Network Performance, SMS (Systems Management Server), zSeries mainframes
- **Municipal Systems:** Electronic voting, document management, permitting systems
- **Power Infrastructure:** APC UPS, Schneider Electric, LaGrand, Leviton
- **Sun Microsystems:** Solaris OS, SPARC architecture

## Personal Projects & Technical Interests

Demonstrating continuous learning and hands-on technical exploration outside professional work

### Open Source Contributions & Projects

- **GitHub Profile:** [github.com/christopherwhull](https://github.com/christopherwhull/)
- **GitHub Projects:**
  - **AirSquawk** (airsquawk, aircraft-dashboard): real-time ADS-B flight tracking and analytics for PiAware receivers, with a Node.js/Leaflet live map, squawk and emergency tracking, airline and fleet statistics, and S3-compatible storage. Topics: adsb, flight-tracking, piaware
  - **f5-ucs-backup:** F5 BIG-IP UCS backup script with cron self-install, disk space checks, and passphrase management
  - **Sort:** CPU/GPU/hybrid sort benchmark for 32-bit keys: parallel LSD radix sort on CPU, CUDA CUB radix sort on GPU, a hybrid split mode, and PCIe bandwidth tests
  - **xjet-swarma-video:** design for a creator-owned video network with fair unlocks, pennies-per-view pricing, and multi-ISP encrypted delivery
- **Drone Flight Controller Software:** Active contributor and user of Betaflight and iNav open-source flight controller firmware
  - Configuration and tuning of PID controllers for quadcopter flight dynamics
  - Telemetry integration and real-time data analysis
  - GPS navigation and autonomous flight features (iNav)
  - **Betaflight code contribution:** fast math and estimation techniques, including polar-coordinate routines, optimized for low-end flight controller processors
  - Custom builds integrating RF systems, sensors, and flight controllers
- **GIS & Geospatial Programming:** Geographic Information Systems development and spatial data analysis
  - Geospatial data processing and visualization
  - Mapping applications and spatial database integration
  - GPS/GNSS data collection and analysis
  - Custom mapping solutions and location-based services

### FPV Racing & Autonomous Systems

- **FPV Racing Drones:** Building, configuring, and racing First Person View racing quadcopters
  - Custom drone builds from component selection through flight testing
  - RF systems: 2.4GHz/900MHz control links, 5.8GHz video transmission
  - Flight controller firmware configuration (Betaflight/iNav)
  - Telemetry systems and real-time data monitoring (ELRS, Crossfire)
  - Integration of GPS, barometers, magnetometers, and IMU sensors
- **Technical Skills Applied:**
  - Embedded systems programming and configuration
  - RF link budget analysis and antenna selection
  - Serial protocols (UART, I2C, SPI) for sensor integration
  - Real-time system tuning and PID optimization
  - Firmware flashing, debugging, and troubleshooting

### 3D Design & Printing

- **CAD Design:** Parametric 3D design in Autodesk Fusion 360 since 2014, from concept sketches to print-ready models
- **3D Printing:** Design, slicing, and printing of functional parts, enclosures, and mounts, including custom components for drone builds

### Professional Development & Continuous Learning

- **Technology Research:** Ongoing exploration of emerging technologies in networking, automation, and AI
- **Home Lab:** Personal network lab for testing and validation of enterprise technologies
- **Community Engagement:** Participation in open-source communities and technical forums
- **Cross-Disciplinary Integration:** Applying networking expertise to robotics, IoT, and embedded systems projects
