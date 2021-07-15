# DGX A100

## Using containers

### Background

Because the cutting edge of the software libraries that utilize GPUs move so quickly, different packages have different version requirements for CUDA and NVIDIA drivers, making it nearly impossible to have a single common global setup that satisfies everyone. As such, the basic usage of the DGX A100 machine is to containerize your application with the specific version of CUDA installed within the container image.

In particular, NVIDIA GPU Cloud (NGC) repository provides docker images for various deep learning frameworks (TF, PyTorch, etc.) tuned for NVIDIA machines that can be used out of the box. Typically, users would not need to be bothered with installation of framework libraries and instead can focus on developing the actual ML/QC applications.

However, running docker normally (through a systemd docker daemon) would essentially give root privileges on the host machine to normal users.
Because our A100 machine is a shared resource, this is not considered safe and cannot be supported. While there are multiple solutions to this problem, for now we opted to use [singularity](https://sylabs.io/singularity/) as an alternative.

### Singularity usage

Some of the images from NGC mentioned above have been converted to singularity images (in SIF format) and are available at `/data/singularity`. To enter a container for your favorite framework (with GPU support enabled), do

```
singularity shell --nv /usr/local/share/singularity/__a_container_image__.sif
```

Singularity automatically bind-mounts the following directories so that they are available both inside and outside the container:

* `$HOME`
* Current directory (directory from which the `singularity` command was invoked)
* `/tmp`
* `/dev`
* `/proc`
* `/local/data`

### Using miniconda / venv within singularity

* Miniconda is installed under /opt/conda in most of the containers. You may need to do
   ```
   /opt/conda/bin/conda init
   source ~/.bashrc
   ```
   before being able to use conda in the container.
* To use the virtual environment within the container, invoke singularity with a bind mount to the environment directory:
   ```
   singularity [shell|run|instance] [other options] --bind /your/env/dir:/mount/point/in/container /data/singularity/container.sif [commands]
   ```

### Creating new containers

There are two options if existing singularity containers do not satisfy your needs:

* You need another docker image from NGC / docker hub / etc. to be converted to SIF -> Ask an admin
* You need to build a container based on existing containers <br>
  -> Singularity container creation requires a machine where you have root privilege. You can obtain access to a virtual machine within the IUT system for container development. Once you have a complete image, ask an admin to have it installed on the A100 host.

### Supplement: compatibility matrix for DL frameworks

NVIDIA provides a version compatibility matrix for its DL framework containers.

https://docs.nvidia.com/deeplearning/frameworks/support-matrix/index.html

# Other machines

We are considering switching the usage model of other GPU machines as well.