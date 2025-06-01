Help! I am running ebook2audiobook but my NVIDIA GPU is never detected only CPU works!

If you are running into GPU issues:

## First check what CUDA version You have installed

```bash
# You can check with either of these commands

nvidia-smi # Using NVIDIA System Management Interface

nvcc --version # Using the CUDA Toolkit Version (Compiler Version)

nvcc -V # Using the CUDA Toolkit Version (Compiler Version)

```

# Local installation

Install the correct CUDA version of pytorch into the `.\python_env\` located in the ebook2audiobook

- The `.\python_env\` is created when you first run `ebook2audiobook.cmd` or `ebook2audiobook.sh`

```bash
cd ebook2audiobook # Go into the ebook2audiobook folder
conda activate .\python_env\ # Activate the Python env

# For CUDA 12.8 
pip install --no-cache-dir --pre torch torchvision torchaudio --index-url https://download.pytorch.org/whl/nightly/cu128

# For CUDA 11.8
pip install --no-cache-dir --pre torch torchvision torchaudio --index-url https://download.pytorch.org/whl/nightly/cu118

# For CUDA 12.1
pip install --no-cache-dir --pre torch torchvision torchaudio --index-url https://download.pytorch.org/whl/nightly/cu121


# Run ebook2audiobook again to see if it worked

./ebook2audiobook.cmd # Windows

./ebook2audiobook.sh # Mac/Linux
```

# Docker

First build the image with the correct CUDA version

```bash
# For CUDA 12.8
docker build -t athomasson2/ebook2audiobook . --build-arg TORCH_VERSION=cuda128

# For CUDA 12
docker build -t athomasson2/ebook2audiobook . --build-arg TORCH_VERSION=cuda12

# For CUDA 11
docker build -t athomasson2/ebook2audiobook . --build-arg TORCH_VERSION=cuda11

```

Try running the build ebook2audiobook image

```bash
docker run --rm -p 7860:7860 athomasson2/ebook2audiobook
```

# Docker compose

Modify the `docker-compose.yml`

```bash

Change *gpu-disabled -> *gpu-enabled
# Specify the correct Torch CUDA VERSION at 
TORCH_VERSION= [cuda12, cuda11, cuda128, rocm, xpu, cpu]
```

Start the Service again

```
# Docker
docker-compose up -d # To update add --build

# Podman
podman compose -f podman-compose.yml up -d # To update add --build
```

