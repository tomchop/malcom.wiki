#To install Suricata

_sudo add-apt-repository ppa:oisf/suricata-stable_

_sudo apt-get update_

_sudo apt-get install suricata_

To check if Suricata is correctly installed: 

_suricata -v_

You stop Suricata service:

sudo service suricata stop

#Configure Suricata

open /etc/suricata/suricata.yaml

and set:

- file-store:
      enabled: yes       # set to yes to enable
      log-dir: files    # directory to store the files
      force-magic: yes   # force logging magic on all stored files
      force-md5: yes

- files:
            force-magic: yes   # force logging magic on all logged files
            force-md5: yes

and /etc/suricata/rules/files.rules

add this alert:

alert http any any -> any any (msg:"FILE store all";filestore; sid:1; rev:1;)

