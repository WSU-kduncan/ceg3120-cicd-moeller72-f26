## Part 1

* Developing the EC2 instance.

![launching Instance AMI](Images_proj7/instance_ami.png)



* proof that ec2 has docker on it and that EC2 can run my website. 

![Docker on EC2 running site on port 8080](Images_proj7/Running_site.png)



* proof of script working in AWS

![docker_script working](Images_proj7/scriptworking.png)

### Part 1 Sources

* [Digital Ocean Docker Install](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-22-04)



## Part 2





### Part 2 Sources

* [Webhooks](https://docs.github.com/en/webhooks/webhook-events-and-payloads)

* This source was helpful for understanding the different webhook events GitHub offers and how to use it on my `webhook.conf` file inside my EC2 instance. The link above was where i found `workflow_run`event (its at the bottom of the page). This allows GitHub to notify my EC2 instance when a GitHub actions workflow changes status being `requested` `in_progress` or `completed`. I chose this event as it will make my EC2 instance wait until the GitHub actions workflow has finsihed so it will build the docker container before deploying the workflow. On top of that i added in a `.conclusion` to the `workflow_run.conclusion`. This will make sure the workflow completes successfully.

```
{
  "match": {
    "type": "value",
    "value": "success",
    "parameter": {
      "source": "payload",
      "name": "workflow_run.conclusion"
    }
  }
}

```


* This same source also helped me understand the action field and how to make it check that the workflow has reached that completed status as seen below. This ensures that the script wont execute until its completed, ensuring that docker hub gets the new pushed image.

```

"match": {
            "type": "value",
            "value": "completed",
            "parameter": {
              "source": "payload",
              "name": "action"

```


## Part 3

* To configure a GitHub Webhook, on GitHub go to settings in the repo you inteand to add a webhook too. Then go to the Webhook tab. Within the webhook tab click `Add webhook`. The way to link this to your EC2 instance is your payload URL. In my case `http://100.62.144.234:9000/hooks/redeploy` this is the public IP of my EC2 instance, the port (and the default port) to `webhook.service`. Then `hooks` which is the default endpoint for the `webhook` service. Followed by `redeploy` which is the ID for the `webhook.conf` file in `/etc/webhook.conf` 
    * Then you enable the `Content type` to `application/json` and in the secret tab you enter in the secret that is also inside your `webhook.conf` file. As this will verify (in my case) with a hash value that will look like `sha256=****` they confirm they match and it allows confirms that the push is coming from an authenticated GitHub repo.

    * Below that keep SSL verifcation on (I suppose not 100% required to stay on if you only have `http` traffic like myself but it would be required for `https`) Then `which even would you like to trigger this webhook` is important. You want to select `Let me select individual events`. Inside your `webhook.conf` again, you want to match it with the even you configured. For my case I used `Workflow_runs` as during research i saw it can be used to confirm payloads run succesfully but also really important for this project, I added in a success value to `workflow_run.conclusion`. This can allow (`success`, `failure` `cancelled` or `skipped` ) so it only deploys if the workflow finished succefully. As well as a completed value to "action" this ensures my github action completes before continuing. In this case it wont pull the script that pulls the new docker image until its completed from the action.
        * the reason I used this action over something like push is sort of explained above. A requirement for this was to ensure that the GitHub action has enough time to push the new image to docker hub then allowing the EC2 instance `webhook service` to pull it once its finished. Where as Push would try to trigger the `webhook` everytime a new tag or commit was pushed to the github and didnt wait for GitHub action to finish making `workflow_run` better for this example.

* The 


## Part 3 proof





### Part 3 sources