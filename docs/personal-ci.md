# Personal CI and publishing

The personal repository runs the same unit and integration tests, container scan, and end-to-end Compose checks used for coursework. Pushes to `master` and pull requests do not publish packages. The scanned OCI image is retained for one day as a workflow artifact.

Publication is optional. A repository maintainer must have permission to redistribute the container contents before enabling it. In the personal repository, select **Actions → CI → Run workflow**, choose the `master` branch, and select `publish_image`. Leaving that option unchecked runs verification only.

The publish job runs after all three verification jobs succeed. It uploads the exact scanned image to `ghcr.io/andrew-berezovskyi/equipment-monitoring` using the repository’s GitHub token. It tags the image as `latest` and with the full commit SHA. Prefer the commit tag when reproducing a build. The workflow does not change package visibility or access settings.

The team package and earlier coursework evidence are documented in [the Lab 4 report](lab4-equipment-by-id.md). This workflow does not write to the university namespace.

[MIT license for this guide](../LICENSE.personal-ci.md)
