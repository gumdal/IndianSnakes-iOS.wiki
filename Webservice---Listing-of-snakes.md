This webservice will fetch list of snakes from the IndianSnakes webserver application. Follow the authentication protocol mentioned [here](https://github.com/gumdal/IndianSnakes-iOS/wiki/Authentication-for-Webservices) for the webservice.

The same webservice URL can be used to pull either XML or JSON format by specifying the format required right in front of the API. Example:

Production Webservice URL: 
* http://www.indiansnakes.org/snakes_of_india/listing.json
* http://www.indiansnakes.org/snakes_of_india/listing.xml

Development Webservice URL:
* http://www.development.indiansnakes.org/snakes_of_india/listing.json
* http://www.development.indiansnakes.org/snakes_of_india/listing.xml

**Detailed Description**: 
A listing webservice response for scrutiny:

```
[
  {
    "listing_detail_link": "96",
    "listing_family": "<a href=\"http://en.wikipedia.org/wiki/Colubridae\">Colubridae</a> (Colubrids)",
    "listing_nid": "96",
    "listing_post_date": "1380987469",
    "listing_title": "Himalayan Trinket",
    "listing_toxicity": "Non Venomous",
    "listing_updated_date": "1381288172"
  },
  {
    "listing_detail_link": "95",
    "listing_family": "<a href=\"http://en.wikipedia.org/wiki/Colubridae\">Colubridae</a> (Colubrids)",
    "listing_nid": "95",
    "listing_post_date": "1380984240",
    "listing_title": "Nagarjun Sagar Racer",
    "listing_toxicity": "Non Venomous",
    "listing_updated_date": "1380984464"
  },
  {
    "listing_detail_link": "94",
    "listing_family": "<a href=\"http://species.wikimedia.org/wiki/Lamprophiidae\">Lamprophiidae</a>",
    "listing_nid": "94",
    "listing_post_date": "1380983075",
    "listing_title": "Stout Sand Snake",
    "listing_toxicity": "Mildly Venomous",
    "listing_updated_date": "1380983477"
  },
  {
    "listing_detail_link": "93",
    "listing_family": "<a href=\"http://en.wikipedia.org/wiki/Natricinae\">Natricidae</a> (European grass snakes, the North American water snakes and garter snakes)",
    "listing_nid": "93",
    "listing_post_date": "1380908965",
    "listing_title": "Bar-necked Keelback",
    "listing_toxicity": [],
    "listing_updated_date": "1380909400"
  },
  {
    "listing_detail_link": "92",
    "listing_family": "<a href=\"http://en.wikipedia.org/wiki/Viperidae\">Viperidae</a> (Vipers, pitvipers, rattlesnakes)",
    "listing_nid": "92",
    "listing_post_date": "1380908014",
    "listing_title": "Himalayan Pit Viper",
    "listing_toxicity": "Venomous",
    "listing_updated_date": "1380908014"
  },
  {
    "listing_detail_link": "91",
    "listing_family": "<a href=\"http://en.wikipedia.org/wiki/Viperidae\">Viperidae</a> (Vipers, pitvipers, rattlesnakes)",
    "listing_nid": "91",
    "listing_post_date": "1380906025",
    "listing_title": "Malabar Pit Viper",
    "listing_toxicity": "Venomous",
    "listing_updated_date": "1380906025"
  },
  {
    "listing_detail_link": "90",
    "listing_family": "<a href=\"http://en.wikipedia.org/wiki/Elapidae\">Elapidae</a> (Cobras, coral snakes, mambas, kraits, sea snakes, sea kraits, Australian elapids)",
    "listing_nid": "90",
    "listing_post_date": "1380874513",
    "listing_title": "Northeastern Hill Krait ",
    "listing_toxicity": "Venomous",
    "listing_updated_date": "1380874572"
  },
  {
    "listing_detail_link": "89",
    "listing_family": "<a href=\"http://en.wikipedia.org/wiki/Viperidae\">Viperidae</a> (Vipers, pitvipers, rattlesnakes)",
    "listing_nid": "89",
    "listing_post_date": "1380872887",
    "listing_title": "Andaman Pitviper ",
    "listing_toxicity": "Venomous",
    "listing_updated_date": "1380872887"
  },
  {
    "listing_detail_link": "88",
    "listing_family": "<a href=\"http://en.wikipedia.org/wiki/Natricinae\">Natricidae</a> (European grass snakes, the North American water snakes and garter snakes)",
    "listing_nid": "88",
    "listing_post_date": "1380870740",
    "listing_title": "Andaman Keelback",
    "listing_toxicity": [],
    "listing_updated_date": "1380870740"
  },
  {
    "listing_detail_link": "87",
    "listing_family": "<a href=\"http://en.wikipedia.org/wiki/Colubridae\">Colubridae</a> (Colubrids)",
    "listing_nid": "87",
    "listing_post_date": "1380869845",
    "listing_title": "Southern Bronzeback Tree Snake",
    "listing_toxicity": "Non Venomous",
    "listing_updated_date": "1380869943"
  },
  {
    "listing_detail_link": "86",
    "listing_family": "<a href=\"http://en.wikipedia.org/wiki/Uropeltidae\">Uropeltidae</a> (Shield-tailed snakes, short-tailed snakes)",
    "listing_nid": "86",
    "listing_post_date": "1380868217",
    "listing_title": "Ashambu Shieldtail, Günther's Earth Snake",
    "listing_toxicity": "Non Venomous",
    "listing_updated_date": "1380868351"
  },
  {
    "listing_detail_link": "85",
    "listing_family": "<a href=\"http://en.wikipedia.org/wiki/Viperidae\">Viperidae</a> (Vipers, pitvipers, rattlesnakes)",
    "listing_nid": "85",
    "listing_post_date": "1380867792",
    "listing_title": "Horseshow Pit Viper",
    "listing_toxicity": "Venomous",
    "listing_updated_date": "1380867792"
  },
  {
    "listing_detail_link": "84",
    "listing_family": "<a href=\"http://en.wikipedia.org/wiki/Elapidae\">Elapidae</a> (Cobras, coral snakes, mambas, kraits, sea snakes, sea kraits, Australian elapids)",
    "listing_nid": "84",
    "listing_post_date": "1380866654",
    "listing_title": "Andaman Krait",
    "listing_toxicity": "Venomous",
    "listing_updated_date": "1380866654"
  },
  {
    "listing_detail_link": "83",
    "listing_family": "<a href=\"http://en.wikipedia.org/wiki/Colubridae\">Colubridae</a> (Colubrids)",
    "listing_nid": "83",
    "listing_post_date": "1380841670",
    "listing_title": "Yellow-Belly Worm-eating Snake",
    "listing_toxicity": [],
    "listing_updated_date": "1380841670"
  },
  {
    "listing_detail_link": "82",
    "listing_family": "Pseudoxenodontidae",
    "listing_nid": "82",
    "listing_post_date": "1380840893",
    "listing_title": "Large-Eyed False Cobra",
    "listing_toxicity": "Mildly Venomous",
    "listing_updated_date": "1380840893"
  }
]
```

We are now fetching only the "Snakes Of India" information from the new webservice. Unlike before, client can now safely assume that all nodes of this listing webservice will contain only "Snakes of India" information. The field names provided are of particular importance and only minimum necessary information is being added in the listing API. Any further addition or changes would be notified to the developers.

Next, to fetch the details of a particular node, this can be accomplished by using **listing_detail_link** field. Basically programmer should make sure that the node listing API and the node detail API ("uri": "http://www.indiansnakes.org/snakes_of_india_detail/snake/10") both will update the same object in client which corresponds to the same node in backend server. Also, make sure to trigger the node detail API only if there is a difference in the "**listing_updated_date**" timestamp when compared to the copy which our local client node is having. Important to know that we can use "**listing_nid**" as primary key. Also make sure that the listing API always reflects the list of nodes we have with the client application. Say, if any node is deleted in the server, the same should be updated in the client by deleting those nodes which are not present with the server copy, and if a new node is added in the server which is not existing in client, create the same and add it to the local list of nodes with client.

Snake detail Webservice:
The snake details webservice should be further used to pull the details of a particular snake in interest using the **listing_nid** as the node ID for the snake user is interested in. Usage of this API is documented here: .