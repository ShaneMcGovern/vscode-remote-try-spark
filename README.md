# Try Out Development Containers: Apache Spark

This is a sample project that lets you try out Apache Spark 4.0.1 development with VS Code Dev Containers in a few easy steps. The container includes a pre-configured Spark standalone cluster (master + worker), Python 3.10, PySpark, JupyterLab, and UV package manager.

## Setting up the development container

### VS Code Dev Containers

If you already have VS Code and Docker installed, you can get started by clicking "Code" → "Open with Dev Containers" in this repository.

Alternatively, follow these steps:

1. If this is your first time using a development container, ensure your system meets the [prerequisites](https://code.visualstudio.com/docs/devcontainers/containers#_system-requirements):
   - **Docker Desktop** ([Windows](https://docs.docker.com/desktop/install/windows-install/) | [macOS](https://docs.docker.com/desktop/install/mac-install/) | [Linux](https://docs.docker.com/desktop/install/linux-install/))
   - **VS Code** with the [Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)

2. Clone this repository to your local filesystem.

3. Press <kbd>F1</kbd> and select **Dev Containers: Open Folder in Container...**

4. Select the cloned copy of this folder, wait for the container to start, and try things out!

## Things to try

Once the container starts, it automatically:
- Installs all Python dependencies from `pyproject.toml` using `uv sync`
- Starts the Spark master and worker processes
- Launches JupyterLab at [http://localhost:8888](http://localhost:8888)

### Open JupyterLab

JupyterLab starts automatically when the container launches. Click the URL displayed in the VS Code notification or open [http://localhost:8888](http://localhost:8888) in your browser.

### Try the example notebook

The repository includes `example.ipynb` which demonstrates:
- Downloading a sample CSV dataset
- Connecting to the Spark cluster at `spark://0.0.0.0:7077`
- Reading and analyzing data with PySpark
- Creating visualizations with matplotlib

Open the example notebook in JupyterLab to see Spark in action!

### Monitor the Spark cluster

Access the Spark Master UI at [http://localhost:8080](http://localhost:8080) to see your cluster status and running applications.

When you run a Spark application, the Application UI is available at [http://localhost:4040](http://localhost:4040).

### Add Python packages

Dependencies are managed in `pyproject.toml`. To add new packages:

1. Edit `pyproject.toml` and add your package under `[project.dependencies]` or `[dependency-groups.dev]`
2. Rebuild the container with <kbd>F1</kbd> → **Dev Containers: Rebuild Container**

The container will automatically run `uv sync` on startup to install all dependencies.

## Technical details

- **Base image**: `spark:4.0.0-scala2.13-java17-python3-ubuntu`
- **Apache Spark**: 4.0.1 (released September 6, 2025)
- **Python**: 3.10.x
- **UV package manager**: 0.9.3 (10-100x faster than pip)
- **Cluster mode**: Standalone (master + worker in single container)
- **Master URL**: `spark://0.0.0.0:7077`

### What happens at startup

The devcontainer automatically:
1. Builds from the official Spark Docker image
2. Installs UV package manager and system dependencies
3. Starts the Spark master and waits for initialization
4. Starts a Spark worker connected to the master
5. Runs `uv sync` to install Python dependencies from `pyproject.toml`
6. Launches JupyterLab with pre-configured settings
7. Forwards ports: 8080 (Master UI), 7077 (Spark), 4040 (Application UI), 8888 (JupyterLab)

### Why UV?

UV is an extremely fast Python package manager built in Rust by Astral. It's 10-100x faster than pip, making dependency installation nearly instantaneous. Container rebuilds are dramatically faster, and the developer experience is significantly improved. UV is 100% pip-compatible—just replace `pip` with `uv pip`.

### Customizing

Edit `.devcontainer/devcontainer.json` to modify the container configuration. After changes, rebuild with <kbd>F1</kbd> → **Dev Containers: Rebuild Container**.

To configure Spark, add environment variables in `devcontainer.json`:

```json
{
  "containerEnv": {
    "SPARK_WORKER_CORES": "4",
    "SPARK_WORKER_MEMORY": "4g"
  }
}
```

## Next steps

- Explore the [Spark 4.0.1 documentation](https://spark.apache.org/docs/4.0.1/)
- Learn [PySpark fundamentals](https://spark.apache.org/docs/4.0.1/api/python/)
- Create your own notebooks based on `example.ipynb`
- Add sample datasets to the `data/` directory

## License

This devcontainer configuration is provided as-is for development and educational purposes. Apache Spark is licensed under Apache License 2.0.