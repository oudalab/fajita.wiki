### average time spend on each "real person" record using fast coding.
```
db.fast_per_entities.group(
...    {
...      key: {  },
...      cond: { person:true, timespend:{"$gt":0} },
... 
...      reduce: function( curr, result ) {
...                  result.total += curr.timespend;
...                  result.count+=1;
...                  result.average=result.total/result.count
...              },
...      initial: { total : 0,count:0,average:0 }
...     
...    }
... )
[
	{
		"total" : 11343.235000000004,
		"count" : 204,
		"average" : 55.60409313725492
	}
]
```
### No of records has been touch for fast coding
```
db.fast_per_entities.find({taggingtime:{$ne:null}}).count()
7384
```

```
### total time spend for wiki coding
```
> db.wikientity.group(
...    {
...      key: {  },
...      cond: { },
... 
...      reduce: function( curr, result ) {
...                  result.total += curr.timespend;
...                  result.count+=1;
...                  result.average=result.total/result.count
...              },
...      initial: { total : 0,count:0,average:0 }
...     
...    }
... )
[
	{
		"total" : 926289.6780000007,
		"count" : 2459,
		"average" : 376.6936470109803
	}
]

and the time spend group by each person on wiki data coding.
> db.wikientity.group(
...    {
...      key: {userid:1  },
...      cond: { },
... 
...      reduce: function( curr, result ) {
...                  result.total += curr.timespend;
...                  result.count+=1;
...                  result.average=result.total/result.count
...              },
...      initial: { total : 0,count:0,average:0 }
...     
...    }
... )
[
	{
		"userid" : "5a6665e492c743460a90fda8",
		"total" : 39687.682000000015,
		"count" : 351,
		"average" : 113.07031908831914
	},
	{
		"userid" : "5881fa7b20daf4a136e88a43",
		"total" : 665749.326,
		"count" : 1156,
		"average" : 575.9077214532872
	},
	{
		"userid" : "5a67e18bba25a2f409ef6dec",
		"total" : 46689.282999999974,
		"count" : 236,
		"average" : 197.83594491525412
	},
	{
		"userid" : "58075bfa341fa14d41ea397c",
		"total" : 144888.63900000005,
		"count" : 602,
		"average" : 240.67880232558147
	},
	{
		"userid" : null,
		"total" : 22255.83499999999,
		"count" : 80,
		"average" : 278.19793749999985
	},
	{
		"userid" : "5a938c5f05e4a4c00c45f802",
		"total" : 6600.726999999999,
		"count" : 30,
		"average" : 220.02423333333329
	},
	{
		"userid" : "",
		"total" : 418.186,
		"count" : 4,
		"average" : 104.5465
	}
]


### confident and unconfident verbs: (false means it is confident)
```
for verbs we did not track the editBy user, so we can not see how many recordshas been updated. :(
> db.verbdictionaries.find({"confidenceFlag":false}).count();
1607
> db.verbdictionaries.find({"confidenceFlag":true}).count();
21
```
### noun actors analysis 
```
437 records has been retagged or fixed by somebody else (it used to be unconfident)
> db.sourcedictionaries.find( { editByName: { $exists: true } } ).count()
437

20095 records has been tagged for normal,fast and wiki interface all together.
> db.sourcedictionaries.find({}).count()
20095

among all the records tagged we have 20018 records being confident tagging
> db.sourcedictionaries.find({"confidenceFlag":false}).count()
20018

we have 77 records that need some admin user or peer coders to fix.
> db.sourcedictionaries.find({"confidenceFlag":true}).count()
77

wiki coding achievement: 4592/20095
> db.sourcedictionaries.aggregate( [
... { $match : {"userName":/wikicoding/} },
... { $group : { _id : null,count:{$sum:1}} } ] )
{ "_id" : null, "count" : 4592 }

fast coding achievement: 207/20095 records is from fast coding.
 db.sourcedictionaries.group(
...    {
...      key: {  },
...      cond: { userName:/fastcoding/ },
... 
...      reduce: function( curr, result ) {
...                  result.count+=1;
...              },
...      initial: { count:0}
...     
...    }
... )
[ { "count" : 207 } ]

from englishDictionary translation 5696/20095
> db.sourcedictionaries.group(
...    {
...      key: {  },
...      cond: { userName:/existEnglishDictionary/ },
... 
...      reduce: function( curr, result ) {
...                  result.count+=1;
...              },
...      initial: { count:0}
...     
...    }
... )
[ { "count" : 5696 } ]

from the normal interface, it is 20095-5696-207-4592=
9600/20095 are from the normal interface.
```

### Note1: 
We have 2459 wiki entities coded and each wiki entity may contain several roles, and each role count as a source dictionary record, and 2459 wiki entity corresponding to 4592 roles (source actors), on average 
each entity has 4592/2559=1.86 roles

### Note2: 
The average time spend calculate above: 376 seconds is the time taken for each entity and for each role,
that will be like 376/1.86=202 seconds taken.

### Note3: 
The average time spent we calculated on fast coding is 55.60 seconds, that is for each role.






