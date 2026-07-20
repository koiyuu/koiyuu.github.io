---
title: How to make your first blog with Github Pages and Jekyll
date: 2026-07-20 15:00:00 +0800
categories: [technology]
tags: [jekyll]
---

Build a static website with Github Pages and Jekyll is very easy, with servel steps, you can make your own blog just like this one, or other type of static website based on a well-made Jekyll theme. In this artical, I'll teach you how to build a static blog using a Jekyll theme called `Chirpy`, and assume you use any version of windows system (such as windows 10/11). If you use other operating system, you might need to adjust it based on it (mainly related to WSL or docker), but you can still use it as a general guide.

## Install WSL

WSL (Windows Subsystem for Linux), it's a way to allow us to run Linux Distrubutions in a Windows system. We need to install WSL for docker, so we can focus on write our blogs without using too much time to install all of the dependencies (Ruby, RubyGems, GCC and Make), or messing up with your local Ruby installation, or perhaps you just won't write single line of Ruby code in any future and install too much unnecessary programs will make your OCD worse. Either way, we'll use docker in this tutorial.

Before you install WSL, at least for now, WSL can't co-exsit with Hyper-V, so if you installed some simulator that used Hyper-V, after install WSL, you might not able to use them. If Hyper-V is necessary for you, you can try to use virtual machine for docker. But I do recommand you try to switch simulator rather than install docker in a virtual machine if possiable.

For installing WSL, you need to open your `cmd`, or `powershell`, or `windows terminal`, with administrator Permissions. Since I switched to Windows 11, I use windows terminal daily, but you can still use old school ways (cmd or powershell) if you really love them. After you opened your terminal, type:

``` shell
wsl --version
```

If you installed wsl already, you should able to see which version you've installed. If not, you can install it by using:

``` shell
wsl --install
```

It'll install wsl and Ubuntu for you. Wait until it finished the installation, then you should restart your system. after reboot your computer, type this in your terminal:

``` shell
wsl --list
```

You should able to see "Ubuntu". If for some reason you can't see Ubuntu on your terminal, you can install it by using this:

``` shell
wsl --install Ubuntu
```

After this, you can close your terminal.

## Install Docker Desktop

Open docker's offical websit for docker desktop [https://www.docker.com/products/docker-desktop/](https://www.docker.com/products/docker-desktop/), download docker and install it step by step with docker's default recommandation (just press "next" everytime it requires your action). If you don't know which version of docker you should install and you are using windows, just click the button in the red circle:

![choose "Download for Windows - AMD64"](/assets/img/posts/2026-07-20-1714261.jpg)

Since we already installed WSL, you shouldn't have problems while install docker.

## Install VScode and Docker Extensions

TBC...

## Create GitHub Repo

TBC...

## Open Remote Repo in VScode

TBC...

## Configurate Template

TBC...

## Write Your First Post

TBC...

## Final

TBC...
