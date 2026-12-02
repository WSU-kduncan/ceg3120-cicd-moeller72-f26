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


* This same source also helped me understand the action field and how to make it check that the workflow has reached that completed status as seen below.

```

"match": {
            "type": "value",
            "value": "completed",
            "parameter": {
              "source": "payload",
              "name": "action"

```
