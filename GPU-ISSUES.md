# Help! pytorch is not compatible with My NVIDIA/ROCm/XPU GPU!

### Check if the toolkit and which version is installed

```bash
# CUDA
nvcc --version

# ROCm
rocminfo

# XPU
sycl-ls

```
- Check if your version is compatible with the min/max version of ebook2audiobook in lib/conf.py.<br/>
  Once your toolkit version is compatible, you can go to the next step.

### Native mode
First of all delete completely any previous ebook2audiobook folder.
Then clone again the ebook2audiobook git repo or the last version and make a first run
to create the python virtual environment.
```bash
cd ebook2audiobook

# Windows
ebook2audiobook.cmd

# Linux/MacOS
./ebook2audiobook.sh
```
Once installed, quit ebook2audiobook terminal with the key "Ctr+C".<br/>
<br/>
Install the correct CUDA/ROCm/XPU pytorch into the `./python_env` located in the ebook2audiobook
```bash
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

### Docker mode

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
# Windows Users: you must use "\" rather than "/" for all paths but device path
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

### Docker compose and Podman compose

1. Build

```bash
# replace [XXX] by your gpu and version, i.e. cu128 for cuda 12.8, rocm6.2 for rocm 6.2, xpu or cpu.

# Docker compose
DEVICE_TAG=[XXX] docker-compose up -d --build

# Podman compose
DEVICE_TAG=[XXX] podman compose -f podman-compose.yml up -d --build
```

2. Run

```
# Docker Compose
docker-compose up -d

# Podman Compose
podman compose -f podman-compose.yml up -d
```

