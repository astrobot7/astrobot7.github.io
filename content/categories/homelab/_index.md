+++
title = 'Homelab'
description = 'The small cluster I run at home, first on Docker Swarm and now on k3s.'
featuredImage = '/images/covers/categories/homelab.svg'
+++

My homelab is a few ARM boards and an x86 box across two locations, joined over Tailscale. It started as a Docker Swarm with Portainer deploying every stack from one Git repo, and now runs k3s with Flux deploying from Git. These posts cover how I keep it running without babysitting it, like pinning images by digest and letting a self-hosted Renovate handle updates.
