# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Replace the allow-all egress policy of the CSI controller with a CiliumNetworkPolicy limited to the kube-apiserver and vCenter, and deny its ingress.
- Update carvel-dev/vendir to v0.47.0 (giantswarm/vsphere-csi-driver-app#275)
- Update architect to v10.17.5 (giantswarm/vsphere-csi-driver-app#274)
- Update upstream vsphere-csi-driver chart to v3.8.1.
- Update architect to v10.19.0 (giantswarm/vsphere-csi-driver-app#281)

## [3.5.0] - 2026-11-11

### Changed

- Create the vendir update issue as the `giantswarm-project-automation` GitHub App instead of architectbot's `ISSUE_AUTOMATION` token, and take the board item when the board's auto-add adds it first (giantswarm/giantswarm#38800).
- Update upstream vsphere-csi-driver chart to v3.8.0.
- Use the `giantswarm-release` GitHub App instead of the taylorbot personal access token to push sync commits.
- Use `vendir` to vendor the upstream manifest, and move all patches into the `sync` directory.
- Pin the upstream version in `vendir.yml` instead of `Chart.yaml`. The chart version is no longer overwritten with the upstream version during a sync.
- Update architect to v10.10.0 (giantswarm/vsphere-csi-driver-app#221)
- Update architect to v10.11.1 (giantswarm/vsphere-csi-driver-app#222)
- Update architect to v10.12.0 (giantswarm/vsphere-csi-driver-app#225)
- Update architect to v10.12.1 (giantswarm/vsphere-csi-driver-app#226)
- Update architect to v10.12.2 (giantswarm/vsphere-csi-driver-app#228)
- Add Github action to create an issue in `giantswarm/giantswarm` for Team Rocket on vendir updates.
- Update architect to v10.13.0 (giantswarm/vsphere-csi-driver-app#232)
- Update architect to v10.13.1 (giantswarm/vsphere-csi-driver-app#233)
- Update architect to v10.13.5 (giantswarm/vsphere-csi-driver-app#236)
- Use Linux tools to manipulate chart label instead of an inscrutable Perl command.
- Update architect to v10.14.7 (giantswarm/vsphere-csi-driver-app#239)
- Update actions/create-github-app-token to v3.3.0 (giantswarm/vsphere-csi-driver-app#250)
- Update architect to v10.14.18 (giantswarm/vsphere-csi-driver-app#251)
- Improve changelog generation script.
- Update architect to v10.16.3 (giantswarm/vsphere-csi-driver-app#254)
- Update architect to v10.16.6 (giantswarm/vsphere-csi-driver-app#258)
- Update architect to v10.16.7 (giantswarm/vsphere-csi-driver-app#259)
- Update architect to v10.17.4 (giantswarm/vsphere-csi-driver-app#266)
- Update mikefarah/yq to v4.54.3 (giantswarm/vsphere-csi-driver-app#264)

### Fixed

- The `helm.sh/chart` label is valid for long chart versions: the 63-character cut trims the whole trailing run of `-`, `.` and `_`.
- Fix changelog generation script.

## [3.4.6] - 2026-08-07

### Changed

- Update dependency kubernetes-sigs/vsphere-csi-driver to v3.7.3

## [3.4.5] - 2026-08-03

### Changed

- Update dependency kubernetes-sigs/vsphere-csi-driver to v3.7.2.
- chore: update values schema to ensure chart passes validation
- Helpers: Replace `+` in version label.

## [3.4.4] - 2026-06-15

### Changed

- Update app icon to the Giant Swarm vSphere icon (`https://s.giantswarm.io/app-icons/vsphere/2/icon-light.png`), replacing the upstream third-party logo.

## [3.4.3] - 2025-12-19

### Changed

- Update upstream chart to `v3.3.1`
- Make deployment `affinity` and `tolerations` configurable in `values.yaml`.

## [3.4.2] - 2025-03-17

### Fixed

- Correct kubectl image tag.

### Removed

- Remove superfluous update script.

## [3.4.1] - 2025-03-10

### Changed

- Update CircleCI config.

## [3.4.0] - 2025-03-10

### Added

- Add upstream chart at `v3.3.0`.
- Add repo scaffolding to generate the chart.

[Unreleased]: https://github.com/giantswarm/vsphere-csi-driver-app/compare/v3.5.0...HEAD
[3.5.0]: https://github.com/giantswarm/vsphere-csi-driver-app/compare/v3.4.6...v3.5.0
[3.4.6]: https://github.com/giantswarm/vsphere-csi-driver-app/compare/v3.4.5...v3.4.6
[3.4.5]: https://github.com/giantswarm/vsphere-csi-driver-app/compare/v3.4.4...v3.4.5
[3.4.4]: https://github.com/giantswarm/vsphere-csi-driver-app/compare/v3.4.3...v3.4.4
[3.4.3]: https://github.com/giantswarm/vsphere-csi-driver-app/compare/v3.4.2...v3.4.3
[3.4.2]: https://github.com/giantswarm/vsphere-csi-driver-app/compare/v3.4.1...v3.4.2
[3.4.1]: https://github.com/giantswarm/vsphere-csi-driver-app/compare/v3.4.0...v3.4.1
[3.4.0]: https://github.com/giantswarm/vsphere-csi-driver-app/releases/tag/v3.4.0
