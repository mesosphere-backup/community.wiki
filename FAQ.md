This is a collection of Frequently Asked Questions from our Slack channels. We've just started building up this content, and will be adding to it on a regular basis. If you have anything which you think would be useful to our community, please add it here. 

# Installation

**Can I add master nodes to an already deployed cluster ?**

No, you can't scale master nodes in DC/OS or Mesos. You would need to create a new cluster with more masters. 


# Networking

**If I need to use an HTTP proxy in all my containers for north-south traffic, what do I need to configure as "no-proxy" for internal cluster services ?**

_A reasonable list seems to be :_

    .mesos
    .thisdcos.directory
    .dcos.directory
    .zk
    127.0.0.1
    localhost

# Authentication

**How do I authenticate automated processes to run commands against the DCOS API ?**

[Authentication tokens](https://dcos.io/docs/1.10/security/iam-api/) provide a mechanism for authenticating automatically, although they have an expiry period and may need to be renewed. 

There is a useful [thread](https://groups.google.com/a/dcos.io/forum/?utm_medium=email&utm_source=footer#!msg/users/zj-R3_uDIlQ/-NOJwguLBwAJ) on the mailing list discussing possible solutions to automating token renewal

