## Help! I'm running ebook2audiobook but my NVIDIA GPU is never detected only CPU works!

## First check what CUDA version You have installed

```bash
# You can check with either of these commands

nvcc --version # Using the CUDA Toolkit Version (Compiler Version)

```

<details>
  <summary>Example nvcc Output Click to expand</summary>

```bash
nvcc: NVIDIA (R) Cuda compiler driver
Copyright (c) 2005-2023 NVIDIA Corporation
Built on Mon_Apr__3_17:16:06_PDT_2023
Cuda compilation tools, release 12.2, V12.2.140
Build cuda_12.2.r12.2/compiler.32793473_0
```
</details>

# Local installation

Install the correct CUDA version of pytorch into the `./python_env` located in the ebook2audiobook

- The `./python_env` is created when you first run `ebook2audiobook.cmd` (Windows) or `./ebook2audiobook.sh` (Linux/MacOS)

```bash
# Windows Users: you must use "\" rather than "/" for all paths in the following example

cd ebook2audiobook # Go into the ebook2audiobook folder

conda init powershell # Windows only
source ~/Miniforge3/etc/profile.d/conda.sh # MacOS or Linux only

conda activate ./python_env # Activate the Python env

# CUDA (replace cu[XXX] by your version like cu128 for CUDA 12.8)
pip install --no-cache-dir torch==2.7.1 torchaudio==2.7.1 --index-url https://download.pytorch.org/whl/cu[XXX]

# ROCm (replace rocm[XXX] by your version like rocm6.4 for ROCm 6.4)
pip install --no-cache-dir torch==2.7.1 torchaudio==2.7.1 --index-url https://download.pytorch.org/whl/rocm[XXX]

# XPU
pip install --no-cache-dir torch==2.7.1 torchaudio==2.7.1 --index-url https://download.pytorch.org/whl/xpu

# MPS
pip install --no-cache-dir torch==2.7.1 torchaudio==2.7.1 --index-url https://download.pytorch.org/whl/mps

# Run ebook2audiobook again to see if it worked

ebook2audiobook.cmd # Windows

./ebook2audiobook.sh # Mac/Linux
```

# Docker

1. Build

```bash
# for All CPU/GPU/MPS

# Windows
ebook2audiobook.cmd --script_mode build_docker

# Linux/MacOS
./ebook2audiobook.sh --script_mode build_docker
```

2. Run

```bash
# GUI mode
        # CPU:
        docker run --rm -it -p 7860:7860 ebook2audiobook:cpu
        # CUDA:
        docker run --gpus all --rm -it -p 7860:7860 ebook2audiobook:cu[118/121/128 etc..]
        # ROCM:
        docker run --device=/dev/kfd --device=/dev/dri --rm -it -p 7860:7860 ebook2audiobook:rocm[6.0/6.1/6.4 etc..]
        # XPU:
        docker run --device=/dev/dri --rm -it -p 7860:7860 ebook2audiobook:xpu
        # JETSON:
        docker run --runtime nvidia  --rm -it -p 7860:7860 ebook2audiobook:jetson[60/61 etc...]

# Headless mode
        # CPU:
        docker run --rm -it -v "/my/real/ebooks/folder/absolute/path:/app/ebooks" -v "/my/real/output/folder/absolute/path:/app/audiobooks" -p 7860:7860 ebook2audiobook:cpu --headless --ebook "/app/ebooks/myfile.pdf" [--voice /app/my/voicepath/voice.mp3 etc..]
        # CUDA:
        docker run --gpus all --rm -it -v "/my/real/ebooks/folder/absolute/path:/app/ebooks" -v "/my/real/output/folder/absolute/path:/app/audiobooks" -p 7860:7860 ebook2audiobook:cu[118/122/126 etc..] --headless --ebook "/app/ebooks/myfile.pdf" [--voice /app/my/voicepath/voice.mp3 etc..]
        # ROCM:
        docker run --device=/dev/kfd --device=/dev/dri --rm -it -v "/my/real/ebooks/folder/absolute/path:/app/ebooks" -v "/my/real/output/folder/absolute/path:/app/audiobooks" -p 7860:7860 ebook2audiobook:rocm[6.0/6.1/6.4 etc..] --headless --ebook "/app/ebooks/myfile.pdf" [--voice /app/my/voicepath/voice.mp3 etc..]
        # XPU:
        docker run --device=/dev/dri --rm -it -v "/my/real/ebooks/folder/absolute/path:/app/ebooks" -v "/my/real/output/folder/absolute/path:/app/audiobooks" -p 7860:7860 ebook2audiobook:xpu --headless --ebook "/app/ebooks/myfile.pdf" [--voice /app/my/voicepath/voice.mp3 etc..]
        # JETSON:
        docker run --runtime nvidia --rm -it -v "/my/real/ebooks/folder/absolute/path:/app/ebooks" -v "/my/real/output/folder/absolute/path:/app/audiobooks" -p 7860:7860 ebook2audiobook:jetson[60/61 etc...] --headless --ebook "/app/ebooks/myfile.pdf" [--voice /app/my/voicepath/voice.mp3 etc..]
```

# Docker compose and Podman compose

1. Build

```bash
# Windows
ebook2audiobook.cmd --script_mode build_docker

#Linux/MacOS
./ebook2audiobook.sh --script_mode build_docker
```

2. Run

```
# Docker Compose
docker-compose up -d

# Podman Compose
podman compose -f podman-compose.yml up -d
```

