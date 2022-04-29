<table>
  <tr>
    <th>Contents</th>
  </tr>
  <tr><td>

- [Introduction](#introduction)
- [First things to try](#first-things-to-try)
- [The log files](#the-log-files)

---

- [Common issues and some solutions or workarounds](#common-issues-and-some-solutions-or-workarounds)
  - [When Sonic Pi doesn't start up properly](#when-sonic-pi-doesnt-start-up-properly)
    - [Startup Issues - All Platforms](#startup-issues---all-platforms)
      - [Ports unavailable](#ports-unavailable)
      - [Unable to create [path]/.sonic-pi due to permissions errors](#unable-to-create-pathsonic-pi-due-to-permissions-errors)
    - [Startup Issues - Raspberry Pi OS/Raspbian/Linux](#startup-issues---raspberry-pi-osraspbianlinux)
      - [Raspberry Pi OS/Raspbian: Critical boot errors](#raspberry-pi-osraspbian-critical-boot-errors)
      - [Linux: Trouble with JACK or Pipewire](#linux-trouble-with-jack-or-pipewire)
        - [Real-time mode](#real-time-mode)
        - [Missing Pipewire dependencies](#missing-pipewire-dependencies)
  - [When Sonic Pi starts up, but behaves unexpectedly while running](#when-sonic-pi-starts-up-but-behaves-unexpectedly-while-running)
    - [Running Issues - All Platforms](#running-issues---all-platforms)
      - [No sound](#no-sound)
      - [Stuttering, slowing down or halting](#stuttering-slowing-down-or-halting)
      - [Unexpected errors](#unexpected-errors)
      - [Uncomfortable sounds when using samples, synths or FX](#uncomfortable-sounds-when-using-samples-synths-or-fx)
    - [Running Issues - Linux](#running-issues---linux)
      - [There is no sound with use_synth :piano](#there-is-no-sound-with-use_synth-piano)

---

- [Still not working?](#still-not-working)
  - [Search the existing GitHub issues](#search-the-existing-github-issues)
  - [Add a new GitHub issue if necessary](#add-a-new-github-issue-if-necessary)
  </td></tr>
</table>

# Introduction

Sometimes, Sonic Pi may not work properly, or behave in unexpected ways.

What follows is a guide to troubleshooting some of the most common issues that occur, (including some workarounds or possible solutions), and details of the best way to raise an issue if you still end up needing to ask for help or bring something to our attention.

:warning: Note: We are currently working on the next version of Sonic Pi, to be released soon. There are some differences between the existing and new versions of Sonic Pi that this guide does not currently fully take into account - so if you are having issues with a stable released version of Sonic Pi, it's worth keeping this in mind. If you have any questions about or problems with this guide due to that, feel free to reach out to us in any of the places we gather as a [community](https://github.com/sonic-pi-net/sonic-pi/blob/dev/COMMUNITY.md). We'll be updating this guide when the new release is out.

# First things to try

If you encounter an issue with Sonic Pi, it's always a good idea to try these things first:
1. Make sure you're using the latest version of Sonic Pi.

   :information_source: You can find the current version in the bottom bar of the UI, or at the top of the GUI log file. See https://sonic-pi.net to find the latest version.

2. Try restarting Sonic Pi and see if that resolves your issue.

3. Try restarting your system and see if that resolves your issue.

If those don't work, then see below for a few more things you can try - including a list of some common issues and suggestions that may help to solve them. Hopefully they'll help you resolve your issue. :)

# The log files
If you are seeing errors or experiencing unexpected behaviour when trying to use Sonic Pi, its log files may provide clues such as error messages that might indicate possible causes.
You can find the log files in one of two ways:
- If you are having an issue with an error when Sonic Pi tries to start up, then if it shows a pop up window with the startup error message, the button labelled 'Show Details...' reveals an error report containing these log file details.
- Otherwise, these can be found usually in your home directory, (or the location set by the `SONIC_PI_HOME` environment variable) at `.sonic-pi/log`.

---

# Common Issues and some solutions or workarounds

If you come across any other issues, and want to help others going through them, then do let us know, and we can update this list. :)

## Low memory available
If the device you are using to compile Sonic Pi does not have enough RAM available to complete the build process, it may stop with an error.
This is typically more of a problem on devices such as the Raspberry Pi.

Solutions include:
- Creating (or increasing the size of) a swap file. Information such as [More Memory On Raspberry Pi](https://raspberrypi.stackexchange.com/questions/66913/more-memory-on-raspberry-pi) may help.

## Outdated software dependencies
Sometimes the pace of software updates in various Operating Systems moves faster than Sonic Pi development. This can mean that occasionally the versions of software packages that Sonic Pi is built to depend on become outdated and no longer available through that Operating System's standard software repositories, (or new additional packages are required), and the missing software packages prevent the build from completing successfully.

Solutions include:
- Finding out which packages are missing by examining the messages in the unsuccessful build process, and what the dependencies _actually_ are. (Maybe they've just been renamed slightly). Then, updating Sonic Pi's build scripts or guides to change the required software dependencies.
---

# Still not working?
Don't worry! Here's some ways you can look for more clues, or ask for help: 

## Search the existing GitHub issues


### Add a new GitHub issue if necessary
If you know your version of Sonic Pi is up-to-date, there's nothing relevant in the common issues and solutions in this guide, _and you haven't found any existing issues on the [GitHub Issues page](https://github.com/sonic-pi-net/sonic-pi/issues) that match your specific errors or situation_, then it's fine to add a new one there. Keep in mind that 1) the smaller the list of issues the better, (so that it's easier for the developers to manage!) but also 2) it's helpful when _each issue's details are as unique as possible_ (so that we can see every kind of issue separately at a glance).
If you're going to raise a new issue, then the more information you can provide about your problem, and the setup of your Sonic Pi system, the better. There are many details that will be useful for helping other people to troubleshoot with you. Some of these might include:
- Your computer's Operating System (and which version).
- Your version of Sonic Pi.
- Information from the log files. See [The log files](#the-log-files) above for details.
- (Minimal) examples of any code snippets you were trying to run.
- Detailed steps or descriptions of what you were doing, what happened, and what you were expecting to happen instead.
- Ideas about possible causes and/or solutions, if you have any. (Even better, send us a pull request!)
