 - [Short Summary](#short-summary)
   - [Deployment](#deployment)
   - [F.A.Q.s](#faqs)
     - [What is Docker?](#what-is-docker)
     - [What is Jenkins?](#what-is-jenkins)
     - [What is our Pipeline/Workflow on Jenkins?](#what-is-our-pipelineworkflow-on-jenkins)
     - [What are the Jenkins Tasks for WALL_E?](#what-are-the-jenkins-tasks-for-wall_e)
     - [How do I update the credentials?](#how-do-i-update-the-credentials)
     - [How do I restart the bot?](#how-do-i-restart-the-bot)
     - [How do I view the Jenkins output?](#how-do-i-view-the-jenkins-output)
 - [Advanced](#advanced)
   - [Diagram of WALL_E architecture](#diagram-of-wall_e-architecture)
   - [Design Decisions](#design-decisions)
     - [Multiple docker images used in creation of `PRODUCTION_MASTER_wall_e` container](#multiple-docker-images-used-in-creation-of-production_master_wall_e-container)
       - [Purpose of `sfucsssorg/wall_e_python`](#purpose-of-sfucsssorgwall_e_python)
       - [Purpose of `sfucsssorg/wall_e`](#purpose-of-sfucsssorgwall_e)
     - [PRODUCTION_MASTER_leveling_api](#production_master_leveling_api)
     - [PRODUCTION_MASTER_member_update_listener](#production_master_member_update_listener)
     - [wall_e_models](#wall_e_models)
       - [What is the wall_e_models app?](#what-is-the-wall_e_models-app)
       - [Why is it a separate repo?](#why-is-it-a-separate-repo)

# Short Summary

## Deployment

https://app.diagrams.net/?title=CI%2FCD%20overview.drawio#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1OxuF7COIW2cfzw1O-3_BEOtImRTXD9QI%26export%3Ddownload


When there is a push to the master branch of WALL_E repo or a PR is merged, that commit is pushed to the [Jenkins wall_e job](https://jenkins.sfucsss.org/view/2.%20wall_e/job/wall-e-validate-and-deploy/), which will automatically [validate the code's formatting](https://github.com/CSSS/wall_e/tree/master/CI/validate_and_deploy/1_validate) before the Jenkins job [packages and deploys](https://github.com/CSSS/wall_e/tree/master/CI/validate_and_deploy/2_deploy/server_scripts) the WALL_E code into a docker container that sets up and runs the bot.

## F.A.Q.s
### What is Docker?
[YouTube Link](https://www.youtube.com/watch?v=rOTqprHv1YE)

### What is Jenkins?
[YouTube Link](https://www.youtube.com/watch?v=LFDrDnKPOTg)

### What is our Pipeline/Workflow on Jenkins?
as you can see from our [Jenkinsfile](https://github.com/CSSS/wall_e/blob/master/CI/validate_and_deploy/Jenkinsfile), we first [`Validate Formatting`](https://github.com/CSSS/wall_e/blob/61f294842df3ac9648a8a4f3d12f110c0e562878/CI/validate_and_deploy/Jenkinsfile#L8-L36) before we just [`Deploy to PROD Guild`](https://github.com/CSSS/wall_e/blob/37f0920134d0a57843d2c2b0b92f083fb330babf/CI/validate_and_deploy/Jenkinsfile#L37-L81).

### What are the Jenkins Tasks for WALL_E?
[WALL_E related Jenkins Jobs](https://jenkins.sfucsss.org/view/2.%20wall_e/)

### How do I update the credentials?
[Jenkins Credentials](https://jenkins.sfucsss.org/manage/credentials/store/system/domain/_/)

[Relevant Credentials](https://github.com/CSSS/wall_e/blob/37f0920134d0a57843d2c2b0b92f083fb330babf/CI/validate_and_deploy/Jenkinsfile#L42-L48)

### How do I restart the bot?
[Restarting Bot](https://jenkins.sfucsss.org/view/2.%20wall_e/job/wall-e-validate-and-deploy/job/master/build?delay=0sec)

### How do I view the Jenkins output?
[Click on `Console Output`](https://jenkins.sfucsss.org/view/2.%20wall_e/job/wall-e-api-validate-and-deploy/job/master/)


![buttons to click to view output](https://github.com/CSSS/wall_e/blob/37f0920134d0a57843d2c2b0b92f083fb330babf/.documentation_pictures/software_engineering_and_process_document/console_output_instructions.png)

# Advanced

## Diagram of WALL_E architecture

https://app.diagrams.net/?title=docker_architecture.drawio#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D16ioK2qWQW6a7IuGzT5nuPjxtFuSrTLLh%26export%3Ddownload

## Design Decisions

### Multiple docker images used in creation of `PRODUCTION_MASTER_wall_e` container

#### Purpose of `sfucsssorg/wall_e_python`

When I added `.frequency` command, that brought some ugly dependencies with it: `numpy` and `matplotlib`.

Those 2 added **significantly** to the build time. It went from taking about 5-10 minutes to 40+ minutes.

And obviously having a developer wait 40+ minutes after each push to see if the code on their PR was successfully deployed to the staging guild [back when we had a staging guild] is horrible UI.

So my solution to this was to create an additional docker image between `python:3.9.20-alpine` and the `production_master_wall_e` image that is built when there is a push to https://github.com/csss/wall_e.

Thus `sfucsssorg/wall_e_python` was born.

the image is built on every push to the `master` branch of https://github.com/CSSS/wall_e_python_base, which takes the base it creates, pushes it to the docker ECR repository [sfucsssorg/wall_e_python](https://hub.docker.com/r/sfucsssorg/wall_e_python) which [wall-e-validate-and-deploy](https://jenkins.sfucsss.org/view/2.%20wall_e/job/wall-e-validate-and-deploy/) will later use to build the latest push to `master` branch of https://github.com/csss/wall_e

#### Purpose of `sfucsssorg/wall_e`

circa 2018-2019, we used to have more active developers, and some of the developers were trying to run WALL_e on their computers and there seemed to be quite some frustration caused by the dependencies of wall_e.

In an effort to try to make it easier for others to run and develop wall_e on their computer even when the dependencies don't work well, I decided to just add [another docker image](https://hub.docker.com/r/sfucsssorg/wall_e) to the stack and this docker image would contain [any other requirements](https://github.com/CSSS/wall_e/blob/master/wall_e/requirements.txt) that WALL_E needs that were not already installed in the `sfucsssorg/wall_e_python` docker image [with the exception of the `wall_e_models` python module].

This also means that when WALL_e is run locally using the dockerized version, a docker container runs with those pip modules installed in it [instead of on the developer's home computer] and then the WALL_E code would be mounted into that docker container

### PRODUCTION_MASTER_leveling_api

the [API](https://github.com/CSSS/wall_e_api) that provides the data for https://walle.sfucsss.org/

### PRODUCTION_MASTER_member_update_listener

Background for [PRODUCTION_MASTER_member_update_listener](https://github.com/CSSS/wall_e/wiki/Wall_E-Features-and-Functionalities#actives)

## wall_e_models

### What is the wall_e_models app?

in order for WALL_E to be able to store reminders and other things in the database, it needed a python based [ORM](https://www.youtube.com/watch?v=EwpT466EyP4) in order to be able to interact with the database. I chose Django-ORM simply because it was the one I was most familiar and comfortable with [courtesy of the [csss-site](https://github.com/CSSS/csss-site/)].

And with Django, any particular business logic is encapsulated in something called a "django app" and hence the wall_e_models django app was born.

### Why is it a separate repo?
Originally, the `wall_e_models` [django app](https://github.com/CSSS/wall_e_models/tree/master/wall_e_models) was under the [WALL_E repo](https://github.com/CSSS/wall_e/commit/374808ff757feb0545cc02b0ab99a4c48eaebb66).

This was because prior to the creation of either `PRODUCTION_MASTER_member_update_listener` or `PRODUCTION_MASTER_leveling_api`, no other repo the CSSS had needed access to WALL_E's database.

However, the creation of the above mentioned services required one of 2 approaches:

1. either place the code for `PRODUCTION_MASTER_member_update_listener` or `PRODUCTION_MASTER_leveling_api` in the WALL_E repo so that the sharing of the django `wall_e_models` can be done very easily
2. stick to the idea that each repo should house the code for a specific service and create some way for the different repos to share that `wall_e_models` django app.

I am a fan of single-purpose repos so I went with option 2. and this created a need for a decision about **how** to share that django app across 3 services.

When I first did this, I was not aware of the existence of [git submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules), that may have been a better approach. I only knew of sharing python code via [PyPI](https://pypi.org/), which in retrospect, is not the best use case as code that is published on PyPI is generally meant for more generic/general purpose usages and `wall_e_models` django app is really only specifically useful for WALL_E db access.

Additionally, if you want to make changes to the `wall_e_models`, the process [due to the PyPi nature of the structure] of linking the separate repo under the `WALL_E` repo is not very intuitive. in that one respect, I believe the git submodule would have provided a far better user experience.

Nevertheless, I created the [wall_e_models](https://github.com/CSSS/wall_e_models) and published it to [PyPI](https://pypi.org/project/wall-e-models/).