```
get the average time spend on each real "person record" using fast coding.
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
```

