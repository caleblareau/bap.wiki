# Bap versus Bap2

In terms of user experience, very little is different. Both modules perform the same essential steps to nominate abundant barcodes, identify barcode multiplets, and then merge corresponding barcodes. The majority of the differences are in internal data structures. These updates enable bap2 to be 1) significantly faster 2) handle 10X scATAC data as input and 3) automatically produce fragment files for resulting datasets. 

Unless you have a very specific use case of needing to reproduce results from [this paper](https://www.ncbi.nlm.nih.gov/pubmed/31235917), use bap2. 