# Output from running bap2

All output files shown below are in the `/final/` folder. 

## run.implicatedBarcodes.csv.gz

```
barc1,barc2,N_both,N_barc1,N_barc2,jaccard_frag,merged
tgtttagtccgctcacagctt,actcaataccatgcggttagt,15836,26920,32452,0.36374,TRUE
cgattacccaagctaattggt,ccttaggaacgtaacttgtcc,15397,29754,29596,0.35031,TRUE
ctattcggttgatgtcaagac,ctattcgcatacgctcaagac,13254,28616,23048,0.34507,TRUE
tgtttagtccgctcacagctt,cgattacccaagctaattggt,43,26920,29754,0.00076,FALSE
ctattcggttgatgtcaagac,cgattacccaagctaattggt,36,28616,29754,0.00062,FALSE
tgtttagtccgctcacagctt,taacgccaccggctaactctt,32,26920,29784,0.00056,FALSE
```

## run.barcodeTranslate.tsv

```
cgcaatcctcatttttctgca	run_BC1_N02
gagctaaggtcgtatctgaac	run_BC1_N02
actcaataccatgcggttagt	run_BC2_N01
taacgccaccggctaactctt	run_BC3_N01
```


## run.HQbeads.tsv

```
actcaataccatgcggttagt
ctattcggttgatgtcaagac
cgcaatcctcatttttctgca
tgtttagtccgctcacagctt
```

## run.fragments.tsv.gz

```
chr1	713778	713972	run_BC4_N02
chr1	713980	714170	run_BC1_N02
chr1	714125	714217	run_BC4_N02
chr1	762734	762916	run_BC5_N02
chr1	790520	790888	run_BC1_N02
```

## run.bap.bam

Includes index

## run.QCstats.csv

```
DropBarcode,totalNuclearFrags,uniqueNuclearFrags,totalMitoFrags,uniqueMitoFrags,duplicateProportion,librarySize,meanInsertSize,medianInsertSize,tssProportion,FRIP
run_BC1_N02,107739,40070,390,111,0.628,43818,191.9,184,0.322,0
run_BC2_N02,53042,21211,881,272,0.6,23760,153.4,122,0.536,0
runBC3_N02,45179,19202,954,305,0.575,22040,179.1,162,0.4653,0
```

# Additional outputs

Additional files are present in `logs` and `knee` that can be useful for assessing quality control summarizes of the run. 