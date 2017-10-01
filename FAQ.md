This is a collection of Frequently Asked Questions from our Slack channels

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

Auth tokens provide a mechanism for authenticating automatically, although they have an expiry period and may need to be renewed. 

Useful thread on automating token renewal

https://groups.google.com/a/dcos.io/forum/?utm_medium=email&utm_source=footer#!msg/users/zj-R3_uDIlQ/-NOJwguLBwAJ