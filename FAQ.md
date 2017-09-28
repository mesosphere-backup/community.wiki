This is a collection of Frequently Asked Questions from our Slack channels

# Networking

**If I need to use an HTTP proxy in all my containers for north-south traffic, what do I need to configure as "no-proxy" for internal cluster services ? **

_A reasonable list seems to be :_

    .mesos
    .thisdcos.directory
    .dcos.directory
    .zk
    127.0.0.1
    localhost