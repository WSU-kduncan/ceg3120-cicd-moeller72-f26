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

### 1
* To install [adnanhs `webhook`](https://github.com/adnanh/webhook) For me, I ran my EC2 instance on Ubuntu, so you'd use the instructions for Ubuntu 17.04 or later `sudo apt-get install webhook` 

* To see if it installed you can simply type `webhook --version` this should at the time of typing produce a v2.8.0.

* The webhook definition file in my case is the `webhook.conf` file. This is where you essentially give your webhook some instructions on what its looking for. For example in mine the top two lines are 
```
"id": "redeploy",
    "execute-command": "/home/ubuntu/docker_script.sh",
```

* (Bad place for the script lol) This alone tells it what the name is being the id, then if ran it would execute the command tied to my script that stops and removes docker container before pulling another one.


* If you have the definition file finished you can restart the service with `sudo systemctl restart webhook.service` once restarted you can use `sudo journalctl -u webhook.service -f`

    * If everything is set up mine starts by saying `"[webhook] 2026/12/02 21:16:17 version 2.8.0 starting"` then it sets up. Mine says
    ```
    
    Dec 02 21:16:17 ip-172-31-33-110 webhook[3645]: [webhook] 2026/12/02 21:16:17 attempting to load hooks from /etc/webhook.conf
    Dec 02 21:16:17 ip-172-31-33-110 webhook[3645]: [webhook] 2026/12/02 21:16:17 found 1 hook(s) in file
    Dec 02 21:16:17 ip-172-31-33-110 webhook[3645]: [webhook] 2026/12/02 21:16:17         loaded: redeploy
    Dec 02 21:16:17 ip-172-31-33-110 webhook[3645]: [webhook] 2026/12/02 21:16:17 serving hooks on http://0.0.0.0:9000/hooks/{id}
    Dec 02 21:16:17 ip-172-31-33-110 webhook[3645]: [webhook] 2026/12/02 21:16:17 os signal watcher ready

    ```

* (Sorry a bit lengthy) This essentially walks through the set up finding the `webhooks.conf` file finding the hook with the id name i gave it then loading it.

* To verify webhook is receiving payloads you do exactly what i stated above, you can run `sudo journalctl -u webhook.service -f` This gives you a live look at the service so if it receives a payload it will update live. 
    * For Docker you run `docker ps` which will load up a list of running containers. Assuming everything ran correctly and the script pulled the latest image and ran it, in `docker ps` you should see the new image and if ran quickly after running the script you should see running for a few seconds not however long it was before. 

* [Link to definition file](/deployment/webhook.conf)


### 2

* Inside my webhook service file from top to bottom.
    * the begging gives essentially the baseline details that are needed, like its `id`, what command to execute when ran, what directory its working in, a `response-message` and then a `trigger rule`.
    * The `"and":` essentially works like normal and/or, for the `conf` file to work all sub rules below it must work as well.
    * the first `match` is for the `type": "payload-hmac-sha256"` which is used by GitHub. this is what you compare your secret in your GitHub webhooks to. they get a `sha256` hash and if they match it confirms its the correct GitHub and continues.
    * The second `match` was for actions. This was set to a value of `completed` from the source `payload`. This will make the webhook wait until the GitHub action completed which ensured that DockerHub will get the updated image before pulling.
    * The Last `match` was for `workflow_run.conclusion` with a value of `success` this will make it where it will only deploy the command if it succeeds, if it doesn't it wont run the script.
* To enable and start the webhook service you would run
  * `sudo systemctl start webhook.service`
  * `sudo systemctl enable webhook.service`
* These commands first start the service then enable will make it start in the future when you boot your instance.

* Like stated previously one of the best ways to verify that your `webhook` service is capturing payloads and triggering the script is with `sudo journalctl -u webhook.service -f` This allows you to see real time feedback if it receives any payloads. If your `webhook.conf` file isn't fully filled in with a required `"payload-hmac-sha256"` requirement you can simply run `curl -X POST http://localhost:9000/hooks/{id}` If there is no secret requirement it should run and trigger the bash script. 

* [Link To Service File](deployment/webhook.service)

### Part 2 Sources

* [Webhooks](https://docs.github.com/en/webhooks/webhook-events-and-payloads)

* This source was helpful for understanding the different webhook events GitHub offers and how to use it on my `webhook.conf` file inside my EC2 instance. The link above was where i found `workflow_run`event (its at the bottom of the page). This allows GitHub to notify my EC2 instance when a GitHub actions workflow changes status being `success`, `failure`, `canceled` (and a few more). I chose this event as it will make my EC2 instance wait until the GitHub actions workflow has finished and ensure it was a success before building the container. `workflow_run.conclusion`. The `.conclusion` part with the `value: success` will make sure the workflow completes successfully or it wont deploy.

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

## Part 3

### 1

* To configure a GitHub Webhook, on GitHub go to settings in the repo you intend to add a webhook too. Then go to the Webhook tab. Within the webhook tab click `Add webhook`. The way to link this to your EC2 instance is your payload URL. In my case `http://100.62.144.234:9000/hooks/redeploy` this is the public IP of my EC2 instance, the port (and the default port) to `webhook.service`. Then `hooks` which is the default endpoint for the `webhook` service. Followed by `redeploy` which is the ID for the `webhook.conf` file in `/etc/webhook.conf` 
    * Then you enable the `Content type` to `application/json` and in the secret tab you enter in the secret that is also inside your `webhook.conf` file. As this will verify (in my case) with a hash value that will look like `sha256=****` they confirm they match and it allows confirms that the push is coming from an authenticated GitHub repo.

    * Below that keep SSL verification on (I suppose not 100% required to stay on if you only have `http` traffic like myself but it would be required for `https`) Then `which even would you like to trigger this webhook` is important. You want to select `Let me select individual events`. Inside your `webhook.conf` again, you want to match it with the even you configured. For my case I used `Workflow_runs` as during research i saw it can be used to confirm payloads run successfully but also really important for this project, I added in a success value to `workflow_run.conclusion`. This can allow (`success`, `failure` `cancelled` or `skipped` ) so it only deploys if the workflow finished successfully. As well as a completed value to `action` this ensures my GitHub action completes before continuing. In this case it wont pull the script that pulls the new docker image until its completed from the action.
        * I chose to do `workflow_run` and the reason I used this event over something like push is sort of explained above. A requirement for this was to ensure that the GitHub action has enough time to push the new image to docker hub then allowing the EC2 instance `webhook service` to pull it once its finished. Where as Push would try to trigger the `webhook` every time a new tag or commit was pushed to the GitHub and didn't wait for GitHub action to finish making `workflow_run` better for this example.

* There are a few ways to verify a successful payload delivery. The easiest being if it ran correctly you would check with `http:ec2pubip:9000/hooks/{id}` in your browser and if you make big obvious changes like I did you can see it update from the last versions. Another more simple way is going to the `Webhooks` tab in GitHub settings and the webhook will tell you if the last delivery was successful or not. Lastly (A way to confirm that it both, verify a successful payload delivery, and validate your webhook only triggers when requests are coming from GitHub). Inside of your EC2 instance do a command like `curl -X POST http://localhost:9000/hooks/{id}`. This curl uses `-X POST` to use `POST` instead of `GET` so you can send this command with your link and it should say something along the line of `"Hook rules were not satisfied."` So still inside of the EC2 instance run `sudo journalctl -u webhook.service -f` This will run the utility that will query logs, you us `-u webhook.services` to filter logs to show webhook ones then the `-f` essentially keeps the terminal open and prints logs as they happen.

(AI disclaimer) I knew that `journalctl`  existed we used it in class a few times, but I couldn't for the life of me remember how to use it or (at the time) the name so I used Gemini and asked it: 

"what is the command in ubuntu that allows you to see a live feed of active services"

it returned `"journalctl -f"` from there i looked up the other tags and how to use it properly.


### 2 Github vs. Docker webhooks.

* 


## Part 3 proof





### Part 3 sources