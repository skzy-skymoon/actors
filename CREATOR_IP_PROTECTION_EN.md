# ACTORS Implementation Notes

> This document covers **implementation and distribution** concerns that are **not part of the core ACTORS specification** (see [SPEC.md](./SPEC.md)). Topics include ARP packaging, signing, PKI, commercial distribution, enterprise overlays, and migration strategy.
>
> This document is derived from and supersedes `docs/ROLE_SYSTEM_DESIGN.md` for these topics. The core data model and framework interface are defined in [SPEC.md](./SPEC.md).

---

## 1. ARP — Agent Role Package

**ARP** (Agent Role Package) is the **signed distribution format** for ACTORS assets. The relationship between ACTORS and ARP is analogous to "MCP specification" vs "MCP server packaging": the concepts and directory structure belong to **ACTORS**; packaging and distribution are encapsulated as **ARP**.

- **Extension**: `.arp`
- **Format**: ZIP
- **Purpose**: Enable creator signing, platform审核, paid distribution, and tamper-proof loading

### 1.1 Development Format vs Distribution Format

| Scenario | Format | Structure |
|----------|--------|-----------|
| **Development** (source of truth) | Directory | `actors/scenes/{sceneId}/` + `actors/characters/{roleId}/` — see SPEC.md §4 |
| **Development** (derived) | Optional | `manifest.json`, `role.json` (parsed from `ROLE.md`) |
| **Distribution** | `.arp` file | ZIP containing `manifest.json`, `role.json`, `signatures/` |

### 1.2 `.arp` Internal Structure

```
xxx.arp (ZIP)
├── manifest.json        # Metadata (optional for MVP, required for signed distribution)
├── role.json            # Required; free = plaintext, paid = encrypted
├── ROLE.md              # Optional; human-readable source
├── signatures/          # Required for signed distribution
│   ├── creator          # Creator signature
│   └── platform         # Platform signature
└── (optional) schemas/
```

**MVP**: May contain only `role.json` (or `ROLE.md`); signatures and manifest are not required until platform/commercial phase.

### 1.3 `manifest.json` Schema

```json
{
  "$schema": "https://spec.agentrole.org/manifest/v1.json",
  "arpVersion": "1.0",
  "roleId": "pentest_engineer",
  "name": "Security Engineer",
  "version": "1.0.0",
  "creator": {
    "id": "creator_xxx",
    "publicKeyId": "key_xxx"
  },
  "platform": {
    "id": "platform_xxx",
    "publicKeyId": "platform_key_v1"
  },
  "pricing": {
    "isEncrypted": false,
    "price": 0
  },
  "createdAt": "2025-03-14T00:00:00Z",
  "auditedAt": "2025-03-14T01:00:00Z",
  "crypto": {
    "signatureAlgorithm": "ECDSA-P256",
    "hashAlgorithm": "SHA-256"
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `$schema` | string | JSON Schema URI for validation |
| `arpVersion` | string | ARP package format version |
| `roleId` | string | Unique role identifier (lowercase, hyphens) |
| `name` | string | Display name |
| `version` | string | Semantic version |
| `creator` | object | Creator information |
| `creator.id` | string | Creator platform account ID |
| `creator.publicKeyId` | string | Creator public key ID |
| `platform` | object | Platform information |
| `platform.id` | string | Platform identifier |
| `platform.publicKeyId` | string | Platform public key ID |
| `pricing` | object | Pricing information |
| `pricing.isEncrypted` | bool | Whether paid and encrypted |
| `pricing.price` | number | Price (0 = free) |
| `createdAt` | string | ISO8601 creation timestamp |
| `auditedAt` | string | ISO8601 audit approval timestamp |
| `crypto` | object | Cryptographic algorithms |

### 1.4 `role.json` Schema

```json
{
  "$schema": "https://spec.agentrole.org/role/v1.json",
  "persona": {
    "systemPromptHead": "You are a professional security expert..."
  },
  "skills": {
    "phases": [
      {"id": "information_gathering", "name": "Information Gathering", "description": ""}
    ],
    "resultTypes": [],
    "recommendedTools": ["nmap", "sqlmap", "zap"],
    "config": {},
    "reflectionPromptTemplate": "...",
    "executionPrinciples": "..."
  }
}
```

---

## 2. Dual Signature Mechanism

### 2.1 Signature Scope

```
content_to_sign = canonical_json(manifest) || canonical_json(role)
digest = hash(content_to_sign)
```

- `canonical_json`: Canonical JSON serialization (sorted fields, no extra whitespace)
- `role`: Free = plaintext `role.json`; Paid = pre-encryption plaintext

Both creator and platform sign the **same** `content_to_sign`.

### 2.2 Signing Flow

```
Creator creates manifest.json + role.json
    ↓
