## Lal Chandran - Bio👋

Co-founder and CTO at [iGrant.io](https://igrant.io), based in Stockholm, Sweden. I work on EU Digital Identity Wallet and European Business Wallet infrastructure, verifiable credentials, wallet-based payments and consent, so that people and organisations actually own and control their data.

Member of the Technical Work Sub-Group, European Commission (DG CNECT), established to assess the technical foundations of the European Business Wallet (EBW).

_Lagom, open standards, real pilots, make-it-happen._

### What I work on

- **EUDI Wallet and European Business Wallet infrastructure** through iGrant.io's Organisation Wallet Suite (OWS) and Data Wallet. OWS is listed as the first conformant business wallet in the [WE BUILD conformance overview](https://webuild-consortium.github.io/wp4-interop-test-bed/docs/conformance-overview.html)
- **Payments and Strong Customer Authentication (SCA)** with EUDI Wallets: TS12 under eIDAS 2.0 and PSD2, for card and account payments, mandates, login and account access
- **Standards and protocols**: OpenID4VCI, OpenID4VP, DCQL, SD-JWT VC, ISO mdoc and mDL (ISO/IEC 18013-5 and 18013-7), eIDAS 2.0, ARF, HAIP, TS12 (Payments), QES (remote signing), ETSI trusted lists, EBSI
- **Consent and data agreements** via the GovStack Consent Building Block and the Data Exchange Agreements specification
- **Pilots in regulated sectors**: payments, travel, public services, finance, health

### Payments and SCA with EUDI Wallets

- **In production**: SCA with the EUDI Wallet at Banca Transilvania (Romania) and Fast Ferries (Greece), over Visa and Worldline rails, together with UAegean during EWC. Further validated in WE BUILD
- **Paper**: [Payment Authorisation in EUDI Wallets: Taking TS12 from Specification to Production](https://igrant.io/news/whitepaper-releases/payment-authorisation-in-eudi-wallets-taking-ts12-from-specification-to-production-a-paper-by-igrantio.html) (v2.3, July 2026). It covers the four TS12 transaction types (payments, payment mandates, login and risk transactions, account access) and iGrant.io's contributions back to TS12
- **WE BUILD PA4, Payment and eReceipt**: use-case lead for [scenario 1.1b](https://github.com/webuild-consortium/PA4/tree/main/scenario-1.1). A company's Authorised Person pays with SCA in their EUDI Wallet, and the eReceipt lands in the buyer's business wallet
- **Try it**: [EUDI Wallet payment demos](https://www.igrant.io/eudi-wallet-payments.html). Docs for [payment credential issuance](https://docs.igrant.io/docs/extensions/payment-credential-issuance), [banks](https://docs.igrant.io/docs/extensions/payment-authorisation-for-banks) and [merchants](https://docs.igrant.io/docs/extensions/payment-authorisation-for-merchants)

### EU Large-Scale Pilots and initiatives

- [WE BUILD](https://github.com/webuild-consortium): Wallet-Enabled Business and Identity Linked Demonstrators, the EUDI Wallet and EBW Large-Scale Pilot with 180+ organisations across 27 countries ([webuildconsortium.eu](https://www.webuildconsortium.eu/))
- **mDL4EU**: mobile driving licences in national EUDI Wallets (ISO/IEC 18013-5 and 18013-7), co-funded by the Digital Europe Programme, with 24 Member States, from November 2026
- [EWC](https://github.com/EWC-consortium): EU Digital Identity Wallet Consortium (completed 2025). Maintained the EWC RFCs and supported wallet interoperability and the EWC test bed
- [CRANE PCP](https://crane-pcp.eu/): cross-border health data with wallets, piloted in Sweden, Norway and Spain. iGrant.io led the consortium (completed March 2026)
- [EBSI](https://ec.europa.eu/digital-building-blocks/sites/display/EBSI): European Blockchain Services Infrastructure
- EBSI-VECTOR: Verifiable Credentials and Trusted Organisations Registry (2023-2024)
- [GovStack](https://govstack.global): Consent Building Block
- [MyData](https://mydata.org): human-centric personal data

### WE BUILD contributions

- **WP4 Architecture**: co-author of the conformance specifications [CS-01 Credential Issuance](https://github.com/webuild-consortium/wp4-architecture/blob/main/conformance-specs/cs-01-credential-issuance.md), [CS-02 Credential Presentation](https://github.com/webuild-consortium/wp4-architecture/blob/main/conformance-specs/cs-02-credential-presentation.md), [CS-03 Remote Qualified Signing with Wallet Units](https://github.com/webuild-consortium/wp4-architecture/blob/main/conformance-specs/cs-03-remote-signing-with-wallet-units.md) and [CS-04 Wallet Unit Attestation Lifecycle](https://github.com/webuild-consortium/wp4-architecture/blob/main/conformance-specs/cs-04-wua-lifecycle.md), and of [ADRs](https://github.com/webuild-consortium/wp4-architecture/tree/main/adr) on baseline protocols, business wallet unit attestation and lifecycle, and the credential offer endpoint registry
- **WP4 Interoperability Test Bed**: co-author of the [reference implementation specification](https://github.com/webuild-consortium/wp4-interop-test-bed/blob/main/docs/reference-implementation-interoperability-test-bed.md)
- **Attestation rulebooks**: [eReceipt rulebook](https://github.com/webuild-consortium/webuild-attestation-rulebooks-catalog/tree/main/rulebooks/rb-e-receipt), in the [rulebook explorer](https://webuild-consortium.github.io/webuild-attestation-rulebooks-catalog/)

### Selected repositories

- [webuild-consortium/wp4-architecture](https://github.com/webuild-consortium/wp4-architecture): WE BUILD ADRs, conformance specifications and the architecture blueprint
- [webuild-consortium/webuild-attestation-rulebooks-catalog](https://github.com/webuild-consortium/webuild-attestation-rulebooks-catalog): rulebooks and data schemas for WE BUILD attestations
- [webuild-consortium/PA4](https://github.com/webuild-consortium/PA4): payment and eReceipt issuance with EUDI and business wallets
- [L3-iGrant/skills](https://github.com/L3-iGrant/skills): Agent Skills for EUDI Wallet and European Business Wallet integrations (OpenID4VCI, OpenID4VP with DCQL, DC API, consent)
- [L3-iGrant/eudi-wallet-tracker](https://github.com/L3-iGrant/eudi-wallet-tracker): EUDI Wallet readiness status across the EU 27, EEA, UK and Switzerland
- [L3-iGrant/eudi-wallet-compliance](https://github.com/L3-iGrant/eudi-wallet-compliance): self-assessment toolkit for EUDI Wallet conformance (SD-JWT VC and mdoc/mDL per ETSI TS 119 472-1)
- [EWC-consortium/eudi-wallet-rfcs](https://github.com/EWC-consortium/eudi-wallet-rfcs): EUDI Wallet RFCs for EWC Large-Scale Pilot use cases
- [GovStackWorkingGroup/bb-consent](https://github.com/GovStackWorkingGroup/bb-consent): Consent Building Block for GovStack
- [decentralised-dataexchange/data-exchange-agreements](https://github.com/decentralised-dataexchange/data-exchange-agreements): Data Disclosure Agreement specifications

### Get in touch

- 🌐 [igrant.io](https://igrant.io)
- 📚 [docs.igrant.io](https://docs.igrant.io)
- 💼 [LinkedIn](https://www.linkedin.com/in/lalchandran/)
- 🆔 [ORCID](https://orcid.org/0000-0003-3944-6512)
- 🐦 [@lalchandran](https://twitter.com/lalchandran)
