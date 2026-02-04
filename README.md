# Kairos Workshop - Config Management Camp 2026

My working repository for the Kairos custom image building workshop at ConfigManagementCamp 2026. This project demonstrates how to create and build custom [Kairos](https://kairos.io) OS images using a simple Dockerfile and automated CI/CD pipeline.

## Overview

Building a custom Kairos-based operating system image with:
- **Base OS**: Ubuntu 24.04
- **Kubernetes Distribution**: K3s (v1.35.0+k3s1)
- **Architecture**: amd64
- **Output Format**: ISO image

Kairos is a cloud-native meta-Linux distribution that brings the benefits of the public cloud to your on-premises environment. It allows you to build immutable, bootable Kubernetes and Cloud images for your edge devices.

## What's Included

### Dockerfile

The [Dockerfile](Dockerfile) demonstrates how to create a custom Kairos image:

1. **Base Image**: Starts from Ubuntu 22.04 (upgradable to 24.04 via workflow)
2. **Custom Packages**: Installs essential tools:
   - `curl` - Command-line tool for transferring data
   - `vim` - Text editor
   - `htop` - Interactive process viewer
   - `git` - Version control system
3. **Kairosification**: Uses `kairos-init` to transform the base image into a Kairos OS with:
   - K3s provider for Kubernetes
   - Generic model configuration
   - Immutable OS capabilities
   - Cloud-init support

### CI/CD Pipeline

The [.github/workflows/release.yaml](.github/workflows/release.yaml) automates the build process using the official [Kairos Factory Action](https://github.com/kairos-io/kairos-factory-action).

#### Build Configuration

- **Trigger**: Automatically builds when a new release is created
- **Output**: ISO image with checksums
- **Registry**: Images are pushed to GitHub Container Registry (ghcr.io)
- **Versioning**: Uses release tag names for image versioning

## Getting Started

### Prerequisites

- Docker installed on your system
- (Optional) GitHub account for using the CI/CD pipeline

### Building Locally

To build the image locally using Docker:

```bash
docker build -t my-kairos-image:latest .
```

### Building via GitHub Actions

1. **Fork this repository**
2. **Create a new release**:
   ```bash
   git tag v1.0.0
   git push origin v1.0.0
   ```
3. **Create a GitHub release** from the tag
4. **Wait for the build** - The GitHub Actions workflow will automatically:
   - Build the Kairos image
   - Generate an ISO file
   - Create checksums
   - Publish artifacts to the release
   - Push the container image to ghcr.io

### Using the Built Image

Once built, you can:

1. **Download the ISO** from the GitHub release artifacts
2. **Flash to USB** or burn to CD/DVD
3. **Boot on target hardware** or in a VM
4. **Configure via cloud-init** during installation

## Customization

### Adding Packages

Edit the Dockerfile to include additional packages:

```dockerfile
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
      curl vim htop git \
      your-package-here \
    && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*
```

### Changing Kubernetes Version

Modify the `provider-k3s-version` in the Dockerfile or update the workflow configuration.

### Build Different Formats

Edit [.github/workflows/release.yaml](.github/workflows/release.yaml) to build other formats:

- Set `raw: true` for raw disk images
- Set `vhd: true` for Azure VM images
- Set `gce: true` for Google Compute Engine images
- Set `tar: true` for container tarballs

## Workshop Goals

Learning objectives:

1. ⬜ Understand the Kairos OS architecture
2. ⬜ Build a custom Kairos image with custom packages
3. ⬜ Set up automated builds with GitHub Actions
4. ⬜ Deploy and boot a Kairos system
5. ⬜ Configure Kairos using cloud-init

## Resources

- [Kairos Documentation](https://kairos.io/docs/)
- [Kairos GitHub Repository](https://github.com/kairos-io/kairos)
- [Kairos Factory Action](https://github.com/kairos-io/kairos-factory-action)
- [Config Management Camp 2026](https://cfgmgmtcamp.eu/)

## Tutorial

This repository follows the official workshop tutorial:
- **Stage 3**: [Integrating OS builds into CI/CD pipelines](https://github.com/jimmykarily/cfgmgmtcamp-kairos-workshop/blob/main/stage-3.md)
- [Complete Workshop Repository](https://github.com/jimmykarily/cfgmgmtcamp-kairos-workshop)

## Progress Notes

Following along with the workshop at Config Management Camp 2026.

**Event**: Config Management Camp 2026  
**Date**: February 4, 2026  
**Topic**: Building Custom Kairos OS Images

---

Happy building! 🚀
