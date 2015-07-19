# Install Suricata

    $ sudo add-apt-repository ppa:oisf/suricata-stable
    $ sudo apt-get update
    $ sudo apt-get install suricata

Check if Suricata is correctly installed:

    $ suricata -V

To stop the Suricata service:

    $ sudo service suricata stop

# Configure Suricata

Open `/etc/suricata/suricata.yaml`

and set:

```
- file-store:
      enabled: yes       # set to yes to enable
      log-dir: files    # directory to store the files
      force-magic: yes   # force logging magic on all stored files
      force-md5: yes

- files:
            force-magic: yes   # force logging magic on all logged files
            force-md5: yes
```

Edit `/etc/suricata/rules/files.rules` and add the following rule at the end of the file:

`alert http any any -> any any (msg:"FILE store all";filestore; sid:1; rev:1;)`

Do not forget co copy the `suricata.conf.example` to `suricata.conf` in the plugin's directory.