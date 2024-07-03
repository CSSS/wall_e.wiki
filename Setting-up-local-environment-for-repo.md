## Setup Python Environment
### for Debian based OS
```shell
sudo apt-get install -y python3.9
curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
python3.9 get-pip.py --user
python3.9 -m pip install virtualenv --user
python3.9 -m virtualenv walle
. walle/bin/activate
```
### for MacOS
https://www.python.org/downloads/release/python-3913/
```shell
python3.9 -m pip install --upgrade pip
python3.9 -m pip install virtualenv
python3.9 -m virtualenv walle
. walle/bin/activate
```
### for Windows
open to anyone to make a PR adding this section
## 2. Setup and run Wall-E
>If you encounter any errors doing the following commands, feel free to add it to the [FAQs section](#faqs) for future reference :)

Pre-requisites: `git`
```shell
If you have not cloned your forked version yet
wget https://raw.githubusercontent.com/CSSS/wall_e/master/download_repo.sh
./download_repo.sh

If you have forked your version
./run_site.sh
```

## Setting up IDE
