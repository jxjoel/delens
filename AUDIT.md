# Release review notes

The previous audit covered a different build and application ID.
This clean snapshot excludes the development Git history and private test
artifacts. Do not import the old history into the public repository.

- **STATIC ONLY** — Previous dependency screening identified advisories
  affecting Gradle or patcher classpaths for Bouncy Castle, Guava, jose4j,
  JDOM and Commons Lang. Reachability remains unresolved. Recheck tooling
  and the new release dependencies before distribution.
- **STATIC ONLY** — External receiver identity is based on the Google app
  package and matching activities. The browser and receiver control data
  after handoff. Review [provider boundaries](docs/providers.md).
- **NOT TESTED** — Android device installation, camera, provider handoff,
  real traffic and browser behavior for this version. Complete the
  [checklist](docs/testing.md) before recommending public use.
- **NOT TESTED** — GitHub publishing and live source import. Use a trusted
  signing key for long-term distribution. A source snapshot alone does
  not establish publisher identity.
