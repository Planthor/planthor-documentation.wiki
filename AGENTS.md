# Documentation contributor guidance

The English GitHub Wiki is the canonical source for Planthor's product requirements,
architecture, use cases, and ADRs. Read `Documentation-Governance.md` before editing.

- Write requirements as user stories with observable acceptance criteria.
- Use the domain vocabulary defined by `planthor-backend`; do not invent parallel terms.
- Verify architecture claims against current repositories before marking a page Active.
- Never add machine-local paths, credentials, tokens, or generated build output.
- Update API explanations from the build-generated OpenAPI contract.
- Create a new ADR when an accepted architecture decision changes.
- Run the sibling Docusaurus repository's Wiki checks and production build before push.
- English is canonical. Mark Vietnamese translations stale when their English source changes.
