## Integrated reference genomes

To see if your reference genome is currently supported, execute the following command: 

```
bap2 support
```

You can specify to use any of these built-in reference genomes with the `--reference-genome` or `-r` flags. 

## Custom reference genomes

If you do not see your specified reference genome among those listed, you can manually specify the four input files required for `bap` processing with these four flags

#### 1) Bedtools genome file
This is a file with two columns: 1) the contig name and 2) the size of the contig. Specify this file using the `-bg` or `--bedtools-genome` flags. Note: this file should be equivalent too what is supplied when running many standard bedtools commands with the `-g` flag. 

#### 2) Blacklist bed file

#### 3) TSS bed file

#### 4) Mitochondrial chromosome (string)

