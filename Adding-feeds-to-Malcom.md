* [Intro](https://github.com/tomchop/malcom/wiki/Adding-feeds-to-Malcom#intro)
* [Generic process](https://github.com/tomchop/malcom/wiki/Adding-feeds-to-Malcom#generic-process)
    * [The `feed` class](https://github.com/tomchop/malcom/wiki/Adding-feeds-to-Malcom#the-feed-class)
    * [Writing the `update()` method](https://github.com/tomchop/malcom/wiki/Adding-feeds-to-Malcom#writing-the-update-method)
    * [Writing the `analyze()` method](https://github.com/tomchop/malcom/wiki/Adding-feeds-to-Malcom#writing-the-analyze-method)
* [Example: ZeusTrackerBinaries](https://github.com/tomchop/malcom/wiki/Adding-feeds-to-Malcom#example-zeustrackerbinaries)

## Intro

Malcom is an intelligence-driven tool. This does not mean it's smart, it only means that it will do its best to organize and connect different pieces of information so that you (who _are_ smart) can draw actionable intelligence out of unstructured information.

This means that Malcom needs information. Lots of information. Luckily, Malcom has feeds. Feeds are Malcom's information sources; they can be websites, RSS feeds, your HTTP access logs, syslogs, or POP3 email! Malcom started out with a "test feed", designed to import data from [ZeusTracker's binaries feed](https://zeustracker.abuse.ch/monitor.php?urlfeed=binaries). More feeds will be added as Malcom - and its userbase - grow. 

The main purpose of feeds is to make Malcom customizable to suit _your_ needs and munch the information _you_ are interested in.

## Generic workflow

Feeds [should] follow the following generic process:

1. Inherit from the `Feeds` class
2. Fetch the content of the feed (RSS feed, webpage, system file, you name it). This is done with the `update` function.
3. Parse the data entry and create elements that Malcom can understand. These elements are specified in `Malcom.datatypes.element`. For now, the elements available are `Url`, `Hostname`, `Ip`, `As`, and `Evil`.
4. Save these elements to DB and connect them

All you need for this is to write three methods:
* `__init__` - This will initialize your class and set some mandatory attributes;
* `update` - This will fetch data from a URL, a file, etc. and loop through every data entry, feeding it to the `analyze` method;
* `analyze` - This will take the data entry from the update method and parse it. Here is where you create your elements, store them in the database, and link them together.



All this is done by writing a class that inherits from `Feed` and saving it in the `feeds` folder. You may create any datatype, and update it any way you want. For an element to be valid in Malcom's schema, it must have the following fields:

* `value`: This a unique representation of the element you decide to add.
* `type`: This is the type of the element (e.g. an `Ip` element has a `type` set to `'ip'`). This is set automatically when you create new elements using their classes (e.g. `IP(ip='127.0.0.1')`)

### Writing the `__init__` method

To build a feed, you have to create a class that inherits the `Feed` class in `feeds.feed`. The `Feed` class has all the attribuets Malcom needs to understand how to run a feed and get statistics out of it.

You should override the following attributes in Feeds you create. This should be done in the `__init__` function of your feed.

* `name` - The name of your feed. Setting this to the class name is recommended.
* `source` - The source, as in URL or filename of your feed
* `description` - The source's description. This should have as much detail as possible, as it will later allow you to know where a given element is coming from.

Most importantly, there's a virtual method called `update` that you will have to implement for the feed to work.

### Writing the `update()` method

The update method is used to fetch data from a resource (it can be an URL, a file on your disk, a web service, whatever). The input format doesn't really matter, as long as you respect this one condition: you have to pass each data entry (a data entry can be an XML node, a JSON element, a CSV line, etc.) to the `analyze` function.

#### Helper functions

The `Feed` class has two helper functions: `update_xml` and `update_lines`. Both functions take the `source` attribute as a source for their data, and will call `analyze` automatically on each data entry.

* `update_xml(parent_node, list_of_child_nodes)` - This will try to parse the source as an XML tree. It will look for the `parent_node` node and build a dictionary with entries corresponding to the `list_of_child_nodes` list.
* `update_lines()` - This will parse the source as a one-data-entry-per-line source, and feed each line to the `analyze` function automatically.

Using these helper functions is not mandatory, you can always use `urllib2` or `requests` to achieve the same effect - as long as you pass every data entry to the `analyze` function individually.

### Writing the `analyze` method

The `analyze` method is where the data entry is translated to objects to be inserted in the Malcom database.

The `analyze` method expects **a single data entry** as an input. From this data entry, it should be able to extract one or more elements to be added to the database. This part is really sensitive since it is here that you qualify information, effectively going from raw data, to information, to actionable intel.

## How to keep a consistent database

The following guidelines are how feeds in the Malcom trunk are created, and it is how you should be creating them too to keep a consistent database. As a rule of thumb, elements should be created devoid of all malicious context, and linked to `Evil` objects to represent the maliciousness. This turns out to be very flexible when qualifying network artifacts: you can add, remove, modify maliciousness, and pivot on the maliciousness itself to jump across two otherwise unrelated elements.

Basically, you should extract from every data entry at least two elements:

* An `Evil` element; this will represent the "badness" of your feed. **This will hold the malicious context** for the second element
* Another element (can be `Ip`, `Url`, `Hostname`, or any other element type in `Malcom.model.datatypes`) that will be linked to the aforementioned `Evil` element. This element should be **devoid of any malicious context** (since the info is all in the `Evil` element)

As an example, if you have a data feed listing a C&C and a malware family on each line, such as this:

`this-should-be-suspended.no-ip.org;Citadel-C&C`

You should create two elements: a `Hostname` element representing `this-should-be-suspended.no-ip.org`, and an `Evil` element representing `Citadel-C&C`.

Both elements should be saved and then connected in the DB. We're gonna see how to do that in a minute.

### How to insert elements into the DB

The feeds class has a few methods that will help you through all this:

`Feed.commit_to_db(element, evil, attributes="")` - This is the method that you'll end-up using most of the time. It takes an regular element (`Hostname`, `Ip`, `Url`, etc.) and an `Evil` element. It saves them to the DB and then connects them together. The link attributes are specified in the `attributes` parameter.

To continue with our previous example, extracting, saving, and connecting a data entry is as simple as:

```python
print line # "this-should-be-suspended.no-ip.org;Citadel-C&C"
hostname, evil = line.split(';')
hostname_elt = Hostname(hostname=hostname)
evil_elt = Evil(value=evil)
self.commit_to_db(hostname_elt, evil_elt, attributes='C&C')
```

## Concrete example: ZeusTrackerBinaries

It's best to learn by example. Let's take a look at how the ZeusTrackerBinaries feed is built.

```python
class ZeusTrackerBinaries(Feed):

	def __init__(self, name):
		super(ZeusTrackerBinaries, self).__init__(name)
```
The class is initialized by calling its `super` constructor method. Easy enough, right?

This is the `update` method, the one that the `Feed` class expects you to implement:

```python
def update(self):
	try:
		feed = urllib2.urlopen("https://zeustracker.abuse.ch/monitor.php?urlfeed=binaries")
		self.status = "OK"
	except Exception, e:
		self.status = "ERROR: " + str(e)
		return False
	
	children = ["title", "link", "description", "guid"]
	main_node = "item"
	

	tree = etree.parse(feed)
	for item in tree.findall("//%s"%main_node):
		dict = {}
		for field in children:
			dict[field] = item.findtext(field)

		self.analyze(dict)

	return True
```

1. First thing we do is to fetch the data. In this case, we're opening the URL https://zeustracker.abuse.ch/monitor.php?urlfeed=binaries. 
2. Since we're getting XML back, we're parsing it using `lxml`'s `etree`, a python library for parsing XML trees. In this case, we want to focus on `item` nodes and their children `title`, `link`, `description`, and `guid`. 
3. We save this into a dictionary for easier reference. 
4. For each `dict` variable thus created, we call the `analyze(dict)` method of our `ZeusTrackerBinaries` class.

Let's take a look at the `analyze` method:

```python
def analyze(self, dict):
		
	# We create an Evil object. Evil objects are what Malcom uses
	# to store anything it considers evil. Malware, spam sources, etc.
	# Remember that you can create your own datatypes, if need be.

	evil = Evil()

	# We start populating the Evil() object's attributes with
	# information from the dict we parsed earlier

	evil['feed'] = "ZeusTrackerBinaries"
	evil['url'] = toolbox.find_urls(dict['description'])[0]
	
	# description
	evil['description'] = dict['link'] + " " + dict['description'] 

	# status
	if dict['description'].find("offline") != -1:
		evil['status'] = "offline"
	else:
		evil['status'] = "online"

	# md5 
	md5 = re.search("MD5 hash: (?P<md5>[0-9a-f]{32,32})",dict['description'])
	if md5 != None:
		evil['md5'] = md5.group('md5')
	else:
		evil['md5'] = "No MD5"
	
	# linkback
	evil['source'] = dict['guid']

	# type
	evil['type'] = 'evil'

	# context
	evil['context'] += ['zeus', 'malware', 'ZeusTrackerBinaries']

	# date_retreived
	evil['date_retreived'] = datetime.datetime.utcnow()

	# This is important. Values have to be unique, since it's this way that
	# Malcom will identify them in the database.
	# This is probably not the best way, but it will do for now.

	evil['value'] = "ZeuS bot"
	if md5:
		evil['value'] += " (MD5: %s)" % evil['md5']
	else:
		evil['value'] += " (URL: %s)" % evil['url']

	# Save elements to DB. The status field will contain information on 
	# whether this element already existed in the DB.

	evil, status = self.analytics.save_element(evil, with_status=True)
	if status['updatedExisting'] == False:
		self.elements_fetched += 1

	# Create an URL element
	url = Url(evil['url'], ['evil', 'ZeusTrackerBinaries'])

	# Save it to the DB.
	url, status = self.analytics.save_element(url, with_status=True)
	if status['updatedExisting'] == False:
		self.elements_fetched += 1

	# Connect the URL element to the Evil element
	self.analytics.data.connect(url, evil, ['hosting'])
```

The important part is at the end, where the `Evil` and `Url` elements are commited to the DB, and connected together. If the URL was already in base, it will still keep its old connections!

### Shortcuts

In the previous example, we commited the element to the DB manually. This provides good flexibility when several elements need to be added or complex connections need to be made. In the great majority of cases, you'll be dealing with feeds which produce two elements: An `Evil` element associated with an `URL`, `IP`, or `Hostname` element. If that's the case, then you can just have the `analytics` function return an `(elt, evil)` tuple.