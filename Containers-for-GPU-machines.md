# Background

Because the cutting edge of the software libraries that utilize GPUs move so quickly, different packages have different version requirements for CUDA and NVIDIA drivers, making it nearly impossible to have a single common global setup that satisfies everyone. As such, the basic usage of the DGX A100 machine is to containerize your application with the specific version of CUDA installed within the container image. We recommend doing the same on other GPU machines too.

In particular, NVIDIA GPU Cloud (NGC) repository provides docker images for various deep learning frameworks (TF, PyTorch, etc.) tuned for NVIDIA machines that can be used out of the box. Typically, users would not need to be bothered with installation of framework libraries and instead can focus on developing the actual ML/QC applications.

However, running docker normally (through a systemd docker daemon) would essentially give root privileges on the host machine to normal users.
Because our GPU machines are shared resources, this is not considered safe and cannot be supported. While there are multiple solutions to this problem, for now we opted to use [singularity](https://sylabs.io/singularity/) as an alternative.

# Singularity usage

Some of the images from NGC mentioned above have been converted to singularity images (in SIF format) and are available at `/data/singularity`. To enter a container for your favorite framework (with GPU support enabled), do

```
singularity shell --nv /data/singularity/__a_container_image__.sif
```

Singularity automatically bind-mounts the following directories so that they are available both inside and outside the container:

* `$HOME`
* Current directory (directory from which the `singularity` command was invoked)
* `/tmp`
* `/dev`
* `/proc`
* `/data`

# Using miniconda / venv within singularity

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

# Creating new containers

You can create a "sandbox" container from an existing docker image or singularity container. To make a container in /tmp/my_container from a PyTorch image, do
```
singularity build --fakeroot --sandbox /tmp/my_container docker://nvcr.io/nvidia/pytorch:21.06-py3
```
You can then enter the container and edit its contents with the `--writable` option:
```
singularity shell --nv --writable /tmp/my_container
```
Once you have a "production" version and would like to make the container portable, build it into a .sif file:
```
singularity build --fakeroot /tmp/my_container.sif /tmp/my_container
```

For all singularity features to work properly, you need to build the containers as root (instead of a normal user using the `--fakeroot` option). The easiest way would be to get your own virtual machine (ask an admin for one) where you are given the super-user privilege.

# NGC Docker images

NVIDIA's [NGC catalog](https://catalog.ngc.nvidia.com/) has a list of GPU-optimized Docker images for most common deep learning frameworks which you can use as a baseline for your own container. The catalog also contains pre-trained models and various example notebooks.

Each Docker image has a common version tag. Check the compatibility matrix below and make sure to choose a tag that works with the GPU driver version installed in the system.

# Compatibility matrix for DL frameworks

NVIDIA provides a version compatibility matrix for its DL framework containers.

https://docs.nvidia.com/deeplearning/frameworks/support-matrix/index.html

# Sharing containers over NGC

Because ICEPP is in the NVIDIA entitlement program (through the purchase of DGX A100), NVIDIA has provided a container image repository ([NGC](https://ngc.nvidia.com/signin)) where we can publish and share container images. An NVIDIA account needs to be created and has to be included in the `uticepp` organization to use the repository. Ask the admin for help.