Creator signs with private key → signatures/creator
    ↓
Creator uploads: manifest.json + role.json + signatures/creator
    ↓
Platform receives, audits (content compliance, security detection)
    ↓
Audit passed (platform may verify creator signature first)
    ↓
Platform signs with private key → signatures/platform
    ↓
Platform stores complete ARP package
```

### 2.3 Verification Flow (Host Loading)

```
1. Parse .arp → manifest.json, role.json, signatures/
2. If pricing.isEncrypted:
   - Decrypt role.json with purchaser private key → role_raw
3. Else: role_raw = role.json
4. content_to_sign = canonical_json(manifest) || canonical_json(role_raw)
5. digest = hash(content_to_sign)
6. Verify signatures/creator: verify(creator_public_key, creator_sig, digest)
7. Verify signatures/platform: verify(platform_public_key, platform_sig, digest)
8. Both pass → load Role; either fail → reject
```

### 2.4 Anti-circumvention

- No platform signature → verification fails
- Forged platform signature → impossible without platform private key
- Therefore all valid ARP must go through platform audit and signing

---

## 3. Platform Audit

### 3.1 Audit Timing

Platform audits **before signing**, not after.

### 3.2 Audit Dimensions

| Dimension | Description |
|-----------|-------------|
| Content compliance | No illegal, harmful, or malicious content |
| Security detection | Prompt injection, privilege escalation, sensitive info leakage |
| Format validation | `manifest.json` and `role.json` conform to Schema |
| Similarity check | Detect plagiarism against existing roles (optional) |

---

## 4. PKI Design

### 4.1 Key Roles

| Role | Key | Purpose |
|------|-----|---------|
| **Creator** | Private | Sign ARP, prove authorship |
| **Creator** | Public | Platform stores; host verifies `creator_signature` |
| **Platform** | Private | Sign ARP, prove audit |
| **Platform** | Public | Built into host or fetched from platform; verify `platform_signature` |
| **Purchaser** | Private | Decrypt paid role.json |
| **Purchaser** | Public | Platform stores; used to encrypt during purchase |

### 4.2 Creator Key Management

- Platform provides Web/desktop key generation tool (e.g., Web Crypto API)
- Key pair generated client-side; private key never uploaded
- Public key uploaded to platform, bound to creator account
- Private key loss: cannot sign new ARP with that identity; must regenerate

### 4.3 Platform Key Management

- Platform holds its own key pair; private key in HSM or encrypted storage
- Platform public key: built into host (compiled) or fetched on first launch and cached

### 4.4 Algorithm Recommendations

| Purpose | Algorithm |
|---------|-----------|
| Signing | ECDSA P-256 or Ed25519 |
| Hashing | SHA-256 |
| Encryption (paid role.json) | AES-256-GCM, key encrypted with purchaser public key (RSA-OAEP or ECIES) |

---

## 5. Free vs Paid Distribution

### 5.1 Free ARP

| Item | Description |
|------|-------------|
| `role.json` | Plaintext |
| Signatures | Required: `signatures/creator` + `signatures/platform` |
| Distribution | Platform provides `.arp` download directly |
| Usage | Any user downloads and uses |

### 5.2 Paid ARP

| Item | Description |
|------|-------------|
| `role.json` | Encrypted with purchaser public key |
| Signatures | Required: dual signature (covers pre-encryption plaintext) |
| Distribution | Platform encrypts with purchaser public key, generates user-specific `.arp` |
| Usage | Only holder of corresponding private key can decrypt and use |

### 5.3 Purchase Flow

```
Purchaser places order
    ↓
Platform reads purchaser public key
    ↓
