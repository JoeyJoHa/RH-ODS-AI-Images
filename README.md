# Red Hat OpenShift Data Science AI Images

This repository contains optimized container images for Red Hat OpenShift Data Science (RHOAI) and Open Data Hub (ODH) workbenches. The images are built with CUDA support for GPU-accelerated AI/ML workloads.

## Overview

This project provides production-ready base images that combine:

- **Red Hat Universal Base Image 9 (UBI9)** - Enterprise-grade foundation
- **Python 3.11** - Latest stable Python with performance improvements
- **CUDA 12.2.2** - NVIDIA GPU acceleration support
- **PyTorch 2.2** - Deep learning framework with CUDA integration
- **Data Science Stack** - Common ML/AI packages (scikit-learn, pandas, numpy, matplotlib, seaborn)

The images are optimized for OpenShift environments and follow enterprise security and compliance standards.

## Repository Structure

```text
RH-ODS-AI-Images/
├── README.md                    # This documentation
├── base-image/                  # Base image build configuration
│   ├── Containerfile           # Multi-stage container build definition
│   └── cuda.repo-x86_64        # NVIDIA CUDA repository configuration
└── common/                     # Shared components
    └── requirements.txt        # Python package dependencies
```

## Usage

### Building the Image

```bash
# Build the base image
podman build -f base-image/Containerfile -t rh-ods-base:latest .

# Or using Docker
docker build -f base-image/Containerfile -t rh-ods-base:latest .
```

## Development

### Prerequisites

- Podman or Docker
- Access to Red Hat registries (for UBI images)
- NVIDIA GPU and drivers (for GPU testing)

### Customization

To add additional packages, modify `common/requirements.txt` and rebuild:

## References and Documentation

The following resources were used in developing these images:

- [OpenDataHub Workbench Images](https://github.com/opendatahub-io-contrib/workbench-images) - Upstream workbench image patterns
- [AI on OpenShift - Custom Notebooks](https://ai-on-openshift.io/odh-rhoai/custom-notebooks/) - RHOAI custom notebook guide  
- [NVIDIA CUDA Container Images](https://gitlab.com/nvidia/container-images/cuda) - Official CUDA container patterns
- [NVIDIA CUDA EULA](https://docs.nvidia.com/cuda/eula/index.html#attachment-a) - CUDA licensing terms
- [NVIDIA GPU Operator Release Notes](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/23.9.1/release-notes.html) - GPU Operator compatibility
- [Red Hat UBI9 Container Catalog](https://catalog.redhat.com/en/software/containers/ubi9/618326f8c0d15aff4912fe0b#overview) - Base image documentation

## License

This project follows the licensing terms of its components:

- Red Hat UBI9: [Red Hat Universal Base Image EULA](https://www.redhat.com/licenses/EULA_Red_Hat_Universal_Base_Image_English_20190422.pdf)
- NVIDIA CUDA: [NVIDIA CUDA EULA](https://docs.nvidia.com/cuda/eula/index.html)
- PyTorch: [BSD-3-Clause License](https://github.com/pytorch/pytorch/blob/main/LICENSE)
