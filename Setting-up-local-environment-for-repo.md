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
./run_walle.sh
```

## Setting up IDE

I **strongly** recommend using [PyCharm](https://www.jetbrains.com/pycharm/download/other.html). You are free to use VS Code or some other text editor but this repo is a bit too expansive for just a text editor imo.

### Setting up Interpreter
Once you have opened the repo in PyCharm, You first need to setup the interpreter
point it to the virtual environment you setup above.  
![adding_new_interpreter_1](https://raw.githubusercontent.com/CSSS/wall_e/master/.wiki/Setting_up_local_environment_for_repo/add_new_interpreter_1.png)
![adding_new_interpreter_2](https://raw.githubusercontent.com/CSSS/wall_e/master/.wiki/Setting_up_local_environment_for_repo/add_new_interpreter_2.png)
![adding_new_interpreter_3](https://raw.githubusercontent.com/CSSS/wall_e/master/.wiki/Setting_up_local_environment_for_repo/add_new_interpreter_3.png)


### Setting up `Run Configuration`

You can do this by clicking on the small dropdown menu there [red box] and then clicking on `Edit Configuration` [blue box] and then fill in the fields that I have indicated in this screenshot as being important.
point it to the virtual environment you setup above.  
![create_configuration](https://raw.githubusercontent.com/CSSS/wall_e/master/.wiki/Setting_up_local_environment_for_repo/run_configuration_1.png)
![fill_in_run_configuration](https://raw.githubusercontent.com/CSSS/wall_e/master/.wiki/Setting_up_local_environment_for_repo/run_configuration_2.png)
1. Make sure to point the interpreter at what was set in the previous sections
2. Select the `main.py` that is in the `wall_e` repo
3. Set the working directory to the `wall_e` folder in the `wall_e` repo
4. If you have gone through `./run_walle.sh` script, then you need to provide the absolute path to the `wall_e.env` file it created in the `CI/validate_and_deploy/2_deploy/user_scripts/` folder
