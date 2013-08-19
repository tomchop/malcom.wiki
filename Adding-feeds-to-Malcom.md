* [Intro](https://github.com/tomchop/malcom/wiki/Adding-feeds-to-Malcom#intro)
* [Generic process](https://github.com/tomchop/malcom/wiki/Adding-feeds-to-Malcom#generic-process)
    * [The `feed` class](https://github.com/tomchop/malcom/wiki/Adding-feeds-to-Malcom#the-feed-class)
    * [Writing the `update()` method](https://github.com/tomchop/malcom/wiki/Adding-feeds-to-Malcom#writing-the-update-method)
* [Example: ZeusTrackerBinaries](https://github.com/tomchop/malcom/wiki/Adding-feeds-to-Malcom#example-zeustrackerbinaries)

## Intro

Malcom is an intelligence-driven tool. This does not mean it's smart, it only means that it will do its best to organize and connect different pieces of information so that you (who _are_ smart) can draw actionable intelligence out of unstructured information.

This means that Malcom needs information. Lots of information. Luckily, Malcom has feeds. Feeds are Malcom's information sources; they can be websites, RSS feeds, your HTTP access logs, syslogs, or POP3 email! Malcom started out with a "test feed", designed to import data from [ZeusTracker's binaries feed](https://zeustracker.abuse.ch/monitor.php?urlfeed=binaries). More feeds will be added as Malcom - and its userbase - grow. 

The main purpose of feeds is to make Malcom customizable to suit _your_ needs and munch the information _you_ are interested in.

## Generic process

Feeds [should] follow the following generic process:

1. Initialize from the `Feeds` class
2. Fetch the content of the feed (RSS feed, webpage, system file, you name it)
3. Parse the feed and create elements that Malcom can understand. These elements are specified in `datatypes.element`. For now, the elements available are `Url`, `Hostname`, `Ip`, `As`, and `Evil`.
4. Save these elements to DB
5. Connect these elements as you want (e.g. a `Hostname` to one or more `Ip`, etc.)
6. That's it!

All this is done by writing a class that inherits from `Feed` and saving it in the `feeds` folder. You may create any datatype, and update it any way you want, **as long as it has the following fields: `value`, `type`, and `context`, and the field `type` corresponds to one of the element types defined in `datatypes.element`.**

### The `Feed` class

To build a feed, you have to create a class that inherits the `Feed` class in `feeds.feed`. The `Feed` class has everything Malcom needs to understand how to run a feed and get statistics out of it. For now, **it's up to you to complete that information** according to your feed's needs.

The `Feed` class has the following attributes:

* `last_run` - Last time the feed was run
* `next_run` - The next time the feed will be run
* `running` - Indicates if the feed's running or not. Not really useful right now
* `elements_fetched` - The number of new elements that have been fetched by the feed
* `status` - The feeds status (or error code)
* `analytics` - Malcom's instance of the analytics engine. **You'll need this to add new elements to the database and connect them**.

Most importantly, there's a virtual method called `update` that you will have to implement for the feed to work.

### Writing the `update()` method

When you create a class that inherits from Malcom's `Feed` class, all the attributes mentioned above will be made available to you. You still need to write the `update()` method, which is the core of any feed. Keep in mind that:

* You're responsible for updating the feed's `status` attribute.
* You're responsible for fetching the feed's content and processing it
* The elements you create need to have `value`, `type` and `context` fields. `type` must be one of the datatypes in `datatypes.element`.

Besides that, you're free to do whatever you want: create more attributes, methods, etc.

## Example: ZeusTrackerBinaries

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