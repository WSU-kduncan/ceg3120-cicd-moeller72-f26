## Part 4

### 1
* The goal of this project is to implement a continuous deployment process that automatically will update a website that is being hosted on an AWS EC2 instance when a new version of that web content is released. 

* This happens when creating and pushing a new Git version tag, it will trigger a github action workflow that builds and publishes this new versioned image to Dockerhub. Once completed a GitHub webhook sends a `POST` request to the AWS EC2 instance. The webhook service on the instance then executes a script that removes and replaces the current docker container using the new updated image. All of this allows web content on a website to be updated through a single `git tag` and `push` rather than manually connecting to the EC2 instance.

* I used a good handful of tools to complete this project.
  * GitHub: Hosts this projects repository, stores all the code for my workflow configurations, dockerfile, webhooks etc.
  * GitHub Actions: Used to autimatically build a new Docker image when a new `git tag` is pushed to the repo.
  * GitHub webhooks/workflow: A workflow_run event will send a webhook POST request after publishing an image to dockerhub.
  * Docker: Used to build and run my webcontent inside of containers. A deployment script within myEC2 instance would remove that container before pulling a new image and starting a new one.
  * DockerHub stores the images published by the GitHub actions inside of the Repo. These images when published have a new tag on them and update the latest version.
  * AWS EC2 Hosts the website and runs the Docker container so my web content can be accessed. It hosts the webhook service that receives requests and payloads from GitHub 
  * Webhook: The webhook service listens for incoming HTTP POST requests on the EC2 instance. The configuration file `webhook.conf` validates the incoming request with a shared secret to confirm its from GitHub. Then it executes a script if all the rules pass.
  * Script: I made a bash script `docker_script.sh` which runs on my EC2 instance after a successful POST. This removes my existing container, pulls the latest image then runs it to serve the latest web content.


### Diagram 

![alt text](images_proj7/diagram.png)

  * As of writing this I don't think there is anything thats not working in this project. 

#### Sources are at the Bottom

## Part 1

