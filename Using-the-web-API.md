Malcom has a web API that can be queried using any web client (`curl`, `wget`, `urllib`, or the python `requests` library).

## Getting your API key

Malcom generates an API key for every user created in the database. The API key can be found in your account settings. Just point your browser to `/account/settings`. This API key has to be included as a header in your requests. The `curl` command for this is:

```
curl <your Malcom host>:8080/api/query?value=malcom.io -H "X-Malcom-API-Key: <copy and paste your API key here>"
```
If you have redirections, you might want to pass the The `-L` flag to `curl` to follow them

## Querying the database: `/api/query`

Malcom's database can be queried freely launching `GET` requests to its web API located at `/api/query/`. Since values may vary from element type to element type, to get an idea of what parameters you can pass, have a look at the `/dataset` view.

Common parameters include:

* `value`: `curl <your Malcom host>:8080/api/query?value=malcom.io`
* `type`: `curl <your Malcom host>:8080/api/query?type=url`
* `tags`: `curl <your Malcom host>:8080/api/query?tags=zeus`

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

## Seeing if an arbitrary element is suspicious: `/api/evil`

You can easily check if Malcom has an element in its database, and if one of it's neighbors is tagged evil. For example, this might come in handy if a new domain is resolving to an IP that was previously associated with a malicious domain.


