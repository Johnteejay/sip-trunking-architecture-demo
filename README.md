<div align="center">

![Project banner](assets/banner.svg)

# SIP Trunking Architecture

### Telephony Systems  |  Project Case Study

**John Adetoye** · Marketing and CRM Automation · Business Growth Systems

![SIP Trunking](https://img.shields.io/badge/SIP_Trunking-34165C?style=for-the-badge) ![Codecs](https://img.shields.io/badge/Codecs-34165C?style=for-the-badge) ![NAT](https://img.shields.io/badge/NAT-34165C?style=for-the-badge) ![Failover](https://img.shields.io/badge/Failover-34165C?style=for-the-badge) ![PBX](https://img.shields.io/badge/PBX-34165C?style=for-the-badge)

[Behance Portfolio](https://www.behance.net/arieldigital2024) · [GitHub Profile](https://github.com/Johnteejay) · [LinkedIn](https://www.linkedin.com/in/johnadetoye/)

</div>

---

## Project Snapshot

| | |
|---|---|
| **Project** | SIP Trunking Architecture |
| **Category** | Telephony Systems |
| **Built for** | Businesses connecting a PBX to a voice provider |
| **Role** | System design, workflow architecture, implementation notes |
| **Stack** | SIP Trunking, Codecs, NAT, Failover, PBX |
| **Focus** | Clear structure, reliable handover, follow up that does not depend on memory |

## The Problem

The PBX is ready but calls fail in strange ways. Registration drops, audio goes one way, and nobody can tell if the issue is codecs, NAT or the provider.

This is the part buyers usually feel first. The tools are already there, but they are not connected into one clear journey, so work falls between people and systems.

## The Brief

Map how a SIP trunk connects a PBX to a provider, covering registration and IP authentication, codec choice, NAT handling and failover.

## The Solution

The build is organised as one connected flow, so every step has an owner, a trigger and a next action.

```mermaid
flowchart LR
    N0["PBX"] --> N1["SIP Trunk"] --> N2["Provider Edge"] --> N3["Carrier Network"] --> N4["Destination Number"]
```

### How it works

1. **PBX** hands over cleanly to sip trunk.
2. **SIP Trunk** hands over cleanly to provider edge.
3. **Provider Edge** hands over cleanly to carrier network.
4. **Carrier Network** hands over cleanly to destination number.
5. **Destination Number** closes the loop, so nothing is left waiting without a next step.

## What Was Delivered In This Project

- Trunk architecture diagram
- Registration and IP auth comparison
- Codec and NAT notes
- Failover design
- Troubleshooting checklist

## Key Decisions

- Keep codec list short and intentional
- Treat NAT as a design item, not a surprise
- Plan failover before the first outage

## Implementation Notes

- Structure first, tools second. The workflow is mapped before any settings are touched.
- Every entry point creates a record, so progress can be checked at any stage.
- Names, numbers and credentials in examples are placeholders. Real secrets never belong in a repository.
- The system is designed to be adapted to the tools a business already uses, rather than forcing a full rebuild.

## Testing Checklist

- [ ] Registration status check
- [ ] Two way audio test
- [ ] Codec negotiation test
- [ ] Failover route test

## Who This Helps

Businesses connecting a PBX to a voice provider. If your current setup depends on memory, inboxes and manual chasing, this structure shows how it can be organised into a system your team can actually follow.

## Related Work

- [CRM Lead Follow Up Automation](https://github.com/Johnteejay/crm-lead-follow-up-automation)
- [Business Website Lead Capture System](https://github.com/Johnteejay/business-website-lead-capture)
- [VoIP PBX Architecture Lab](https://github.com/Johnteejay/voip-pbx-architecture-lab)
- [Full portfolio on Behance](https://www.behance.net/arieldigital2024)

---

<div align="center">

**John Adetoye**

I help coaches, consultants and business owners turn attention into clients through digital marketing, CRM automation and connected business systems.

[Behance](https://www.behance.net/arieldigital2024) · [LinkedIn](https://www.linkedin.com/in/johnadetoye/) · johnadetoye8@gmail.com

</div>
