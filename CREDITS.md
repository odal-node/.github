# Credits

Odal Node builds on other people's open-source work and is tested against it. This
page names the projects that do the most for it and what each one does here. Each
project keeps its own licence; see its repository.

A project is listed when it meets one of the five tests below, one per section.

## Upstream maintainers who fixed what we reported

| Project | Maintained by | Its role in Odal Node |
|---|---|---|
| [xml-sec](https://github.com/structured-world/xml-sec) | [@polaz](https://github.com/polaz) at [Structured World](https://github.com/structured-world) | A pure-Rust implementation of XMLDSig, XMLEnc and C14N. `dpp-engine` uses it to verify the signatures on EU Trusted Lists. |
| [eudi-lib-jvm-sdjwt-kt](https://github.com/eu-digital-identity-wallet/eudi-lib-jvm-sdjwt-kt) | [EU Digital Identity Wallet](https://github.com/eu-digital-identity-wallet) | One of two independent SD-JWT implementations `dpp-core` is tested against: it reads the SD-JWTs `dpp-core` issues, and `dpp-core` must read the ones it issues. |

## Reference implementations and test suites `dpp-core` is tested against

`dpp-core`'s CI runs its output through each of these, and through the EU SD-JWT
library above, on every push and pull request. None of them shares code with
`dpp-core`, so a misreading of a specification in our code has to get past an
implementation that read the specification separately.

| Project | Maintained by | What it checks |
|---|---|---|
| [DSS (Digital Signature Service)](https://github.com/esig/dss) | European Commission | Validates the JAdES signatures `dpp-core` produces and reports what each one is |
| [jose](https://github.com/panva/jose) | [@panva](https://github.com/panva) | Reads the credentials and presentations `dpp-core` secures with JWS, and signs ones `dpp-core` must read |
| [go-cose](https://github.com/veraison/go-cose) | [Veraison](https://github.com/veraison) | Reads the credentials and presentations `dpp-core` secures with COSE, and signs ones `dpp-core` must read |
| [@sd-jwt/core](https://github.com/openwallet-foundation-labs/identity-common-ts) | OpenWallet Foundation Labs | The second independent SD-JWT implementation, tested in both directions like the first |
| [@owf/token-status-list](https://github.com/openwallet-foundation-labs/identity-common-ts) | OpenWallet Foundation Labs | Reads the Status List Tokens `dpp-core` accepts and refuses, and the draft specification's own test vectors |
| [GS1 Barcode Syntax Engine](https://github.com/gs1/gs1-syntax-engine) | GS1 | Judges every GS1 Digital Link `dpp-core` builds against GS1's own syntax rules |
| [aas-core3.0](https://github.com/eclipse-aascw/aas-core3.0-python) | [Eclipse AAS Core Works](https://github.com/eclipse-aascw) | Reads the Asset Administration Shell environments `dpp-core` exports |
| [aas-test-engines](https://github.com/admin-shell-io/aas-test-engines) | Industrial Digital Twin Association (IDTA) | Runs IDTA's own tests over the same environments |
| [pyld](https://github.com/digitalbazaar/pyld) | Digital Bazaar | Expands every JSON-LD context and document `dpp-core` emits, as one of two independent JSON-LD 1.1 processors |
| [Titanium JSON-LD](https://github.com/filip26/titanium-json-ld) | [@filip26](https://github.com/filip26) | The second independent JSON-LD 1.1 processor, over the same contexts and documents |
| [json-schema-validator](https://github.com/networknt/json-schema-validator) | [@networknt](https://github.com/networknt) | Judges the battery documents `dpp-core` makes against the European Commission's JSON Schemas |
| [Apache Jena](https://github.com/apache/jena) | Apache Software Foundation | Judges the same documents, as linked data, against the Commission's SHACL shapes and CIRPASS-2's |
| [serde_json_canonicalizer](https://github.com/evik42/serde-json-canonicalizer) | [@evik42](https://github.com/evik42) | A second RFC 8785 implementation, which must give the same bytes to sign |
| [ring](https://github.com/briansmith/ring) | [@briansmith](https://github.com/briansmith) | A separate implementation of the signature algorithms, which must accept what `dpp-core` signs |
| [DID Test Suite](https://github.com/w3c/did-test-suite) | W3C | Runs the DID documents `dpp-core` produces through the W3C's own tests |
| [VC-JOSE-COSE Test Suite](https://github.com/w3c/vc-jose-cose-test-suite) | W3C | Runs `dpp-core`'s issuer and verifier through the W3C's own tests. [dpp-interop](https://github.com/odal-node/dpp-interop) runs each `dpp-core` release through it and publishes the result |

## Suites and validators run against Odal Node outside `dpp-core`'s CI

Each has been run against our software, and the result can be read in public.

| Project | Maintained by | What it checks |
|---|---|---|
| [GS1 Resolver test suite](https://ref.gs1.org/test-suites/resolver/) | GS1 | Run in full against a `dpp-engine` node, and the requests it makes are replayed in `dpp-engine`'s CI. The result is in `dpp-engine`'s [GS1 resolver conformance record](https://github.com/odal-node/dpp-engine/blob/main/docs/architecture/GS1_RESOLVER_CONFORMANCE.md) |
| [Schemathesis](https://github.com/schemathesis/schemathesis) | [Schemathesis](https://github.com/schemathesis) | Sends requests generated from `dpp-engine`'s OpenAPI contract to a running node every night, and checks each response against the contract |
| [DPP validator](https://github.com/CIRPASS-2/dpp-validator) | [CIRPASS-2](https://github.com/CIRPASS-2) | Run over the passports `dpp-core` emits. What it reported, and what that can and cannot show, is in [dpp-core#658](https://github.com/odal-node/dpp-core/issues/658) |
| [dpplint](https://github.com/OwnYourData/dpplint) | [OwnYourData](https://github.com/OwnYourData) | Run against a `dpp-engine` node. It could not check a passport's signature, because a plain JSON read was not exactly what had been signed. [dpp-engine#853](https://github.com/odal-node/dpp-engine/issues/853) has the result and the change it led to |

## Single-maintainer libraries in the signing and validation path

Each is published by one maintainer and decides an outcome a passport depends on.

| Project | Maintained by | Its role in Odal Node |
|---|---|---|
| [serde_jcs](https://github.com/l1h3r/serde_jcs) | [@l1h3r](https://github.com/l1h3r) | RFC 8785 canonical JSON: the exact bytes behind every passport signature (`dpp-core`) |
| [cbor4ii](https://github.com/quininer/cbor4ii) | [@quininer](https://github.com/quininer) | CBOR encoding: the exact bytes behind every COSE_Sign1 signature (`dpp-core`) |
| [jsonschema](https://github.com/Stranger6667/jsonschema) | [@Stranger6667](https://github.com/Stranger6667) | Validates every passport against its product group's JSON Schema (`dpp-core`) |
| [bs58](https://github.com/Nullus157/bs58-rs) | [@Nemo157](https://github.com/Nemo157) | Base58: how a `did:key` and a `did:webvh` history write down a public key (`dpp-core`) |
| [qrcode](https://github.com/kennytm/qrcode-rust) | [@kennytm](https://github.com/kennytm) | Renders the QR code printed on the product (`dpp-engine`) |
| [x509-verify](https://github.com/bhesh/x509-verify) | [@bhesh](https://github.com/bhesh) | Checks certificate-chain signatures when the node verifies an electronic seal (`dpp-engine`; sealing is experimental) |

## Schemas, models and test vectors we copy or read

Other people wrote these. A copy is kept unchanged beside a note of its source, and is
used in tests only. What is read is fetched by CI and never stored in our repositories.

| Source | Published by | Licence | What it is used for |
|---|---|---|---|
| [Battery passport model 1.0.0](https://single-market-economy.ec.europa.eu/single-market/digital-product-passport_en) | European Commission | EUPL-1.2 | Read: the schemas, shapes and vocabularies that `dpp-core`'s battery documents are judged against |
| [openepcis-dpp-ready](https://github.com/openepcis/openepcis-dpp-ready) | [OpenEPCIS](https://github.com/openepcis) | Apache-2.0 | Read: it keeps the copy of that release which CI fetches, since the Commission's own link serves a newer one |
| Battery [ontology and shapes](https://github.com/CIRPASS-2/ontologies-battery), and the [ontologies beneath them](https://github.com/CIRPASS-2/ontologies-docs) | [CIRPASS-2](https://github.com/CIRPASS-2) | Apache-2.0 | Read: a second set of rules for the same documents |
| [Asset Administration Shell schemas](https://github.com/admin-shell-io/aas-specs-metamodel) | Industrial Digital Twin Association (IDTA) | CC BY 4.0 | Copied: every exported shell must satisfy metamodels 3.0, 3.1 and 3.2 |
| [JAdES schemas](https://forge.etsi.org/rep/esi/x19_182_JAdES) | ETSI | BSD-3-Clause | Copied: the headers of every JAdES signature are checked against them |
| Contexts for [credentials](https://github.com/w3c/vc-data-model), [DIDs](https://github.com/w3c/did) and [controlled identifiers](https://github.com/w3c/cid) | W3C | W3C Software and Document License | Copied: the JSON-LD documents we write refer to them |
| [VC-JOSE-COSE Test Suite](https://github.com/w3c/vc-jose-cose-test-suite) | W3C | W3C Software and Document License | Copied: its keys and signed credentials |
| [JSON Schema Test Suite](https://github.com/json-schema-org/JSON-Schema-Test-Suite) | [JSON Schema](https://github.com/json-schema-org) | MIT | Copied: the cases for each keyword our schemas use |
| [Wycheproof](https://github.com/C2SP/wycheproof) | [C2SP](https://github.com/C2SP) | Apache-2.0 | Copied: signatures made to break a verifier |
| [did:webvh Test Suite](https://github.com/decentralized-identity/didwebvh-test-suite) | Decentralized Identity Foundation | Apache-2.0 | Copied: key histories that must be read, and ones that must be refused |
| [didwebvh-rs](https://github.com/decentralized-identity/didwebvh-rs) and [didwebvh-ts](https://github.com/decentralized-identity/didwebvh-ts) | Decentralized Identity Foundation | Apache-2.0 | Run by hand once: `dpp-core` must read the key history each wrote, and each accepted one that `dpp-core` wrote |
| [Link list schema](https://github.com/gs1/linkset) | GS1 | Apache-2.0 | Copied: the link lists that `dpp-engine`'s resolver serves are checked against it |
| [Resolver description schema](https://ref.gs1.org/standards/resolver/) | GS1 | None stated in the file | Copied: the description file that `dpp-engine`'s resolver serves is checked against it |

Two public readings of the European passport standards guide the passport header planned
in [dpp-core#871](https://github.com/odal-node/dpp-core/issues/871): OwnYourData's
[criteria](https://github.com/OwnYourData/dpp-criteria) and
[passport service](https://github.com/OwnYourData/dpp-service-public) (Apache-2.0), and IDTA's
[passport annex](https://industrialdigitaltwin.io/aas-specifications/IDTA-01001/v3.2/annex/dpp.html)
(CC BY 4.0). No conformance to those standards is claimed.

The vocabularies whose terms our code names each have a record of owner, licence and
what was read, in [dpp-vocab](https://github.com/odal-node/dpp-core/tree/main/crates/dpp-vocab/vocabularies).

Every other dependency is declared in its repository's manifest (`Cargo.toml` or `package.json`).
