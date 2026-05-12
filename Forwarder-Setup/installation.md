# Splunk Universal Forwarder Installation

## Download

The Splunk Universal Forwarder Linux .deb package was downloaded
from the official Splunk website.

## Installation

```bash
sudo dpkg -i splunkforwarder*.deb
```

## Start Forwarder

```bash
sudo /opt/splunkforwarder/bin/splunk start
```

## Configure Forward Server

```bash
sudo /opt/splunkforwarder/bin/splunk add forward-server 192.168.56.1:9997
```