# Vision Benchmark Lab

Vision Benchmark Lab is an open-source desktop platform for reproducible training,
evaluation, hardware benchmarking, and inference of object detection and instance
segmentation models on NVIDIA GPUs.

The project uses a hybrid architecture: the desktop application and system
orchestration layer are implemented in C++20 and Qt6, while framework-specific
training, dataset preparation, evaluation, and export workloads run in isolated
Python workers.

The objective is to provide a common environment for comparing model quality,
training efficiency, hardware utilization, and inference performance across
different model families and GPU configurations.

## Status

Vision Benchmark Lab is currently in the engineering foundation stage.

Development is organized into incremental, validated phases. Each subsystem is
implemented and tested independently before integration into the main branch.
Benchmark results will only be published once the corresponding implementation,
evaluation protocol, and hardware validation have been completed.

## Scope

The initial release targets two supervised computer vision tasks:

- Object detection
- Instance segmentation

Planned model backends include:

- Ultralytics YOLO11
- Ultralytics YOLO26
- RF-DETR
- NVIDIA TAO detection and instance segmentation models

Backend adapters will expose the model variants and configurations supported by
the installed framework version instead of relying on a single global size
scheme.

Open-vocabulary detection, open-vocabulary segmentation, and semantic
segmentation are outside the initial release scope.

## Architecture

The application follows a process-isolated hybrid architecture:

```text
                    C++20 / Qt6
                         |
        +----------------+----------------+
        |                |                |
       UI          System Services    Native Runtime
                        |
                 Worker Supervisor
                        |
                  Structured IPC
                        |
        +---------------+---------------+
        |               |               |
   Ultralytics        RF-DETR       NVIDIA TAO
      Python           Python          Python
      Worker           Worker          Worker
```

The Qt application is responsible for the user interface, hardware discovery,
telemetry, experiment orchestration, scheduling, process supervision, persistent
state, and native optimized inference.

Python workers provide framework-specific training, evaluation, dataset
adaptation, and export functionality. Training frameworks are not embedded in
the Qt process.

This separation is intended to isolate framework and CUDA failures from the
desktop application and to allow backend environments to evolve independently.

## Benchmarking

The benchmark system is designed to record both model-quality and system-level
measurements.

Training measurements include, where applicable:

- mAP
- Precision and recall
- F1 score
- Model-specific losses
- Total training time
- Training time per epoch
- Average and median epoch time
- Throughput
- Convergence history

Hardware measurements include:

- GPU utilization
- Current and peak VRAM usage
- Power consumption
- Temperature
- CPU utilization
- System memory usage
- Multi-GPU utilization and scaling efficiency

Cross-model comparisons will use standardized evaluation where possible rather
than relying exclusively on framework-specific metrics.

## Datasets

The initial dataset layer is designed to support:

- YOLO detection datasets
- YOLO instance segmentation datasets
- COCO detection datasets
- COCO instance segmentation datasets

Datasets will be detected, validated, fingerprinted, and represented internally
through a framework-independent dataset description.

When a backend requires a different annotation representation, the application
will generate and cache a compatible representation when the conversion can be
performed safely. Source datasets will not be modified.

The project will also provide fixed, versioned COCO subsets for reproducible
reference benchmarks.

## Hardware

The application is designed to discover NVIDIA hardware automatically rather
than requiring GPU-specific application builds or configuration changes.

Initial development and validation targets include:

- NVIDIA GeForce RTX 2060
- NVIDIA GeForce RTX 4090
- NVIDIA GeForce RTX 5090
- Multi-GPU RTX 5090 configurations

Support for additional NVIDIA GPUs will be capability-driven where possible.

## Inference

The initial release is planned to support inference from:

- Images
- Video files
- USB cameras
- RTSP streams

Inference benchmarking will distinguish preprocessing, model execution,
postprocessing, rendering, and end-to-end latency.

The deployment architecture is designed to support ONNX export and native
TensorRT inference on compatible NVIDIA hardware.

NVIDIA Jetson qualification is planned as a post-V1 validation target and will
not be claimed until tested on physical Jetson hardware.

## Development

The project is developed on Ubuntu 24.04 using C++20, Qt6, CMake, and isolated
Python environments for machine learning backends.

Development follows a phase-based validation workflow. Each implementation step
must pass its relevant unit, integration, and smoke tests before merge. Manual
validation is limited to the functionality introduced or affected by the current
step, with broader regression coverage handled by automated tests.

The `main` branch represents the validated integration state of the project.

Development documentation, architecture decisions, and phase validation records
will be added as implementation progresses.

## Contributing

Contribution guidelines will be added during the engineering foundation phase.

Bug reports, implementation discussions, benchmark methodology improvements,
documentation contributions, and support for additional compatible model
backends will be welcome as the project matures.

## License

The project license has not yet been selected.

A dependency and license compatibility review will be completed before the
initial license is added to the repository.
