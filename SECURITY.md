# Security

If you find a security problem in one of these projects, please tell me privately first, so that a fix is out before the details are.

## How to report

Open the repository the problem is in, then **Security** > **Report a vulnerability**. Only you and I see what you write there. If you are not sure which repository it belongs to, use [Labyrinth OS](https://github.com/Artifex-Technologies/Labyrinth_OS/security/advisories/new).

Please do not open a public issue or pull request for it.

What helps me most:

- which project and version it is (`pacman -Q NAME` on Labyrinth OS)
- what somebody could do with it, and what they need for that: an account on the computer, the same network, a file you open
- the steps that show it, or a small example

Leave out passwords, keys, and other people's data.

## What happens then

I work on this alone. I aim to answer within a week, and I tell you whether I can reproduce the problem and what I plan to do. When the fix is out I publish what was wrong and which version fixes it, with your name if you want it there. There is no bounty.

## Which versions get fixes

The newest one of each project. Labyrinth OS and Yggdrasil get their updates as packages, so a fix reaches every computer that updates. An older image of Labyrinth OS is not repaired; update after installing it.

## What belongs somewhere else

Labyrinth OS is built on Arch Linux and CachyOS. A problem in one of their packages belongs to [Arch Linux](https://security.archlinux.org) or [CachyOS](https://github.com/CachyOS), and one in the program itself to the people who make it. If the problem comes from how I set a program up, it is mine.
