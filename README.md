# Sciml Lab

A personal study repository exploring **Scientific Machine Learning (SciML)** with a focus on Physics-Informed Neural Networks (PINNs), using Python and [pixi](https://pixi.sh) as the package manager.

## Structure

```
sciml-lab/
├── notebooks/       # Study notebooks on SciML topics
└── pixi.toml        # Pixi environment configuration
```

## Topics Covered

- **Physics-Informed Neural Networks (PINNs)** — neural networks trained to respect physical laws described by PDEs/ODEs

## Getting Started

1. Install [pixi](https://pixi.sh/latest/#installation) if you haven't already:
   ```bash
   curl -fsSL https://pixi.sh/install.sh | sh
   ```

2. Clone the repository and install dependencies:
   ```bash
   git clone https://github.com/your-username/sciml-lab.git
   cd sciml-lab
   pixi install
   ```

3. Launch Jupyter and explore the notebooks:
   ```bash
   pixi run jupyter lab
   ```
