---
title: "Why I use NixOS on my VPS"
description: "I liked Gentoo enough to spend hours tweaking it. Moving all those tweaks to another VPS was a different matter."
pubDate: "2026-12-14T03:15:00Z"
---

Of the Linux distributions I've used on my VPS, Gentoo was the one I took to most quickly. NixOS was the one I could barely make sense of when I first looked at the configuration files. I use NixOS now.

## Debian and Arch

I started with Debian and was quite happy with it for a while. I like trying new releases, though, and eventually I got tired of how old some of the packages in Debian were. So I switched to Arch.

On Arch, sooner or later I'd want something from the Arch User Repository (AUR). To install an AUR helper, I first had to build it, and `makepkg` won't run as root.

I'm the only person who uses my VPS. I'd already set up SSH key authentication and opened just three ports in the firewall, 22, 80 and 443. At that point, creating a separate user just to build packages felt like a nuisance.

I also found `pacman -S` awkward to type. It seems a silly thing to mention, but it bothered me often enough that I still remember it.

I moved on to Gentoo.

## What I liked about Gentoo

For all my complaints about Debian's packages being too old, I didn't actually want the latest version of everything. On Gentoo I could be as particular as I liked.

I could leave most of the system on stable keywords and accept a testing keyword for a single package. If I wanted to try a beta release of one program and stick to a particular version of another, I could do that too. Then there were USE flags, which let me pick the features I wanted compiled into each package.

I could happily spend an evening deciding what to compile into a program. I was considerably less happy waiting for a large program to compile when all I wanted to do was use it.

Moving to another VPS was a chore, too. By then I'd made all sorts of little exceptions for individual packages, and I had to gather them up and copy them over along with the rest of my settings. The more time I spent getting Gentoo just the way I liked it, the less I looked forward to moving.

So I went looking for another distribution and came across NixOS.

## Getting past the Nix files

What appealed to me about NixOS was that I could describe the system I wanted in a set of configuration files and use those same files to build it on another machine.

Then I opened one of the files. I don't know how to code, and I had trouble following the nesting. I could see an option I wanted to change and still have no idea where in my own configuration it belonged.

I hesitated for a while, then asked an [AI agent](/blog/ai-agents/) to write the configuration for me. That's still how I do it. AI has written almost all of my NixOS configuration files.

Take the three ports I mentioned earlier. I know exactly which ones I want open. What I needed help with was expressing that in Nix. Once the firewall rules are in the configuration, they go with me to the next VPS, along with the packages I've chosen and the services I've enabled.

I'd still have to account for things like a different disk layout and move the actual data over. But I can spend an evening tinkering with a service, get it working just the way I like it, and know that I've already done most of the work of setting it up on the next VPS.
