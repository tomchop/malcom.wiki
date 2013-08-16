Malcom has, as of today, three main tabs:

## Dataset

This section displays all elements present in the database. Since you'll quickly get lots of elements in the DB, the best way to use this tab is to filter results using the search box (you can use regular expressions)

![dataset-main.png](http://direct.tomchop.me/malcom/dataset-main.png)
This is what the dataset looks like after importing the ZeusTracker feeds.

Clicking on an element name shows the **whole** graph for that element. Elements with lots of connections can be quite heavy to graph. 

![nodes-tomchop.png](http://direct.tomchop.me/malcom/nodes-tomchop.png)
Graph for the host tomchop.me.
![nodes-zeus.png](http://direct.tomchop.me/malcom/nodes-zeus.png)
Graph for a ZeuS-infected webpage.

You can highlight specific elements and their neighbors using the searchbox

![nodes-tomchop-highlight.png](http://direct.tomchop.me/malcom/nodes-tomchop-highlight.png)
Hostname tomchop.me highlighted
![nodes-zeus-highlight.png](http://direct.tomchop.me/malcom/nodes-zeus-highlight.png)
Url highlighted

## Feeds

Feeds allow to gather data or intelligence from external sources to be incorporated into Malcom's engine. As of this writing, only one feed has been created into Malcom, and it gets its data from ZeusTracker. Feeds are pretty straightforward to create. A wiki article on how to create feeds will be posted soon.

![feeds.png](http://direct.tomchop.me/malcom/feeds.png)
Available feeds (only one for now!)

## Sniffer

The sniffer tab allows to sniff traffic and add nodes to Malcom's engine. Added nodes can thus be correlated with the ones already existing in the database. 

![sniffer-sessions.png](http://direct.tomchop.me/malcom/sniffer-sessions.png)
![sniffer-nodes.png](http://direct.tomchop.me/malcom/sniffer-nodes.png)

This especially useful when analyzing malware - you can see at a glance if it's communicating with known-bad hosts or what kind of network topology it's using:

![p2p.png](http://direct.tomchop.me/malcom/p2p.png)
Sample traffic from a computer infected with ZeuS-p2p.

The sniffer tab has a subtab called Flows, which displays all traffic flows (duh), reconstructed from the sniffed traffic. 

![sniffer-dataflow.png](http://direct.tomchop.me/malcom/sniffer-dataflow.png)
Example of how an HTTP request to http://tomchop.me plays out.

Can come in handy when trying to recover malware configuration files, or see what kind of data is being posted / transferred. For now, it only recognizes HTTP requests and responses. More to come soon.

![sniffer-payload-contents-2.png](http://direct.tomchop.me/malcom/sniffer-payload-contents-2.png)
![sniffer-payload-contents.png](http://direct.tomchop.me/malcom/sniffer-payload-contents.png)



