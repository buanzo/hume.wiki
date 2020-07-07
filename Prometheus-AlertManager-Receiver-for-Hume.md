If you use Prometheus in your infrastructure, you are probably aware of how awesome it is going from 'Disk is 70% full' to 'Disk will be full in 4 hours at the current write rate'.

You can implement a hume-webhook receiver for AlertManager by editing alertmanager.yml like this:

    receivers:
    - name: hume-webhook
      webhook_configs:
      - url: "http://localhost:8090/"
    route:
      group_by: ['alertname', 'cluster', 'service']
      group_wait: 10s
      group_interval: 5m
      receiver: hume-webhook
      repeat_interval: 3h

This is a work in progress! humed-1.2.12 from Pypi implements all necessary code, but the script that implements the receiver itself (the one that binds to localhost:8090) needs to be taken from the git repo: https://github.com/buanzo/hume/blob/master/hume_alertmanager_receiver.py

Once it is stable and includes all necessary command like arguments I will add it to the pypi release.

