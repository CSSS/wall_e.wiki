- [1. To make any needed changes to the models](#1-to-make-any-needed-changes-to-the-models)
- [2. Local Testing Tips](#2-local-testing-tips)
- [3. Before opening a PR](#3-before-opening-a-pr)
- [4. Test Cases](https://github.com/CSSS/wall_e/blob/master/Test_Cases.md)  
- [FAQs](#faqs)
- [Variable Initialization Details](#variable-initialization-details)

# 1. To make any needed changes to the models
```bash
# for the repo you are making the update from, you need to execute the below commands before pushing to master
cd .wall_e_models
# git add and commit and push whatever changes you need to push to wall_e_models
cd ../
git add .wall_e_models # so that the containing repo is also aware of the commit you just made to wall_e_models and can use those latest changes
git commit and push to the containing repo

# If you need to bring in changes from other repos that contain wall_e_models repo
git submodule update --remote
git add .wall_e_models
git commit
git push
```

# 2. Local Testing Tips
* if you are done deving locally, you can run `/delete_log_channels` to delete all the log channels that wall_e created for better visibility into which cogs had which errors
* If you want to wipe a channel after populating it with a lot of test messages, just run `/purge_messages <last_x_messages_to_delete>`


# 3. Before opening a PR
> Please submit PRs one week before they need to be merged.  

**Validating the code locally:**
```shell
./CI/validate_and_deploy/1_validate/run_local_formatting_test.sh
```
# FAQs  
## Issue: Experiencing a networking issue with docker-compose
```shell
ERROR: could not find an available, non-overlapping IPv4 address pool among the defaults to assign to the network
```
resolution: If you are using a VPN, please disconnect and try again.
# Variable Initialization Details
> This may be outdated at this point, not sure anymore

How the Variable needs to be initialized [only relevant to you if you like granularized variable initializations]
| Variable             |   Dockerized |            |           | Non-Dockerized |           |
|----------------------|--------------|------------|-----------|----------------|-----------|
|                      | env variable | wall_e.env | local.ini | env variable   | local.ini |
| ENVIRONMENT          |              |      X     |           | x              |           |
| COMPOSE_PROJECT_NAME |         X    |            |           | X              |           |
| POSTGRES_PASSWORD    |         X    |      X     |           | x              |           |
| DOCKERIZED           |              |      -     |    -      | -              |     -     |
| WALL_E_DB_USER       |              |      X     |           | x              |           |
| WALL_E_DB_PASSWORD   |              |      X     |           | x              |           |
| WALL_E_DB_DBNAME     |              |      X     |           | x              |           |
| DB_ENABLED           |              |      -     |    -      | -              |     -     |
| HOST                 |              |      -     |    -      | x              |           |
| ORIGIN_IMAGE         |        X     |            |           |                |           |
| BOT_LOG_CHANNEL      |              |      -     |    -      | -              |     -     |
| BOT_GENERAL_CHANNEL  |              |      -     |    -      | -              |     -     |
| DB_PORT              |              |      X     |           | X              |           |


> X indicates that its necessary to be declared in that way  
> '-' indicates that the user can choose to declare it only that way