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
> db.verbdictionaries.find({"confidenceFlag":false}).count();
1607
> db.verbdictionaries.find({"confidenceFlag":true}).count();
21
```


