* New datasets with RDF data in SF1, SF10 and SF30 can be found at https://github.com/Rucchao/UniBench_new/releases.

* for the UniBench schema in the DAPD 2019 journal paper, the tag table and the product table use the same data of Product.csv, the productId has the one-to-one mapping to the tagid. The hasInterest relation is removed since the queries do not involve it.

* for the data importing, we have released the scripts for ArangoDB and OrientDB based on their importer, since they have evolved several versions, please check if some parameters need to be changed. For example, ArangoDB 3.7 has used arangoimport utility to replace arangoimp, and the authentication needs to be turned off.

* if the benchmark can not find the parameter files (Brands, PersonIds, ProductIds), please download them from the github repo to the directory with path ./UniBench/Unibench/ 

* To run the benchmark in OrientDB, you need to create a custom javascript function named <em>compareList</em> in the Functions panel of OrientDB as follow: 

```
var IDs = new Array();

  for(var i=0;i<array1.length;i++){
      for(var j=0;j<array2.length;j++){
        if( (array1[i].field('asin')==array2[j].field('asin')) && (array1[i].field('cnt')>array2[j].field('cnt')) )
				IDs.push(array1[i]);
     }
  }

return IDs;
```

Importing the data to OrientDB by a single command under the DataImporting_OrientDB folder as follow:  
```
./Orientimport.sh
```