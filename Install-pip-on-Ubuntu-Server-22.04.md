
# Install pip on Ubuntu Server 22.04


```

wget https://bootstrap.pypa.io/get-pip.py

python3.10 get-pip.py


echo 'export PATH=$PATH:/usr/local/bin/python3.10' >> ~/.bashrc

echo 'export PATH=$PATH:~/.local/bin' >> ~/.bashrc

source ~/.bashrc


python3.10 --version

pip3 --version

```