# Release readiness / Préparation des versions

Snapshot — 2 January 2027. All listed PRs were verified open, draft, unmerged, targeting main and public. 25/25 review proposals; 24 technical test suites, 243 local tests rerun against 135 technique files whose Git blob identities were checked. Community is documentation only. No hosted CI result, release, approval, medical capability, security certification or entitlement to a sponsorship is asserted.

Point de contrôle : 25 propositions, 24 suites techniques et 243 tests locaux. Revue indépendante des droits, dépendances, sécurité et qualité encore nécessaire. Les illustrations conceptuelles restent exclues jusqu'à revue distincte.

| Repository / Dépôt | Draft PR | Local tests / Tests locaux |
|---|---|---:|
| icik-robotics-community | [#1](https://github.com/Icikonshop/icik-robotics-community/pull/1) | Documentation |
| icik-robot-components | [#1](https://github.com/Icikonshop/icik-robot-components/pull/1) | 11 |
| icik-robotics-specifications | [#1](https://github.com/Icikonshop/icik-robotics-specifications/pull/1) | 7 |
| icik-robot-simulator | [#1](https://github.com/Icikonshop/icik-robot-simulator/pull/1) | 9 |
| icik-robot-brain-package | [#1](https://github.com/Icikonshop/icik-robot-brain-package/pull/1) | 10 |
| icik-robot-brain-api | [#1](https://github.com/Icikonshop/icik-robot-brain-api/pull/1) | 7 |
| icik-robot-brain-sdk | [#1](https://github.com/Icikonshop/icik-robot-brain-sdk/pull/1) | 8 |
| icik-robot-connectors | [#1](https://github.com/Icikonshop/icik-robot-connectors/pull/1) | 10 |
| icik-robot-connectors-registry | [#1](https://github.com/Icikonshop/icik-robot-connectors-registry/pull/1) | 8 |
| icik-ai-model-adapters | [#1](https://github.com/Icikonshop/icik-ai-model-adapters/pull/1) | 9 |
| icik-robot-skills | [#1](https://github.com/Icikonshop/icik-robot-skills/pull/1) | 13 |
| icik-robot-examples | [#1](https://github.com/Icikonshop/icik-robot-examples/pull/1) | 8 |
| icik-robotics-urdf | [#1](https://github.com/Icikonshop/icik-robotics-urdf/pull/1) | 17 |
| icik-robotics-ros2 | [#1](https://github.com/Icikonshop/icik-robotics-ros2/pull/1) | 15 |
| icik-robotics-safety | [#1](https://github.com/Icikonshop/icik-robotics-safety/pull/1) | 12 |
| icik-robot-security-standard | [#1](https://github.com/Icikonshop/icik-robot-security-standard/pull/1) | 12 |
| icik-robot-security-sdk | [#1](https://github.com/Icikonshop/icik-robot-security-sdk/pull/1) | 13 |
| icik-robot-security-tests | [#1](https://github.com/Icikonshop/icik-robot-security-tests/pull/1) | 7 |
| icik-robotics-benchmarks | [#1](https://github.com/Icikonshop/icik-robotics-benchmarks/pull/1) | 10 |
| icik-robotics-academy-open | [#1](https://github.com/Icikonshop/icik-robotics-academy-open/pull/1) | 9 |
| icik-robotics-health-open | [#1](https://github.com/Icikonshop/icik-robotics-health-open/pull/1) | 10 |
| icik-robotics-bionics-open | [#1](https://github.com/Icikonshop/icik-robotics-bionics-open/pull/1) | 9 |
| icik-robotics-solidarity-open | [#1](https://github.com/Icikonshop/icik-robotics-solidarity-open/pull/1) | 9 |
| icik-robotics-datasets | [#1](https://github.com/Icikonshop/icik-robotics-datasets/pull/1) | 9 |
| icik-security-connect | [#1](https://github.com/Icikonshop/icik-security-connect/pull/1) | 11 |

## Proposed review gates / Portes de validation proposées

1. Review rights, attribution, excluded inventions and artwork separately; verify actual license scope. / Revue PI, licences et visuels.
2. Check dependencies and advisories, including transitive versions; confirm CI configuration and branch protection. / Revue dépendances, CI et protections.
3. Run native ROS 2/URDF validation where applicable; confirm maintainer metadata. / Validation ROS native et contact mainteneur.
4. Review code and tests, cross-repository contracts, docs and limitations. / Revue technique et contractuelle.
5. Resolve billing independently; only then run hosted checks as approved. No paid change in this proposal. / Régularisation indépendante, puis CI selon validation.
6. Approve and merge coherent dependency groups, then tag releases after review; never infer that review has passed from a draft. / Approbation, fusion et versions après revue.

## Suggested sequence / Ordre proposé

- Community and Components; Specifications before Simulator.
- Brain Package → API → SDK; Connectors → Registry; AI Model Adapters independently.
- Skills → Examples; URDF → ROS 2.
- Safety; Security Standard → SDK → Tests and Security Connect; Simulator → Benchmarks and Datasets.
- Academy, Health, Bionics, Solidarity: educational or synthetic nonclinical scope only.

No change to the actual license grant or repository visibility is made by this readiness matrix.
