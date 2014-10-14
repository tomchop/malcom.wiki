Malcom has a web API that can be queried using any web client (`curl`, `wget`, `urllib`, or the python `requests` library).

## Getting your API key

Malcom generates an API key for every user created in the database. The API key can be found in your account settings. Just point your browser to `/account/settings`. This API key has to be included as a header in your requests. The `curl` command for this is:

```bash
curl <your Malcom host>:8080/api/query/?value=malcom.io -H "X-Malcom-API-Key: <copy and paste your API key here>"
```
If you have redirections, you might want to pass the The `-L` flag to `curl` to follow them

## Querying the database

Malcom opens some functions that allow for free database query.

### Standard query: `/api/query/`

Malcom's database can be queried freely launching `GET` requests to its web API located at `/api/query/`. Since values may vary from element type to element type, to get an idea of what parameters you can pass, have a look at the `/dataset` view.

Common parameters include:

* `value`: `curl <your Malcom host>:8080/api/query/?value=malcom.io`
* `type`: `curl <your Malcom host>:8080/api/query/?type=url`
* `tags`: `curl <your Malcom host>:8080/api/query/?tags=zeus`

The response is a JSON blob, similar to this:

```json
{
  "total_results": 206,
  "fields": [
    ["value", "Value"],
    ["type", "Type"],
    ["tags", "Tags"],
    ["date_updated", "Updated"],
    ["date_created", "Created"],
    ["last_analysis", "Analyzed"]
  ],
  "elements": [
    {
      "status": "offline",
      "feed": "ZeusTrackerBinaries",
      "_id": {
        "$oid": "53c2a8464374d3276a117247"
      },
      "last_analysis": {
        "$date": 1405266075202
      },
      "description": "URL: http://ictradinggroupltd.com/image1/bot.exe, status: offline, MD5 hash: ",
      "tags": [
        "malware",
        "zeus",
        "evil",
        "exe"
      ],
      "link_value": "/nodes/value/ZeuS%20bot%20%28URL:%20http://ictradinggroupltd.com/image1/bot.exe%29",
      "next_analysis": null,
      "value": "ZeuS bot (URL: http://ictradinggroupltd.com/image1/bot.exe)",
      "date_created": {
        "$date": 1405265990146
      },
      "refresh_period": null,
      "guid": "https://zeustracker.abuse.ch/monitor.php?host=ictradinggroupltd.com&id=e245b3ea17f905eeb52bc98beda0ae04",
      "type": "evil",
      "link_type": "/nodes/type/evil",
      "md5": "No MD5"
    },
    ],
  "chrono_query": "0:00:00.011354",
  "chrono_count": "0:00:00.001896"
}
```

* `total_results`: The number of results returned by the query. This is currently limited to 500.
* `fields`: The fields (and matching field label) corresponding to the type of the first element returned by the query
* `elements`: An array of elements returned by the query. These can be of different types, and usually have different fields.
* `chrono_query` and `chrono_count`: The time it took to run the query and to count results.

If nothing is found, the following is returned:

```json
{
  "elements": [],
  "total_results": 0,
  "fields": [
    ["value", "Value"],
    ["type", "Type"],
    ["tags", "Tags"]
  ],
  "chrono_query": "0:00:00.450309",
  "chrono_count": "0:00:00.001948",
  "per_page": 50,
  "page": 0
}
```

### Requesting a node's neighbors: `/api/neighbors/`

This takes all nodes matching an input query and returns all immediate neighbors for such nodes, and corresponding links.

For example, a GET request to `malcom:8080/api/neighbors/?value=bevrifuli.geohats.com` will yield:

```json
{
  "nodes": [
    {
      "last_analysis": {
        "$date": 1405338044878
      },
      "next_analysis": {
        "$date": 1405359644878
      },
      "tags": [],
      "fields": [
        [ "value", "Value"],
        [ "type", "Type"],
        [ "tags", "Tags"],
        [ "date_updated", "Updated"],
        [ "date_created", "Created"],
        [ "last_analysis", "Analyzed"]
      ],
      "value": "bevrifuli.geohats.com",
      "date_created": {
        "$date": 1405316440420
      },
      "refresh_period": 21600,
      "_id": {
        "$oid": "53c36d584374d35c84e57e4e"
      },
      "type": "hostname",
      "whois": "Whois resolution failed"
    },
    {...},
  ],
  "edges": [
    {
      "attribs": "host",
      "src": {
        "$oid": "53c36d5a4374d320aae58118"
      },
      "dst": {
        "$oid": "53c36d584374d35c84e57e4e"
      },
      "first_seen": {
        "$date": 1405316442882
      },
      "_id": {
        "$oid": "53c36d5a4374d35c9ee57e4e"
      },
      "last_seen": {
        "$date": 1405316442882
      }
    },
    {...},
  ]
}
```

