# Dependency inventory / Inventaire des dépendances

Observed locally on 2 January 2027, Python 3.12.16; not a lockfile, SBOM, vulnerability audit or guarantee of availability. Sixteen repositories pin jsonschema==4.26.0 in requirements.txt; eight technical prototypes use no requirements.txt and Community is documentation only. ROS 2 native runtime is not installed/tested.

| Package | Observed version | Local package metadata license |
|---|---|---|
| jsonschema | 4.26.0 | MIT |
| attrs | 26.1.0 | MIT |
| referencing | 0.37.0 | MIT |
| rpds-py | 2026.6.3 | MIT |
| jsonschema-specifications | 2025.9.1 | MIT |
| setuptools (ROS build environment) | 84.2.1 | MIT |

Declared direct dependency is pinned, transitive versions are not locked. Review actual upstream licenses, advisories, reproducible installation and package hashes before release. GitHub Actions checkout/setup-python currently use major-version tags, not immutable SHAs; review trusted versions and pinning before enabling recurring CI. No dependency or workflow version has been changed in this audit.

Seize dépôts utilisent jsonschema version fixée ; dépendances transitives non verrouillées. Les métadonnées locales ne suffisent pas à établir l'absence de vulnérabilité. Revue des avis, provenance et licences nécessaire avant release.