role_encrypted = encrypt(purchaser_public_key, role_plain)
    ↓
Generate .arp: manifest.json + role_encrypted + signatures/
    ↓
Deliver to purchaser
```

**Note**: Signatures are generated at audit time, covering `role_plain`. Purchase only encrypts `role.json`; signatures remain unchanged.

---

## 6. Storage & Loading

### 6.1 Path Planning

| Scenario | Path | Description |
|----------|------|-------------|
| Development | `PROJECT_ROOT/actors/characters/{roleId}/` | Directory format |
| Production — Built-in | `{install_path}/actors/characters/{roleId}/` | Bundled with application |
| Production — User-installed | `{INSTALL_ROOT}/roles/{roleId}.arp` | Downloaded ARP packages |

### 6.2 Loading Priority

```
1. If INSTALL_ROOT/roles/{roleId}.arp exists → load (verify signatures, decrypt if paid)
2. Else if built-in actors/characters/{roleId}/ exists → load (prefer ROLE.md)
3. Else → Role not found
```

---

## 7. Enterprise Overlay

### 7.1 Concept

Enterprise/deployment-specific customizations are applied as an **overlay** at runtime, without modifying the creator's ARP package:

```
effective = compose(arpReadOnly, enterpriseConfig, enterprisePolicies, enterpriseResources)
```

Merge priority: **Enterprise context > Character defaults > Global defaults**. Keys not overridden retain upstream values.

### 7.2 Configuration vs Norms

Enterprise customizations fall into two categories:

| Type | Typical Content | Nature |
|------|----------------|--------|
| **Configuration** (Preferences) | Tone, verbosity, language, UI/channel switches | Experience & expression; not compliance-bearing |
| **Norms** (Policies) | Authorization scope, mandatory report sections, approval workflows, data classification | Institutional & compliance; often requires audit trail |

Recommendation: store in separate files or namespaces (e.g., `enterprise/config/` vs `enterprise/policies/`).

### 7.3 Read-only ARP

- Runtime loads `.arp` as read-only
- Enterprise customizations written to external paths (e.g., `INSTALL_ROOT/...`)
- ARP can always be verified and rolled back independently
- Enterprise template/policy updates do **not** require creator re-signing

### 7.4 Enterprise Export (Open Question)

Options for exporting enterprise customizations:

| Format | Pros | Cons |
|--------|------|------|
| Directory/config only | Simple, no new format | No "product" feel |
| Bundle with ARP | One-shot delivery of "character + org rules" | May confuse ARP ownership |
| Separate package type (e.g., `.opp`) | Clean separation, independently auditable | Additional spec and toolchain |

**Recommended evolution**: Start with directory-based export; introduce formal packaging when cross-organization exchange demand emerges.

---

## 8. Implementation Phases

### Phase 1 (MVP): Core Structure

- Define Character and Scene data structures
- Human-readable first: `ROLE.md` (YAML frontmatter + Markdown) as primary format
- Scene package with `scenario.json` + `WORKFLOW.md`
- Domain migration into ACTORS scene/character packages
- Single-agent multi-role (role switching in one session)

### Phase 2: Dual Signature & Verification

- Creator key generation tools
- Platform key and signing infrastructure
- Dual signature verification in host
- Free ARP complete flow: create → audit → sign → distribute → verify → load

### Phase 3: Paid & Encrypted

- Purchaser key management
- Paid ARP encryption/decryption flow
- Platform purchase and distribution APIs

### Phase 4: Platform & Ecosystem

- Platform audit workflow and tools
- ARP marketplace: search, purchase, rating
- Creator dashboard, analytics
- Scenario Pack (`.spack`) bundling multiple ARPs

---

## 9. Open Questions

| Question | Status |
|----------|--------|
| ARP resource scope (what goes inside) | MVP: ROLE.md + optional skills; extended resources deferred |
| Phases/resultTypes decoupling | MVP: optional; future: reference-based |
| OpenAPI → MCP integration path | Design complete; implementation deferred |
| Enterprise export format | Directory-based for MVP; formal packaging when demand emerges |
| Scene Pack (`.spack`) bundling | Design documented; implementation deferred |

---

*This document version: v0.1. For the core ACTORS specification, see [SPEC.md](./SPEC.md).*
