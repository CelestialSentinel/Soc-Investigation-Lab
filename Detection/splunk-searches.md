# Splunk Searches

## View All Events

```spl
index=*
```

## Authentication Logs

```spl
source="/var/log/auth.log"
```

## Bash History Monitoring

```spl
source="/home/kali/.bash_history"
```

## Failed Authentication Attempts

```spl
index=* "Failed password"
```