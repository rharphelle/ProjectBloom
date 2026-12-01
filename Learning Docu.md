# Learning Docker / AWS / Teraform / Git with one project!
</p>

With this project, I intend to consolidate some of the things I have learnt with what I am currently learning. Here is the breakdown.

What I have learnt:
* AWS IAM
* Git
* Terraform

What I want to learn
* Using docker
* Using AWS on local with Floci

### What I intend to achieve

I intend to use this project to consolidate all my learning. The rough goal is going to be that I will run my AWS environment on local with Floci in a contenerized image on Docker while using Terraform IaC to deploy and manage my resources with specific focus on AWS IAM and Identity center while i use Git to keep record and store my commands and actions.

First of all, I need to setup my AWS local using Floci.

To do that I had initially installed Docker desktop on my workstation. Before installation i needed to confirm that i had WSL (Windows subsystem for Linux) V2.

To verify, i ran the command 
```powershell
wsl --status
``` 
I got the output `Windows Subsystem for Linux is not installed` so I had to install wsl with the command
```
wsl ---install
```
After succesfully installing wsl, I proceeded to download and install the docker desktop on  my workstation.

Since I am working on documenting this journey, I proceeded to create a dedicated directory before running the commands to install Floci

```
mkdir Floci_AWS
dir
cd .\Floci_AWS\
```

Afterwards, I did a check of my docker version before running the command to install Floci
```
docker --version

docker run -d --name floci -p 4566:4566 -v /var/run/docker.sock:/var/run/docker.sock floci/floci:latest
```
During the install of floci, I got some pop-up prompts which i responded to and along the line, required me to restart docker.
After restarting docker, I ran `docker ps` to validate that Floci is running but i got the output with no container showing. I try to reinstall floci,but I get an output it says `"...a container with the name already exists"`

Here, I have a challenge: Floci is instlled but I cant find it. The easy fix would be to clean up the Floci that appears to be running but first, I need to validate its status by running
```
docker ps -a
```
The difference between this and the previous command is that it displays all the existing containers irrespective of the status while without the `-a` only outputs running containers. Reviewing the output helped me to validate that truly, Floci is installed but is stopped, this is mostlikely as a result of the restart prompts I got along the line.

To further validate my suspicion, I ran 
`docker logs floci` which returned all logs recorded when I was installing Floci and eading through, I saw the below lines which validated that indeed Floci was installed but stopped shortly after

```
15:49:13,736 — floci 2.6.0 native started in 0.284s. Listening on: [http://0.0.0.0:4566](http://0.0.0.0:4566) (Even the docker.sock pool connected fine!)

15:53:50,234 — === AWS Local Emulator Shutting Down ===
```
With that, I knew that all that i needed was to start Floci by running  `docker start floci` and voila! Floci is up and running.

I revalidated this by running `docker ps` which returned my Floci image this time around.

A final validation was to run the below command to test Floci with a quick endpoint check (for AWS CLI)
```
curl http://localhost:4566/_localstack/health
```

After initializing and validating that my Floci container is running, the next step is to set the environment variabes to point to the Floci container

I need to set those environment variables because I want the AWS CLI to talk to the local Floci container instead of trying to connect to real Amazon AWS servers over the internet.

As seen in the Floci documentation and guide, the variables are below

```
export AWS_ENDPOINT_URL=http://localhost:4566
export AWS_ACCESS_KEY_ID=test
export AWS_SECRET_ACCESS_KEY=test
export AWS_DEFAULT_REGION=us-east-1
```

Without those variables, the AWS CLI will fail with a `"Unable to locate credentials"` error, or worse, accidentally send requests to real AWS if there are real credentials configured on my laptop.

Setting `AWS_ENDPOINT_URL=http://localhost:4566` redirects all AWS commands to your local Floci container on port 4566, while test / test satisfies the AWS CLI's requirement for an Access Key and Secret Key.

To set the env vars, i could run the command directly in the container (exec) or use my commandline in powershell. However, to use command line in powershell, I had to first open an interactive shell inside my floci container by running 

```
docker exec -it floci /bin/sh
```

Finally, reviewing the Floci documentation, I found that Floci includes a built-in web console (Floci UI) that lets you browse S3 buckets, query DynamoDB tables, invoke Lambdas, inspect SQS queues, and manage IAM users visually in your browser.

To open the console URL in browser
* Make sure your floci container is running (docker ps), then visit:
` http://localhost:4566/_floci/ui`

* Verification: On your very first visit, you will see a brief "starting the console" screen while Floci automatically pulls the floci/floci-ui image and starts a sidecar container on port 4500, then redirects you straight to the dashboard.

After the web console loaded completely, I ran ` docker ps` in the VS Code terminal and I could see a second container `floci-ui` running alongside floci on port 4500

