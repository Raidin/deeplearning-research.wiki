```sh
sudo apt update
sudo apt -y install build-essential
wget https://developer.nvidia.com/compute/cuda/10.0/Prod/local_installers/[CUDA-REPO]
# example
# wget https://developer.nvidia.com/compute/cuda/10.0/Prod/local_installers/cuda-repo-ubuntu1604-10-0-local-10.0.130-410.48_1.0-1_amd64
sudo dpkg -i cuda-repo-ubuntu1604-10-0-local-10.0.130-410.48_1.0-1_amd64
sudo apt-key add /var/cuda-repo-10-0-local-10.0.130-410.48/7fa2af80.pub
sudo apt update
sudo apt -y install cuda
```
