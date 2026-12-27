<h1 align="center">Vagrant Desktop 2 - Reproducible Local VM Environments on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-44cc11?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Vagrant Desktop 2, local VM manager, Vagrantfile, dev environments, Windows VM workflow</i></p>

<p align="center"><img src="./assets/cover.png" alt="Vagrant Desktop 2 on Windows, reference page banner" width="100%"></p>

<h2 align="center">Setup Assistant</h2>

<p align="center">
  <a href="https://dedzi1987.github.io/vagrant-desktop-2/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user
​
A contract backend engineer who has run Vagrant Desktop 2 for about three years, mostly spinning up throwaway Linux and Windows guests to match client server stacks. The work is short engagements, so environments get built, used, and torn down weekly.

## Opening question

> Q: What does a normal day with Vagrant Desktop 2 actually look like for you?

Most mornings start with `vagrant up` on whatever project folder I am on. The VM boots with the shared folder already mounted, so I edit on Windows and run the build inside the guest. The machine list pane tells me which boxes are running before I touch anything.

## On the workflow
​
> Q: How do you start a new project?

I copy the Vagrantfile from the last similar job and edit the box name and forwarded ports. Then `vagrant init` if it is a fresh folder. I keep the file in git, so a new machine on the team is one clone and one `vagrant up` away from identical.

> Q: What happens in the middle of a long working session?

I live in `vagrant ssh` and `vagrant status`. If a dependency install goes sideways, `vagrant snapshot save` before the risky change and `snapshot restore` after. The snapshot panel is plain, but it has saved me an hour more than once.

> Q: How do you wrap up and hand things off?

`vagrant package` when a client wants the exact guest image, plus the Vagrantfile in the repo. Before that I run `vagrant halt` and check the provisioner log one last time. If the box is disposable I just `vagrant destroy` and move on.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Provisioners | shell scripts first, always |
| Snapshots | worth learning early |
| Shared folders | best kept at defaults |
| Base boxes | pin the version, never float |
| Port forwarding | keep the list short |

## Closing question

> Q: What would you tell someone starting with Vagrant Desktop 2 today?

Commit the Vagrantfile on day one, before the first box even boots. Everything else, snapshots, port maps, provisioners, is recoverable. A config file that lives only on your laptop is not.

## Notes

Vagrant and Vagrant Desktop are trademarks of HashiCorp. Vagrant Desktop 2 is an independent Windows application and is not affiliated with or endorsed by HashiCorp. Behavior of guest boxes depends on the provider and box image you choose.

<!-- m:2c0bfffa41 -->
