# AKA

## Overview

AKA uses a custom EnPack (AKA_Triage_Tool.EnPack) for OpenText Encase or a standalone Ruby script (aka.rb) to automatically exports useful DFIR artifacts from evidence images and then triggers a set of Ruby scripts to automate parsing and filtering those artifacts with additional tools.  It also mounts the associated evidence files as read-only and AV scans them with Windows Defender.  

AKA isn't trying to reinvent the wheel, it's just providing an axle for a bunch of free/opensource wheels built by much smarter wheel makers to rotate on.

## Aside

AKA was created for my freinds and myself.  I develop/maintain it in my spare time.  

I am fully aware AKA reproduces some tasks that Encase and other DFIR suites are already capable of, that there are projects in PowerShell and Python that do somthing similar.  That's cool.  Also, I'm just an ad-hoc programmer and understant that my code is not optimal and probably doesn't follow coding standards.

If this project is useful to you, great.  If not, don't use it.  Feel free to offer constructive critisism and request additions or filters *(custom csv filters are in the works, but not yet ready)* be added for any free/opensource tools.

## Requirements

1) A Windows system. (I've only tested this on up-to-date Windows 10 x64 systems.)

2) Ruby, which can be downloaded and installed from here: https://rubyinstaller.org/
