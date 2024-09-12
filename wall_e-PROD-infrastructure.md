 - [Short Summary](#short-summary)
   - [What is Docker?](#what-is-docker)
   - [What is Jenkins?](#what-is-jenkins)
   - [What is our Pipeline/Workflow on Jenkins?](#what-is-our-pipelineworkflow-on-jenkins)
   - [Jenkins Tasks](#jenkins-tasks)
   - [Updating the Bot Token](#updating-the-bot-token)
   - [Restarting the Bot](#restarting-the-bot)
   - [Viewing the Jenkins Output](#viewing-the-jenkins-output)
 - [Advanced](#advanced)

# Short Summary

When there is a push to the master branch of WALL_E repo or a PR is merged, that commit is pushed to the [Jenkins wall_e job](https://jenkins.sfucsss.org/view/2.%20wall_e/job/wall-e-validate-and-deploy/), which will automatically [validate the code's formatting](https://github.com/CSSS/wall_e/tree/master/CI/validate_and_deploy/1_validate) before the Jenkins job [packages and deploys](https://github.com/CSSS/wall_e/tree/master/CI/validate_and_deploy/2_deploy/server_scripts) the WALL_E code into a docker container that sets up and runs the bot.

## What is Docker?
[YouTube Link](https://www.youtube.com/watch?v=rOTqprHv1YE)

## What is Jenkins?
[YouTube Link](https://www.youtube.com/watch?v=LFDrDnKPOTg)

## What is our Pipeline/Workflow on Jenkins?
as you can see from our [Jenkinsfile](https://github.com/CSSS/wall_e/blob/master/CI/validate_and_deploy/Jenkinsfile), we first [`Validate Formatting`](https://github.com/CSSS/wall_e/blob/61f294842df3ac9648a8a4f3d12f110c0e562878/CI/validate_and_deploy/Jenkinsfile#L8) before we just [`Deploy to PROD Guild`](https://github.com/CSSS/wall_e/blob/master/CI/validate_and_deploy/Jenkinsfile#L37).

We then also [publish the results of the formatting to discord](https://github.com/CSSS/wall_e/blob/61f294842df3ac9648a8a4f3d12f110c0e562878/CI/validate_and_deploy/Jenkinsfile#L106-L108)

## Jenkins Tasks
[WALL_E related Jenkins Jobs](https://jenkins.sfucsss.org/view/2.%20wall_e/)

## Updating the Bot Token
[Jenkins Credentials](https://jenkins.sfucsss.org/manage/credentials/store/system/domain/_/)

Relevant Token: `WALL_E_PROD_DISCORD_BOT_TOKEN`

## Restarting the Bot
[Restarting Bot](https://jenkins.sfucsss.org/view/2.%20wall_e/job/wall-e-validate-and-deploy/job/master/build?delay=0sec)

## Viewing the Jenkins Output
[Click on `Console Output`](https://jenkins.sfucsss.org/view/2.%20wall_e/job/wall-e-api-validate-and-deploy/job/master/)


![buttons to click to view output](https://github.com/CSSS/wall_e/blob/37f0920134d0a57843d2c2b0b92f083fb330babf/.documentation_pictures/software_engineering_and_process_document/console_output_instructions.png)

# Advanced
