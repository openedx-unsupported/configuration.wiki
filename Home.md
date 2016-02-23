####  Depreciated

The documentation in this wiki is depreciated, and is being replaced by the [Open EdX Ops Wiki](https://openedx.atlassian.net/wiki/collector/pages.action?key=OpenOPS)

All the information below is being kept here for historical purposes - Please contribute new updates to the [Open EdX Ops Wiki](https://openedx.atlassian.net/wiki/collector/pages.action?key=OpenOPS)

# About

This repo holds the scripts used to set up and operate the edX
platform.

* **Ansible** -- takes raw compute resources and configures them so they
   can run edX services.  
* **CloudFormation** -- provision and set up the set of services you
  need to host the edX stack with Amazon Web Services.  A lot of the
  Amazon alphabet soup is brought to the party:
    * Servers (EC2)
    * Network access control, NAT, and policy (VPC)
    * Primary Student Database in MySQL (RDS)
    * Load Balancers (ELB)
    * Memcache (ElastiCache)

Please see our Ansible [coding conventions](https://github.com/edx/configuration/wiki/Ansible-Coding-Conventions) before contributing to this repo.

# Installation 

## IMPORTANT

The edX configuration scripts need to be run as root on your servers and will make changes to service configurations including, but not limited to, sshd, dhclient, sudo, apparmor and syslogd. Our scripts are made available as we use them and they implement our best practices. We strongly recommend that you review everything that these scripts will do before running them against your servers. We also recommend against running them against servers that are hosting other applications.  No warranty is expressed or implied.

## Installation options

* [edX Developer Stack](https://github.com/edx/configuration/wiki/edX-Developer-Stack) - for development, not production
* [edX Full Stack](https://github.com/edx/configuration/wiki/edX-Full-Stack) - this is all edX services 
running on a single server
* [edX AMIs](https://github.com/edx/configuration/wiki/Single-AWS-server-installation-using-Amazon-Machine-Image) - launch edX in AWS on a single server using a pre-installed image
* [edX Ubuntu 12.04 64-bit installation](https://github.com/edx/configuration/wiki/edX-Ubuntu-12.04-64-bit-Installation) - this will install edX on an fresh Ubuntu 12.04 server

*For the production stack configurations see [edX-Managing-the-Full-Stack](https://github.com/edx/configuration/wiki/edX-Managing-the-Full-Stack) for how to manage and update the server once it is running*

## Issues/Bugs

* Please report any technical problems in [JIRA] (https://openedx.atlassian.net/). Prior to filling an issue/report, make sure to take a look at how best to [file a quality bug report.](https://openedx.atlassian.net/wiki/display/SUST/How+to+File+a+Quality+Bug+Report)

## Where to get more info

* The Mailing list [openedx-ops](http://groups.google.com/forum/#!forum/openedx-ops) on googlegroups.
* Chat with us on the [#edx-code IRC channel on the Freenode network](webchat.freenode.net/?channels=#edx-code). If you're unfamiliar with IRC, [we have some documentation for how to use it](https://openedx.atlassian.net/wiki/display/OPEN/IRC).

# Other links
* [Stanford notes](https://github.com/edx/configuration/wiki/Stanford-Notes)
* [AWS Installation Notes](Single-AWS-server-installation-using-Amazon-Machine-Image)