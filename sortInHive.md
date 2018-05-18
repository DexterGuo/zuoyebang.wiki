# Introduce to the effect of order by, sort by, distribute by, cluster by in Hive
http://www.360doc.com/content/15/0624/11/7673502_480315377.shtml
## order by
The order by in Hive is similar to the traditional SQL's, the results of inquiry are sorted globally. Therefore, Only Hive's SQL makes the way that all data is transformed to the same reducer to process for order by, even though there are many mappers or blocks. But for big data it will cost much time to carry out.
Plus: if "hive.mapred.mode=strict", we have to limit the numbers of data, because all data will be processed by the same one reducer and if the volume is huge, the result may be failed.
## sort by

## distribute by

## cluster by