### 1
* Developing the EC2 instance.

  * The AMi for this was `ami-098ede342a5440ac0`
  * The instance type was `T2.medium`
  * The recommended storage type in the overview was `30GBs` but I think that could realistically be reduced a bit.
  * The SG configuration was largely all inbound rules in image 
    * ![Security Group](Images_proj7/Securitygroup.png)
    * A majority of these IP ranges belong to the list of [api.github.com/meta](https://api.github.com/meta)
    * The SSH rules were for my personal IP and the schools CIDR range. (Note: There are quite a few port `22` with a `/32` this was because I found myself working on this at multiple places. Second note, i removed most of the `/32` for `ssh`)
    * Port `8080` allows my service to run to any source, and the port `9000` is the default port for webhook service.
    * The port `22` rules were for personal use only allowing my IP address (and wright state CIDR) to SSH onto the instance.

![launching Instance AMI](Images_proj7/instance_ami.png)

### 2
* To install docker on the EC2 instance I went through this link [Docker Engine Install](https://docs.docker.com/engine/install/ubuntu/) and ran `sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin`
To ensure it started and ran automatically you ran 
`sudo systemctl status docker`
`sudo systemctl start docker`
`sudo systemctl enable docker`

### 3
* To pull a container from a dockerhub repo, you can go to the repo if you know the name and you would run (example from mine) `docker pull panoramicsunroof1/cafeweb:latest` the last part (panoramic...) would change based on the image name. 

* To run a container you would run. `docker run --name (name) -d -p HOST:CPORT (image name)`  
  * for running the container the tags you use can matter, if you simply want the process to run in the background you use `-d` which is detached. this will run in the background silently and if you have something like Apache or nginx you can look at `http://localhost:HOST` to see it running. Where as `-it` flag means Interactive Terminal runs in the foreground and allows you to type commands inside the container itself.
* To confirm the container is running the web application youcan use what i put above `http:localhost:HOST` If everything is configured correctly and you have an index.html page it should load.

### 4 
* The bash script was made to first stop then remove running containers on the EC2 instance. Then it will pull the `latest` tagged image from my DockerHub repo then run a new container on the pulled image.
* To test and verify you can simply make the script in EC2 instance. I named it `docker_script.sh` and ran `chmod +x docker_script.sh` (to make it an executable) Then ran `./docker_script.sh` This will run the script and if its formatted correctly it should stop and remove your container and pull a new image then run the new image making a brand new container. (to fully confirm make sure to edit something on the web application that gives it away.) Edit: looking back should've named it `bash_script.sh`

* [Link to bash script](/deployment/docker_script.sh)

* proof that ec2 has docker on it and that EC2 can run my website. 

![Docker on EC2 running site on port 8080](Images_proj7/Running_site.png)



* proof of script working in AWS

![docker_script working](Images_proj7/scriptworking.png)

### Part 1 Sources

* [Digital Ocean Docker Install](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-22-04)


## Part 2

### 1
* To install [adnanhs `webhook`](https://github.com/adnanh/webhook) For me, I ran my EC2 instance on Ubuntu, so you'd use the instructions for Ubuntu 17.04 or later `sudo apt-get install webhook` 

* To see if it installed you can simply type `webhook --version` this should at the time of typing produce a v2.8.0.

* The webhook definition file in my case is the `webhook.conf` file. This is where you essentially give your webhook some instructions on what its looking for. For example in mine the top two lines are 
```
"id": "redeploy",
    "execute-command": "/home/ubuntu/docker_script.sh",
```

* This alone tells it what the name is being the id, then if ran it would execute the command tied to my script that stops and removes docker container before pulling another one.


* If you have the definition file finished you can restart the service with `sudo systemctl restart webhook.service` once restarted you can use `sudo journalctl -u webhook.service -f`

    * If everything is set up mine starts by saying `"[webhook] 2026/12/02 21:16:17 version 2.8.0 starting"` then it sets up. Mine says
    ```
    
    Dec 02 21:16:17 ip-172-31-33-110 webhook[3645]: [webhook] 2026/12/02 21:16:17 attempting to load hooks from /etc/webhook.conf
    Dec 02 21:16:17 ip-172-31-33-110 webhook[3645]: [webhook] 2026/12/02 21:16:17 found 1 hook(s) in file
    Dec 02 21:16:17 ip-172-31-33-110 webhook[3645]: [webhook] 2026/12/02 21:16:17         loaded: redeploy
    Dec 02 21:16:17 ip-172-31-33-110 webhook[3645]: [webhook] 2026/12/02 21:16:17 serving hooks on http://0.0.0.0:9000/hooks/{id}
    Dec 02 21:16:17 ip-172-31-33-110 webhook[3645]: [webhook] 2026/12/02 21:16:17 os signal watcher ready

    ```

* This essentially walks through the set up finding the `webhooks.conf` file finding the hook with the id name i gave it then loading it.

* To verify webhook is receiving payloads you do exactly what i stated above, you can run `sudo journalctl -u webhook.service -f` This gives you a live look at the service so if it receives a payload it will update live. 
    * For Docker you run `docker ps` which will load up a list of running containers. Assuming everything ran correctly and the script pulled the latest image and ran it, in `docker ps` you should see the new image and if ran quickly after running the script you should see running for a few seconds not however long it was before. 

* [Link to definition file](/deployment/webhook.conf)


### 2

* Inside my webhook service file from top to bottom.

```
[Unit]
Description=Github Webhook Listener
After=network.target

[Service]
Type=simple
ExecStart=/usr/bin/webhook -hooks /etc/webhook.conf -port 9000 -verbose
Restart=always

[Install]
WantedBy=multi-user.target
```

  * The above service file starts with [Unit] which give information and dependencies for the service. so the description is the info and the `After=netwrok.target` is the dependency that tells systemd to start the service `after` the network target has been reached
  * `[Service]` is how the service runs. simple tells systemd that this service continuously runs. the ExecStart defines the command that systemd executes when the service starts.
    * `/usr/bin/webhook` runs the installed webhook executable. `-hooks /etc/webhook.conf` tells webhook where to find this config file for the trigger rules. `-port 9000` is the port webhook listener will use. `-verbose` enables a detailed log so you can troubleshoot webhook activity. You can see this log with `sudo journalctl` restart=always will restart the service if its process exits.
  * `[Install]` is the start up in this case. `WantedBy=multi-user.target` allows the service to start when the instance boots.


* To enable and start the webhook service you would run
  * `sudo systemctl start webhook.service`
  * `sudo systemctl enable webhook.service`
* These commands first start the service then enable will make it start in the future when you boot your instance.

* Like stated previously one of the best ways to verify that your `webhook` service is capturing payloads and triggering the script is with `sudo journalctl -u webhook.service -f` This allows you to see real time feedback if it receives any payloads. If your `webhook.conf` file isn't fully filled in with a required `"payload-hmac-sha256"` requirement you can simply run `curl -X POST http://localhost:9000/hooks/{id}` If there is no secret requirement it should run and trigger the bash script. 

* [Link To Service File](deployment/webhook.service)



## Part 3

### 1

* To configure a GitHub Webhook, on GitHub go to settings in the repo you intend to add a webhook too. Then go to the Webhook tab. Within the webhook tab click `Add webhook`. The way to link this to your EC2 instance is your payload URL. In my case `http://100.62.144.234:9000/hooks/redeploy` this is the public IP of my EC2 instance, the port (and the default port) to `webhook.service`. Then `hooks` which is the default endpoint for the `webhook` service. Followed by `redeploy` which is the ID for the `webhook.conf` file in `/etc/webhook.conf` 
    * Then you enable the `Content type` to `application/json` and in the secret tab you enter in the secret that is also inside your `webhook.conf` file. As this will verify (in my case) with a hash value that will look like `sha256=****` they confirm they match and it allows confirms that the push is coming from an authenticated GitHub repo.

    * Below that keep SSL verification on (I suppose not 100% required to stay on if you only have `http` traffic like myself but it would be required for `https`) Then `which event would you like to trigger this webhook` is important. You want to select `Let me select individual events`. Inside your `webhook.conf` again, you want to match it with the even you configured. For my case I used `Workflow_runs` as during research i saw it can be used to confirm payloads run successfully but also really important for this project, I added in a success value to `workflow_run.conclusion`. This can allow (`success`, `failure` `cancelled` or `skipped` ) so it only deploys if the workflow finished successfully. As well as a completed value to `action` this ensures my GitHub action completes before continuing. In this case it wont pull the script that pulls the new docker image until its completed from the action.
        * I chose to do `workflow_run` and the reason I used this event over something like push is sort of explained above. A requirement for this was to ensure that the GitHub action has enough time to push the new image to docker hub then allowing the EC2 instance `webhook service` to pull it once its finished. Where as Push would try to trigger the `webhook` every time a new tag or commit was pushed to the GitHub and didn't wait for GitHub action to finish making `workflow_run` better for this example.

* There are a few ways to verify a successful payload delivery. The easiest being if it ran correctly you would check with `http:ec2pubip:8080` in your browser and if you make big obvious changes like I did you can see it update from the last versions. Another more simple way is going to the `Webhooks` tab in GitHub settings and the webhook will tell you if the last delivery was successful or not. Lastly (A way to confirm that it both, verify a successful payload delivery, and validate your webhook only triggers when requests are coming from GitHub). Inside of your EC2 instance do a command like `curl -X POST http://localhost:9000/hooks/{id}`. This curl uses `-X POST` to use `POST` instead of `GET` so you can send this command with your link and it should say something along the line of `"Hook rules were not satisfied."` So still inside of the EC2 instance run `sudo journalctl -u webhook.service -f` This will run the utility that will query logs, you use `-u webhook.services` to filter logs to show webhook ones then the `-f` essentially keeps the terminal open and prints logs as they happen.



### 2 Github vs. Docker webhooks.

#### Github

* The even that sends a payload in GitHub webhooks, there is an event set at `workflow_run`. This will send a payload when a GitHub action workflow is completed. In my pipeline I use `completed` action and check that `workflow_run.conclusion` equals `success`
* The receiving server certifies the sender because GitHub provides a `SHA-256 HMAC` signature on a to a provided secret. The receiving server uses the shared webhook secret to verify that signature and ensuring its getting a payload from someone with that secret.


#### Docker
* Dockerhub webhooks are limited to push events only with no native support for image deletion, tag  removal, vulnerability scan completion etc. So when a push event occurs docker hub sends a JSON payload.

* Dockerhub webhooks can't verify the sender came from docker hub. When the server receives a post request at its webhook URL, it sees a plain JSON body with no integrated way to add a signature or secret.

* For this deployment I would use GitHub webhooks because GitHub has many native features that are designed to help with deployment and Continuous integration. Adding ways to make it only accept traffic from a verified source and ways to make it stop and wait for something to finish. Unlike DockerHub which simply responds to receiving a POST to its URL.



## PROOF
<br>

### 1
* ![Proof1.1](Images_proj7/Securitygroups.png)
<br>

* ![Proof1.2](images_proj7/instance.png)

  * These images Prove that the security groups are set up to only allow SSH onto the EC2 instance with Wright state CIDR and my personal IPs. As well as all of the GitHub IP ranges for webhook `port 9000`

### 2
* ![Proof2](images_proj7/Docker_proof.png)

  * This image shows the version of docker, the container running and that its all done without sudo

### 3
* ![proof3](images_proj7/proof3.png)

  * This image shows both the site and the container running side by side.

### 4
* ![proof4](images_proj7/proof4.png)

  * This image proves that after running a scrip theres a new container ID and its running the latest image. 

### 5
* ![proof5](images_proj7/proof5.png)

  * This image shows me running docker inspect to show i have it set to `restart unless stopped` and that on a reboot it did restart.

### 6
* ![proof6](images_proj7/proof6.png)

  * Here is the the current webhook output from running `sudo journalctl -u webhook.service -f` you can see live logs when the service is being ran. You can see in there it finds the definition file and reloads it.

### 7
* ![proof7](images_proj7/proof7.png)

  * This shows that running `systemctl status webhook` shows both active and enabled and this was performed after the reboot from proof 5

### 8
* ![proof8](images_proj7/proof8.png)

  * This image shows in github webhooks a successful delivery and the log entry for it.

### 9
* ![proof9](images_proj7/proof9.png)

  * This shows a negative test when you run a regular `POST` request on the EC2 instance it will say not all the rules are met and not go forward with it.

### 10
* ![proof10.1](images_proj7/proof10_1.png)

* ![proof10.2](images_proj7/proof10_2.png)

  * These images show that after pushing a new tag I made a change to the website header and posting a new `v1.6.0` tag it ran from start to finish.

## Sources


### 1

* [adnanh `webhook`](https://github.com/adnanh/webhook)

* Used to help install webhook onto my Ubuntu instance.

* [Digital Ocean Docker Install](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-22-04)

* I was originally using this link to help me install Docker on ubuntu but went with the One after this comment. I kept the first as It still provides resources that helped like ways to confirm the status of docker and how to make it where you can run docker without `sudo`

* [Docker Engine Install](https://docs.docker.com/engine/install/ubuntu/)
<br>



### 2

* [Webhooks](https://docs.github.com/en/webhooks/webhook-events-and-payloads)

* [Webhook help 2](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows)

* These sources were very helpful for understanding the different webhook events GitHub offers and how to use it on my `webhook.conf` file inside my EC2 instance and ong the GitHub `Webhooks` tab. The links above is where i found `workflow_run`event (its at the bottom of the page). This allows GitHub to notify my EC2 instance when a GitHub actions workflow changes status being `success`, `failure`, `canceled` (and a few more). I chose this event as it will make my EC2 instance wait until the GitHub actions workflow has finished and ensure it was a success before building the container. `workflow_run.conclusion`. The `.conclusion` part with the `value: success` will make sure the workflow completes successfully or it wont deploy.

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
(honestly one of the best sources by far as there were drop down menus explaining the variables in match like, `type`, `value` `source` etc. and what could be used inside them.)

* [Using GitHub actions and `webhook`s](https://levelup.gitconnected.com/automated-deployment-using-docker-github-actions-and-webhooks-54018fc12e32)
* [Using DockerHub and `webhook`s](https://blog.devgenius.io/build-your-first-ci-cd-pipeline-using-docker-github-actions-and-webhooks-while-creating-your-own-da783110e151)
* [`webhook` - Hook Rules](https://github.com/adnanh/webhook/blob/master/docs/Hook-Rules.md)


  * These are all Taken from your big bundle of sources in the project 7 Repo, I used essentially all of these sources to help me in understanding Webhooks, what the rules are for webhooks, how to validate them, how to set up the events and view them. The one at the top of `### 2` Was definitely my most used one (as seen by the notes) But collectively I opened and read through or skimmed through all of these sources to help me understanding webhooks. 

* [Create a systemd service](https://linuxhandbook.com/create-systemd-services/)
  * I used this source to help me develop the `webhook.service` that went into `/etc/systemd/system/webhook.service`

* [Journalctl help](https://oneuptime.com/blog/post/2026-03-02-how-to-view-service-logs-with-journalctl-on-ubuntu/view)
  * This is the source I used after I used AI to help me use and better understand `journalctl` and any necessary flags.

### 3


[Compare/Contrast Docker and GitHub Pt.1](https://stackshare.io/stackups/docker-hub-vs-github)

[Compare/Contrast Docker and GitHub Pt.2](https://hookdeck.com/webhooks/platforms/guide-to-docker-hub-webhooks-features-and-best-practices)

* [GitHub - Creating webhooks](https://docs.github.com/en/webhooks/using-webhooks/creating-webhooks)

* [GitHub - Validating webhook deliveries](https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries)

* [GitHub - Viewing webhook deliveries](https://docs.github.com/en/webhooks/testing-and-troubleshooting-webhooks/viewing-webhook-deliveries)

* Note: Many of the sources seen in part 2-3 were used for more than only part 2-3, rather it was mostly used there. There were a handful of them were used in Part all 3 parts. I'm just splitting them into parts to more show what section it was most utilized in.


### AI usage.

* (AI disclaimer) I knew that `journalctl`  existed we used it in class a few times, but I couldn't for the life of me remember how to use it or (at the time) the name so I used Gemini and asked it: 

    * Prompt "what is the command in ubuntu that allows you to see a live feed of active services"

    * it returned `"journalctl -f"` from there i looked up the other tags and how to use it properly.

* (AI disclaimer 2) During the creation of the `webhook.conf` I found a vast majority of the sub rules in a few sources linked bellow, however when making it I kept messing up proper placement and indentation in the `conf` file. So with knowing the rules I was going to add I used ChatGPT to help me make the conf file with the provided Information
    * Prompt "Hello, I need help developing a configuration file for a webhook service. I have the required rules and set up but i keep messing up building it. I'm naming it redeploy, It needs to be able to execute a execute a command script. and the trigger rules are payload-hmac-sha256  from the source header. Another rule is to have a completed value for an action and  have a success value for workflow_run.conclusion" 
    * With this prompt it spouted useless word vomit like usual but it did give me a almost completed version so I simply edited from there (AI generated version below). When looking through the links I never saw the whole "response message" tab (probably skimmed over it) but I figured it simply displays that message when ran and it did so i kept it in.

```
[
  {
    "id": "redeploy",
    "execute-command": "/path/to/your/command.sh",
    "response-message": "Redeploying API server.",
    "trigger-rule": {
      "and": [
        {
          "match": {
            "type": "payload-hmac-sha256",
            "secret": "YOUR_SECRET",
            "parameter": {
              "source": "header",
              "name": "X-Hub-Signature-256"
            }
          }
        },
        {
          "match": {
            "type": "value",
            "value": "completed",
            "parameter": {
              "source": "payload",
              "name": "action"
            }
          }
        },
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
      ]
    }
  }
]
```
* For note my biggest issue with this was when typing it in vim it kept breaking and freezing, as well when I'd try to indent it put things all over the place So i just thought since I know what I'm trying to add ill just make AI make a clean version to paste in then edit a bit.