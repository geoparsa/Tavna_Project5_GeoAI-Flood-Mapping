# CONFIG

- `project_config.yaml`: project inputs, exact 13-channel order, spatial setup, labels, and invalid-pixel rules.
- `training_config.json`: shared training protocol and model-specific TerraMind settings.
- `terramind_architecture.md`: TerraMind architecture and Full/Frozen comparison.

The channel order in `project_config.yaml` follows the HDF5 tensor and starts with Sentinel-1 **after-flood** VV/VH.
