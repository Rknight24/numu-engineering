# Numu engineering notes

Numu is a mobile Spanish communication and learning product at Suni Technologies. Its MVP is in active development. This repository explains selected engineering decisions without distributing its private application source.

## Current implementation

The current MVP implementation uses React Native, Expo, and TypeScript. A typed request produces a clearly labeled mock response. Exchanges are held in application state and written to a local JSON file; recent exchanges can be marked for later review.

```mermaid
flowchart LR
    A[Typed request] --> B[Local mock response]
    B --> C[Exchange in UI state]
    C --> D[Local JSON persistence]
    D --> E[Load recent exchanges]
```

The current working implementation contains no model API call or speech processing. AI integration is future work. Using AI coding tools to build software is distinct from integrating an AI service into the product.

## Decisions and tradeoffs

**Prove a narrow flow first.** Mocked responses make navigation and saved-content behavior inspectable before introducing model variability, latency, provider failures, and cost. They do not establish translation quality or learning effectiveness.

**Start with local persistence.** A small JSON store supports the initial MVP flow without an account or server. The present implementation catches read errors and returns an empty collection. That can conceal corrupted data; a production version needs schema validation and distinct empty, unreadable, and corrupt-data states.

**Separate visible state from durable success.** The UI updates before persistence finishes and displays an alert if saving fails. A failed write can therefore leave visible data that does not survive restart. Recovery, serialized writes, and durability tests are needed before stronger reliability claims.

**Record approval separately from verification.** Product requirements, design decisions, source code, and runtime checks answer different questions. A successful TypeScript check does not establish correct interaction or device behavior.

## Evidence and limits

On December 11, 2026, source inspection confirmed the mock flow and file-persistence implementation. TypeScript compilation with `tsc --noEmit` passed. This audit did not run the current flow on a physical device, test restart persistence, or measure language quality. The inspected app changes remain in active private development.

This is a documentation showcase, a record of MVP engineering rather than a distribution of the private application. Prepared from the current implementation and engineering records with AI assistance; private source, detailed product plans, and internal design assets are excluded.
