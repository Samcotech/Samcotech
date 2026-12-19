# Ketan Jadhav

**Founder and CEO, [Samcom Technologies](https://www.samcomtechnologies.com)** | VoIP engineering and AI voice agents | Ahmedabad, India

I have spent more than 20 years building phone systems: PBXs, SIP routing and call centre platforms on Asterisk, FreeSWITCH and Kamailio. Since 2023 my team has also built the AI voice agents that answer on them.

Samcom Technologies has been in business since 2012, with 1,000+ projects delivered for 120+ clients in 30+ countries.

[Projects](#selected-projects) | [Skills](#skills) | [Products](#our-products) | [Open source](#open-source) | [Contact](#get-in-touch)

## Selected projects

### AI voice agents

| Project | What it does | Built with |
|---|---|---|
| **AI predictive dialler** | Handles 60,000+ calls a day with replies in under 500 ms, answering machine detection and CRM sync | LiveKit, OpenAI Realtime, Deepgram, Twilio, FastAPI |
| **Healthcare appointment agent**, USA | Books, moves and cancels clinic appointments 24/7, connected to patient records through HL7 FHIR | VAPI, OpenAI Realtime, ElevenLabs, Node.js |
| **Insurance claims agent**, USA | Takes the first notice of loss, checks the policy and schedules an adjuster callback | VAPI, Deepgram, Guidewire API, AWS Lambda |
| **Restaurant booking agent**, Australia | Takes reservations and menu questions in English and Mandarin, synced with OpenTable | Retell AI, Azure TTS, Twilio, Node.js |

### VoIP and call centres

| Project | What it does | Built with |
|---|---|---|
| **AES-256 SRTP gateway** | Connects encrypted phones to a carrier that accepts only plain RTP. Needed a custom patch to rtpengine's crypto code | OpenSIPS, rtpengine, C |
| **Multi-tenant PBX platform** | White-label PBX with isolated tenants, an IVR builder and a browser softphone, on a 3-node cluster | FusionPBX, FreeSWITCH, Kamailio, React |
| **SIP proxy for a telecom carrier**, India | Load balancing, least-cost routing and automatic failover, with live monitoring | Kamailio, RTPEngine, Homer, Grafana |
| **Avaya to FreePBX migration** | Moved extensions, IVRs and SIP trunks to a two-server high-availability cluster | FreePBX, Asterisk, AWS |
| **Banking IVR**, Gulf | Balance, mini-statement and loan status in Arabic and English, linked to the core banking system | Asterisk AGI, Python, FastAPI |
| **Browser softphone** | Hold, warm transfer, three-way calls and call pickup with no desk phone | FreeSWITCH, JsSIP, WebRTC |

More projects are in the [Samcom portfolio](https://www.samcomtechnologies.com/portfolio). Client code stays in private repositories.

## Skills

| Area | Tools and technologies |
|---|---|
| **Voice AI** | LiveKit, Pipecat, VAPI, Retell AI, ElevenLabs, Ultravox, Deepgram, OpenAI Realtime |
| **VoIP and SIP** | Asterisk, FreeSWITCH, Kamailio, OpenSIPS, RTPEngine, SRTP, WebRTC, Homer |
| **PBX and call centre** | FreePBX, FusionPBX, VICIdial, 3CX, VitalPBX, IVR, predictive dialling, Microsoft Teams Direct Routing |
| **Cloud telephony** | Twilio, Plivo, Telnyx, SignalWire |
| **Programming** | Python, TypeScript, JavaScript, Node.js, PHP, Laravel, React, Next.js |
| **Data and infrastructure** | PostgreSQL, MySQL, Redis, Docker, Linux, AWS, Grafana |
| **Integrations** | Odoo, Salesforce, HubSpot, GoHighLevel, Shopify, WhatsApp, HL7 FHIR |

I also troubleshoot calls at packet level: one-way audio, NAT traversal, codec mismatches and carrier interoperability.

## Our products

- **[SwaraQ](https://swaraq.com)**: office phones, call centre, dialler and AI voice agents for India, on one platform
- **[Gatefone](https://gatefone.com)**: contact centre with AI voice agents, on your own server or in the cloud
- **[AI Dialer](https://www.aidialer.in)**: AI agents and your own team on one phone system, in English and ten Indian languages
- **[Pingly](https://pingly.in)**: WhatsApp CRM and shared inbox for customer support

## Open source

**[voiceai-freepbx-module](https://github.com/Samcotech/voiceai-freepbx-module)**: connects inbound FreePBX 17 calls to AI voice agents on VAPI, Retell AI, ElevenLabs or Ultravox. Add an API key, pick an agent, and the module writes the SIP configuration.

## Get in touch

Planning a phone system, a PBX migration or an AI voice agent? Tell me what you need.

[Website](https://www.samcomtechnologies.com) | [LinkedIn](https://www.linkedin.com/in/ketanjadhavceo) | [ketan.jadhav@samcomtechnologies.com](mailto:ketan.jadhav@samcomtechnologies.com)
