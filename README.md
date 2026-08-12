# NostalgiaVR-MTE (Public Research Overview)

**Evidence-Grounded and Trust-Traceable Autobiographical Memory Reconstruction in Virtual Reality Using Generative AI**

> Research project / protocol-development repository. The current phase is a technical and human-factors validation study, not a therapeutic or medical-device efficacy study.

## Overview

NostalgiaVR-MTE investigates a specific safety problem in generative personal-memory systems: a VR scene can look highly realistic even when some of its details were inferred or synthetically completed by AI rather than supported by the user's original evidence.

The project therefore separates **visual realism** from **evidential grounding**. Its central design principle is:

> **An AI-added detail should not be presented as a real autobiographical-memory element unless its supporting source is traceable.**

![NostalgiaVR-MTE architecture](assets/architecture.png)

## Research problem

Personal photographs, videos, audio recordings, metadata, and narratives can be used to reconstruct autobiographical scenes in VR. Generative AI can also fill missing visual or spatial details. The challenge is that a plausible generated detail may be experienced as if it had been part of the original event.

NostalgiaVR-MTE studies whether element-level provenance and trust information can reduce source-monitoring errors without making the VR experience unusable.

## Research architecture

The public research architecture contains four conceptual layers:

1. **Personal Evidence** - photographs, video, audio, metadata, and structured narratives.
2. **Memory Evidence Graph (MEG)** - traceable relationships among sources, events, people, places, times, objects, and scene claims.
3. **Memory Trust Engine (MTE)** - an operational trust layer that distinguishes evidence-supported, corroborated, inferred, and synthetic scene elements.
4. **Generation Gate** - a rendering/control layer that prevents unsupported content from being presented as verified autobiographical evidence and exposes provenance to the user when appropriate.

## Repository purpose

This public repository is intentionally limited to **research-level architecture, hypotheses, protocol concepts, and non-confidential diagrams**. Detailed scoring weights, calibration procedures, decision thresholds, proprietary implementation logic, and claim-oriented patent material are excluded. 

Please see the docs folder for more information on the research hypotheses and design.

## Intellectual property note

See [IP_NOTICE.md](IP_NOTICE.md).
