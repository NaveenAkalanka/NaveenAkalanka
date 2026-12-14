<p>
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="./Assets/rack/hero-mobile-dark.svg">
  <source media="(max-width: 600px)" srcset="./Assets/rack/hero-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./Assets/rack/hero-dark.svg">
  <img src="./Assets/rack/hero-light.svg" width="100%" alt="Naveen Akalanka. Infrastructure engineer in Sri Lanka. Linux, networking, and cloud as code.">
</picture>
</p>

I started in networking and kept digging into whatever the network was connected to: Linux, virtualization, storage, and now cloud. I've been a system administrator since 2021. At home I run a Proxmox server where every change goes through Terraform and a pipeline.

[LinkedIn](https://www.linkedin.com/in/naveen-akalanka) is the best place to reach me.

## Infrastructure as code

### [Terraform Proxmox Platform](https://github.com/NaveenAkalanka/Terraform-Proxmox-Platform)

My home lab, managed like production. VMs, containers, firewall rules and backup jobs are all defined in Terraform, and GitLab CI is the only way a change gets in. This is the route it takes:

<p>
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="./Assets/rack/pipeline-mobile-dark.svg">
  <source media="(max-width: 600px)" srcset="./Assets/rack/pipeline-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./Assets/rack/pipeline-dark.svg">
  <img src="./Assets/rack/pipeline-light.svg" width="100%" alt="A change is pushed to a branch, passes fmt, tflint and gitleaks, gets a Terraform plan, waits for a person to press Run, then moves from dev to staging to prod by merge request.">
</picture>
</p>

The modules are versioned and tested, and a nightly job checks for drift. The repo also covers what went wrong. Early on I removed one entry from a `count` list and Terraform destroyed the wrong container, so now everything with a name uses `for_each`.

The public copy is sanitized. You can [replay an apply in the live preview](https://terraform-proxmox-platform.netlify.app/) without installing anything.

### [CloudOps Series](https://github.com/NaveenAkalanka/CloudOps-Series)

Seven small DevOps projects built around one sample app. The [first one](https://github.com/NaveenAkalanka/CloudOps-Series/tree/main/aws-terraform-ansible) is finished: Terraform builds separate dev and prod networks on AWS, then Ansible configures the servers and deploys the app. Run the playbook a second time and it changes nothing. The AWS bill for it came to less than a dollar.

## Tools I've built

Mostly things I needed and couldn't find.

<table>
<tr>
<td width="154">
<a href="https://github.com/NaveenAkalanka/ScanEye">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./Assets/rack/scaneye-dark.svg">
  <img src="./Assets/rack/scaneye-light.svg" width="128" alt="Hosts lighting up during a network scan">
</picture>
</a>
</td>
<td>
<b><a href="https://github.com/NaveenAkalanka/ScanEye">ScanEye</a></b><br>
Finds every device on your LAN and shows it in the browser. Browsers can't scan a network themselves, so an Nmap container does the scanning and streams results to the page.<br>
<i>Docker, Nmap, Node.js, React</i>
</td>
</tr>
<tr>
<td width="154">
<a href="https://github.com/NaveenAkalanka/ClusterEye">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./Assets/rack/clustereye-dark.svg">
  <img src="./Assets/rack/clustereye-light.svg" width="128" alt="A grid of used and free IP addresses">
</picture>
</a>
</td>
<td>
<b><a href="https://github.com/NaveenAkalanka/ClusterEye">ClusterEye</a></b><br>
An inventory for clusters, VMs, containers, disks and IP addresses. It maps each /24 and refuses to let two nodes claim the same IP.<br>
<i>React, Firestore</i>
</td>
</tr>
<tr>
<td width="154">
<a href="https://github.com/NaveenAkalanka/NuxView">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./Assets/rack/nuxview-dark.svg">
  <img src="./Assets/rack/nuxview-light.svg" width="128" alt="A folder tree opening up">
</picture>
</a>
</td>
<td>
<b><a href="https://github.com/NaveenAkalanka/NuxView">NuxView</a></b><br>
Draws a Linux server's filesystem as a graph you can explore, including ownership and permissions. Installs with one command.<br>
<i>Python, React, TypeScript</i>
</td>
</tr>
<tr>
<td width="154">
<a href="https://github.com/NaveenAkalanka/lookmd">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./Assets/rack/lookmd-dark.svg">
  <img src="./Assets/rack/lookmd-light.svg" width="128" alt="Markdown source next to its rendered page">
</picture>
</a>
</td>
<td>
<b><a href="https://github.com/NaveenAkalanka/lookmd">lookmd</a></b><br>
Opens a folder of Markdown the way VS Code opens a project. It only touches a file when you press save.<br>
<i>TypeScript, Fastify, React, CodeMirror</i>
</td>
</tr>
<tr>
<td width="154">
<a href="https://github.com/NaveenAkalanka/Savit">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./Assets/rack/savit-dark.svg">
  <img src="./Assets/rack/savit-light.svg" width="128" alt="Points orbiting in a constellation">
</picture>
</a>
</td>
<td>
<b><a href="https://github.com/NaveenAkalanka/Savit">Savit</a></b><br>
A self-hosted home for saved links, with full-text search and a 3D constellation view you can drag around.<br>
<i>TypeScript, Fastify, React, libSQL</i>
</td>
</tr>
<tr>
<td width="154">
<a href="https://github.com/NaveenAkalanka/PoseFit-V2">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./Assets/rack/posefit-dark.svg">
  <img src="./Assets/rack/posefit-light.svg" width="128" alt="A joint angle being measured">
</picture>
</a>
</td>
<td>
<b><a href="https://github.com/NaveenAkalanka/PoseFit-V2">PoseFit V2</a></b><br>
Estimates 3D joint angles that stay accurate whichever way the person or the camera is facing.<br>
<i>JavaScript, computer vision</i>
</td>
</tr>
</table>

More in [my repositories](https://github.com/NaveenAkalanka?tab=repositories), including [ScrollSync](https://github.com/NaveenAkalanka/ScrollSync) for hands-free reading and [SerenityEcho](https://github.com/NaveenAkalanka/SerenityEcho), an ambient sound mixer that works offline.

## What I work with

<table>
<tr><td><b>Systems</b></td><td>Linux, Proxmox, LXC, TrueNAS, ZFS</td></tr>
<tr><td><b>Networking</b></td><td>Cisco, VLANs, DNS, DHCP, Traefik, Cloudflare, Wireshark, Nmap</td></tr>
<tr><td><b>Cloud and automation</b></td><td>AWS, Azure, Terraform, Ansible, GitLab CI, GitHub Actions</td></tr>
<tr><td><b>Containers</b></td><td>Docker, Kubernetes, Minikube</td></tr>
<tr><td><b>Code</b></td><td>TypeScript, Python, Node.js, React</td></tr>
</table>

I also have a background in graphic and 3D design, and it shows in how my tools look. I use AI agents to write code faster, but the architecture and the review are mine.

## Education

**BSc (Hons) Computer Networks**, University of Wolverhampton, 2024<br>
First Class Honours, with awards for the highest marks in the batch and the best dissertation

**HND Computing (Networking and Telecommunications)**, Pearson, 2023<br>
Distinction
