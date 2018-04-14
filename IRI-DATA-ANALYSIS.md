### average time spend on each "real person" record using fast coding.
```
db.fast_per_entities.group(
   {
     key: {  },
     cond: { person:true },

     reduce: function( curr, result ) {
                 result.total += curr.timespend;
                 result.count+=1;
                 result.average=result.total/result.count
             },
     initial: { total : 0,count:0,average:0 }
    
   }
)
in seconds.
[
	{
		"total" : 11343.235000000004,
		"count" : 367,
		"average" : 30.90799727520437
	}
]
```
### No of records has been touch for fast coding
```
db.fast_per_entities.find({taggingtime:{$ne:null}}).count()
7384
```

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


