# Supported sources

Syft can generate an SBOM from a variety of sources including images, files, directories, and archives. Syft will attempt to
determine the type of source based on provided input, for example:

```bash
# catalog a container image archive (from the result of `docker image save ...`, `podman save ...`, or `skopeo copy` commands)
syft path/to/image.tar

# catalog a Singularity Image Format (SIF) container
syft path/to/image.sif

# catalog a directory
syft path/to/dir
```

To explicitly specify the source behavior, use the `--from` flag. Allowable options are:

```
docker             use images from the Docker daemon
podman             use images from the Podman daemon
containerd         use images from the Containerd daemon
docker-archive     use a tarball from disk for archives created from "docker save"
oci-archive        use a tarball from disk for OCI archives (from Skopeo or otherwise)
oci-dir            read directly from a path on disk for OCI layout directories (from Skopeo or otherwise)
singularity        read directly from a Singularity Image Format (SIF) container on disk
dir                read directly from a path on disk (any directory)
file               read directly from a path on disk (any single file)
registry           pull image directly from a registry (no container runtime required)
```
If a source is not provided and Syft identifies the input as a potential image reference, Syft will attempt to resolve it using:
the Docker, Podman, and Containerd daemons followed by direct registry access, in that order.

This default behavior can be overridden with the `default-image-pull-source` configuration option (See [Configuration](configuration) for more details).

## How Syft processes different sources

If you're using Syft to scan a large set of images, then how the image reaches syft will save you time or bandwidth depending on the option selected:

**`syft myimage:latest` (Docker daemon, image not in docker)**

1. Docker inspect (check if image exists locally)
2. Docker pull (download image from registry)
3. Docker inspect (verify pulled image)
4. Docker save (daemon creates a bespoke tar-of-tars format)
5. Stereoscope opens the tar and decompresses each layer (cached to disk)

**`syft myimage:latest` (Docker daemon, image already in docker)**

1. Docker inspect (image found locally)
2. Docker save (daemon creates a bespoke tar-of-tars format)
3. Stereoscope opens the tar and decompresses each layer (cached to disk)

**`syft --from registry myimage:latest` (direct registry access)**

1. Pull manifest and config from registry
2. Stereoscope pulls each compressed layer tar directly as needed (cached to disk)

**`syft ./image.tar` (pre-saved tar file)**

1. Stereoscope opens the tar and decompresses each layer (cached to disk)

## Performance Recommendations

**For one-time scans of large images**

Use `syft --from registry myimage:latest` to bypass Docker daemon overhead. This avoids the daemon's tar preparation step, which can be slow for large images.

**For multiple scans of the same image**

To eliminate repeated Docker daemon operations:

- Pre-save the image: `docker image save -o image.tar myimage:latest`
- Then scan the tar: `syft ./image.tar`

**Alternative preparation methods**

Syft also supports OCI archives and directories created with tools like `skopeo`:

```bash
skopeo copy docker://myimage:latest oci:./my-image
syft ./my-image
```