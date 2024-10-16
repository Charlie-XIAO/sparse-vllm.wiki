## AWS and vLLM Setup

- Go to the service quotas dashboard then Amazon EC2. Search for "Running On-Demand G and VT instances", then request increase quota to at least 4 vCPUs. *This needs to be done only once.*
- Go to EC2 dashboard and then launch instance. Give it a name, choose "Ubuntu Server 24.04 LTS (HVM), SSD Volume Type" for the Amazon Machine Image, and use the default x86_64 architecture. For instance type, search for `g5.2xlarge` or other g-family instances, but make sure it uses NVIDIA GPUs, enough vCPUs (at least 4), and enough memory (at least 32 GiB). Select a key pair (see [course infra page](https://github.com/minlanyu/cs243-site/blob/fall2024/infra.md)). Select an existing security group that allows all IPv4 (see course warmup project). Configure storage to 60GiB, and leave other configurations unchanged. Launch the instance.
- Connect to the instance with the RSA key. There is a connect instruction if you click on your instance in AWS and click connect.

Now make sure system dependencies are up-to-date and intall other needed packages:

```bash
sudo apt-get update
sudo apt-get upgrade -y
sudo apt-get install -y ccache
```

Install micromamba:

```bash
curl -L -O https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh
bash Miniforge3-Linux-x86_64.sh  # Follow the prompts (Enter, yes, Enter, Enter)
eval "$(/home/ubuntu/miniforge3/bin/conda shell.bash hook)"
conda init
rm Miniforge3-Linux-x86_64.sh
```

Install CUDA toolkit:

```bash
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64/cuda-keyring_1.1-1_all.deb
sudo dpkg -i cuda-keyring_1.1-1_all.deb
sudo apt-get update
sudo apt-get -y install cuda-toolkit-12-6
rm cuda-keyring_1.1-1_all.deb
```

Install CUDA driver:

```bash
sudo apt-get install -y nvidia-open
sudo reboot  # You would need to reconnect to the instance after a few seconds
nvidia-smi  # Check that it worked
```

Avoid system being overloaded. This might be increased if the instance has more vCPUs and memory in order to accelerate compilation, but overloading the system may cause wierd compilation errors and OOM errors.

```bash
export MAX_JOBS=4
```

Set `CUDA_HOME` for vLLM discovery and make sure `nvcc` compiler is in `PATH`:

```bash
export CUDA_HOME=/usr/local/cuda
export PATH="${CUDA_HOME}/bin:$PATH"
nvcc --version  # Check nvcc
${CUDA_HOME}/bin/nvcc --version  # Check nvcc is in CUDA_HOME
```

Clone the repository and build vLLM. Note that you should currently be in the conda base environment that is by default activated.

```
git clone https://github.com/Charlie-XIAO/sparse-vllm.git
cd sparse-vllm
pip install -v -e .  # This can take very long
```