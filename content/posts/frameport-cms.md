+++
draft = false
tags = ["personal", "projects", "vibe", "holiday project"]
categories = ["personal", "projects"]
title = "Built my first CI/CD Pipeline"
description = "Vibe coded blog CMS that I've developed a whole devops pipeline around to automatically update my docker container."
date = "2026-12-27"
image = "https://cdn.chris-smith.net/posts/frameport-cms/frameportheader-24a2215ca303.webp"
+++
This was my favorite project over the break and completely unplanned.  It started off as me modifying my existing blog photo tool into what became a completely fleshed out vibe coded blog CMS system that I call Frameport.  I wanted to host this new system on my server instead of locally on my Mac so it would be device agnostic. But I also wanted it to be like other docker containers I've setup using Unraid docker templates so that when I make an update to the code, the update appears as available in Unraid.

Changes were made to the code and an update appears as available in Unraid.
![Docker container with available update](https://cdn.chris-smith.net/posts/frameport-cms/screenshot-2026-12-27-at-7-25-04-pm-4bdb072b3f1a.webp)

Side note my CMS system is pretty cool too. Instead of doing all of my blog posts in VS Code, my CMS system allows me to modify my markdown posts/pages, upload images to Cloudflare R2, preview articles, and publish changes to GitHub to appear on my blog, all from a web interface. 

Peak at Frameport

![Frameport image](https://cdn.chris-smith.net/posts/frameport-cms/screenshot-2026-12-27-at-8-39-54-pm-90eba8ee2b9e.webp)

## How did I get started?

My code already existed on a self hosted instance of Gitea.  I've been uploading all of my code to Gitea instead of Github because I want to keep it private while also having more control over the platform it's on.

The blog posts themselves are still on Github which Frameport can upload to.  This lets allows me to keep Gitea isolated.

The only thing I didn't have was a VM to host the runner.  I'd always heard of runners at work but never knew what they were used for.  

My initial mistake was completely isolating the VM for the runner which included isolating it from accessing the internet.  But what I later found was that if my changes to code introduced anything that the runner would need to download, it'd completely break the process.

That's what exactly happened in this image.
![Code change automation broke](https://cdn.chris-smith.net/posts/frameport-cms/screenshot-2026-12-27-at-4-19-12-pm-56dc7bda9924.webp)

## How does it all work together

When I upload code changes to Gitea it triggers an automation that does a series of tests, builds a new docker container, and tests to verify the container works ok.  This is what ChatGPT codex help me script together.

| Stage | Purpose |
| --- | --- |
|Source checkout	| Retrieves the exact commit being built.|
|JavaScript validation |	Checks the syntax of your frontend JavaScript files.|
|Formatting tests |	Validates editor behavior and Markdown formatting.|
|Docker build	| Builds a Linux AMD64 production image.|
|Python unit tests |	Tests backend functionality inside the newly built container.|
|Smoke tests	| Verifies the application starts and authentication boundaries behave as expected.|
|Publication |	Publishes the image only after the preceding checks succeed.|

After that's completed the new docker container is made available on Gitea with the :latest tag.  Unraid see's the new container and puts an icon next to the container name to let me know an update is available.  To update the live container in Unraid I only need to click that notification and accept.  If for some reason that container fails I can still specify the old container in Gitea with it's version tag.

## Automation flow
       
```
Development (MacBook Pro)
                   │
                git push
                   │
                   ▼
           Self-hosted Gitea
                   │
             Gitea Actions
                   │
                   ▼
        Dedicated Ubuntu Build VM
          ┌───────────────────┐
          │ Checkout Source   │
          │ JavaScript Checks │
          │ Formatting Tests  │
          │ Docker Build      │
          │ Python Unit Tests │
          │ Smoke Tests       │
          └───────────────────┘
                   │
              Tests Pass
                   │
                   ▼
       Gitea Container Registry
          ┌───────────────────┐
          │ frameport:latest  │
          │ frameport:<SHA>   │
          └───────────────────┘
                   │
          Manual Update Approval
                   │
                   ▼
             Unraid Docker
                   │
                   ▼
               Frameport
```

This whole thing is definitely over engineered and I could have definitely just grabbed the code and built a new container whenever I made changes. But it was a nice learning process that I might be able to build more projects off of in the future.
