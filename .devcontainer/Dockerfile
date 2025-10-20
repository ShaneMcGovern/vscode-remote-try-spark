# syntax=docker/dockerfile:1.4
# Enable BuildKit heredoc syntax for better multiline command handling

# Use official Apache Spark base image with Python 3 support
# Includes Spark 4.0.0, Scala 2.13, Java 17, and Python 3 on Ubuntu
FROM spark:4.0.0-scala2.13-java17-python3-ubuntu

# Metadata labels for image documentation
LABEL maintainer="your-email@example.com"
LABEL description="Apache Spark development environment with Jupyter and uv package manager"
LABEL version="1.0"

# Switch to root user for system-level installations and configurations
USER root

# Copy the 'uv' Python package manager binary from the official uv image
# uv is a fast Python package installer and resolver
# Multi-stage copy is a best practice to keep the final image lean
COPY --from=ghcr.io/astral-sh/uv:0.9.3 /uv /usr/local/bin/uv

# Configure uv to copy files instead of creating symlinks
# This ensures packages work correctly in containerized environments
ENV UV_LINK_MODE=copy

# Install required system dependencies
# - git: Version control system, needed for repository operations
# - sudo: Allows spark user to perform privileged operations if needed
# Uses 'set -ex' for error handling (e exits on error, x prints commands)
RUN set -ex && \
    apt update && \
    apt install --yes git sudo && \
    # Clean up apt cache to reduce image size (Docker best practice)
    apt clean && \
    rm -rf /var/lib/apt/lists/*

# Create home directory for spark user and set proper ownership
# The spark user exists in the base image but may not have a home directory
RUN mkdir -p /home/spark && chown -R spark:spark /home/spark

# SECURITY WARNING: Grant spark user passwordless sudo access
# This allows the spark user to run any command as root without a password
# Acceptable for development environments, but should be restricted in production
# Consider removing this line or limiting sudo access to specific commands for production use
RUN echo "spark ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers

# Switch to non-root spark user for running application processes
# Running containers as non-root is a Docker security best practice
USER spark

# Configure Jupyter Server settings
# Creates the Jupyter configuration directory and writes server settings
# SECURITY WARNING: This configuration disables authentication (empty token and password)
# and allows external connections (0.0.0.0). This is convenient for development
# but creates a security vulnerability if the container is exposed to untrusted networks.
# For production, enable authentication and restrict IP access.
RUN mkdir -p ~/.jupyter && \
    cat <<EOF > ~/.jupyter/jupyter_server_config.py
# Disable token-based authentication (WARNING: Security risk in production)
c.IdentityProvider.token = ''

# Disable password authentication (WARNING: Security risk in production)
c.ServerApp.password = ''

# Bind to all network interfaces to allow external connections
c.ServerApp.ip = '0.0.0.0'

# Set the root directory for Jupyter notebooks
c.ServerApp.root_dir = './examples/jupyter'
EOF

# Configure git to trust repositories in VSCode devcontainer workspaces
# The wildcard pattern allows git operations in any workspace directory
# This prevents "dubious ownership" errors when git repositories are mounted
RUN git config --global --add safe.directory '/workspaces/*'

# Set default command to keep container running indefinitely
# 'sleep infinity' prevents the container from exiting, which is typical
# for development containers that run long-lived services or need interactive access
CMD ["sleep", "infinity"]