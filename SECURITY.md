# Security Policy

## Client Data Security

Agentic Behavior Analysis supports clinical work that involves protected health information (PHI). Data security is critical and legally required.

### Principles

1. **No client data in commits** — Never commit session data, assessment records, or any data containing client information to version control
2. **Pseudonyms always** — All examples, templates, and agent outputs use pseudonyms or placeholders, never real client names or identifiers
3. **Local data only** — Client data stays on the practitioner's local machine. Agents process data in-session only.
4. **HIPAA compliance** — All data handling recommendations comply with HIPAA requirements for protected health information
5. **Encryption at rest** — Recommend encrypting client data files on disk
6. **Access controls** — Clinical records should be accessible only to authorized personnel

### What to Report

If you discover that:
- An agent or skill inadvertently encourages storing client PHI in version control
- A hook transmits client data to external services
- A template or example contains real (non-pseudonymized) client information
- Any component could lead to a breach of client confidentiality
- An agent provides clinical guidance that contradicts the BACB Ethics Code

Please report it responsibly.

### Reporting

Email security concerns to the repository maintainer. Include:
- Description of the concern
- Steps to reproduce
- Potential impact on client confidentiality or clinical safety

### Scope

This policy covers the Agentic Behavior Analysis codebase only. It does not replace your organization's HIPAA compliance requirements, state-specific regulations, or applicable data protection laws (HIPAA, FERPA, state mental health privacy laws, etc.).
