# Forwarder Configuration

## Monitored Log Files

### Authentication Logs

```bash
/var/log/auth.log
```

### Bash History

```bash
/home/kali/.bash_history
```

## Add Monitor Commands

```bash
sudo /opt/splunkforwarder/bin/splunk add monitor /var/log/auth.log
```

```bash
sudo /opt/splunkforwarder/bin/splunk add monitor /home/kali/.bash_history
```