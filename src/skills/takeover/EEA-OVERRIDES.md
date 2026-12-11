# EEA-Specific Overrides
<!-- EEA-Overrides-Version: 1.0 -->
<!-- Last-Sync: 2026-12-10 -->

## EEA repositories

- Use only verified identities for co-author trailers: the commit author data already in the branch, or the person's GitHub noreply address. Never guess an EEA email address.
- When the original work was another team's or a contractor's, tell the user before opening a replacement PR, and link the original PR in the description.
- The taken-over work meets the same gates as new work: Jenkins, SonarQube, CHANGELOG, and documentation (see the `file-pr` and `babysit-pr` overrides).