The `node` array and its elements have the same format as before. `edges` is an array of elements which contain the source (`src`) element's `_id` (`src`), the destination (`dst`) element's `_id`, and dates where this specific link was first seen and last seen. All `src` and `dst` values in the `edges` array match an `_id` in the `nodes` array.

If nothing is found, an empty response is returned: 

```json
{
  "nodes": [],
  "edges": []
}
```

### Recursively finding evil: `/api/evil/`

This takes all nodes matching an input query (in the same format than the `/api/query/` API) and will hop from neighbor to neighbor checking if it finds elements that have been tagged `evil`. When successful, it will return the whole chain. For example, this might come in handy if a sample is contacting a domain that was previously seen hosting malware.

The `/api/evil/` API takes a `depth` parameter (defaults and max to 2), which is the recursion level that the function will use to hop from node to node until it finds an element tagged 'evil'. If the recursion limit is reached and Malcom didn't find anything, it will return an empty result for this element.

For example, a GET request to `malcom:8080/api/evil/?value=bevrifuli.geohats.com` will yield the following JSON blob:

```json
{
  "nodes": [
    {...},
  ],
  "edges": [
    {
      "attribs": "host",
      "src": {
        "$oid": "53c36d5a4374d320aae58118"
      },
      "dst": {
        "$oid": "53c36d584374d35c84e57e4e"
      },
      "first_seen": {
        "$date": 1405316442882
      },
      "_id": {
        "$oid": "53c36d5a4374d35c9ee57e4e"
      },
      "last_seen": {
        "$date": 1405316442882
      }
    },
    {...},
  ]
}
```

The `node` array and its elements have the same format as before. `edges` is an array of elements which contain the source (`src`) element's `_id` (`src`), the destination (`dst`) element's `_id`, and dates where this specific link was first seen and last seen. All `src` and `dst` values in the `edges` array match an `_id` in the `nodes` array.

If nothing of interest is found for the given node, empty arrays are returned:

```json
{
  "nodes": [],
  "edges": []
}
```

## Sniffer sessions API

Malcom opens some function that allow for querying sniffer sessions.

### Get a session list: `/sniffer/sessionlist/`

This will return a list of sniffer sessions. By default, all public sniffer sessions are returned. You can use the following parameters to tune your request.

* `user`: Setting this parameter will have your own (private or not) sniffer sessions included in the response.
* `private`: Setting this parameter will limit results to only session opened by you (public or not)
* `page`: Responses are limited to 50 results. Increase this parameter to get the following 50 results.

The response to `curl -H "X-Malcom-API-Key: xxxxxxxxxx-xxxxxxxxxx-xxxxxxxxxx-xxxxxxxxxx" malcom:8080/api/sniffer/sessionlist/` looks like this:

```json
{
  "session_list": [
    {
      "status": "Stopped",
      "name": "Test session 1",
      "packets": 34,
      "public": true,
      "edges": 13,
      "date_created": {
        "$date": 1405277750208
      },
      "nodes": 11,
      "id": "53c2d6361d41c85936853e70"
    },
    {
      "status": "Stopped",
      "name": "Test session 2",
      "packets": 44,
      "public": true,
      "edges": 5,
      "date_created": {
        "$date": 1405277662323
      },
      "nodes": 11,
      "id": "53c2d5de1d41c858f74944af"
    },
  ]
}
```

### Obtain PCAP for session: `/sniffer/<session_id>/pcap`

This will return the full, raw PCAP associated with a session. Use the `id` parameter from the `sessionlist` call. 

```bash
curl -H "X-Malcom-API-Key: xxxxxxxxxx-xxxxxxxxxx-xxxxxxxxxx-xxxxxxxxxx" malcom:8080/api/sniffer/53c2cfd31d41c857b73536bb/pcap > test_session.pcap
```
