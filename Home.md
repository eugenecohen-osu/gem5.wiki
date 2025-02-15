# Getting Started

This flow has been tested under an Ubuntu 24.04 host.  Building uses docker, ensure you've installed docker with the commmand:

`sudo apt install docker.io pre-commit`

Clone the repo.

Verify your docker wrapper is working with:

`./docker-run uname -a`

you should see output from the uname command like:

Linux <hostname> 6.8.0-52-generic #53-Ubuntu SMP PREEMPT_DYNAMIC Fri Jan 10 23:39:43 UTC 2025 aarch64 aarch64 aarch64 GNU/Linux


