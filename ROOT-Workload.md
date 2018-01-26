When the "NTupleMaker" application runs, it produces a `cmsRuns.out` file. This file is a trace of all ROOT library calls, including the type of operation, offset and length of reads, and accesses to memory. Replaying the read requests in this file gives an accurate representation of how the application accesses the ROOT file. 

Unfortunately, if we convert a ROOT file to a tree of branches managed as files in a file system namespace, we also need the branch names. For example, to get the basket associated with branch "branch0/branch1/branch2" we will need the full path name to read the basket. So, first we read the ROOT file and extract baskets:

```
rootUtils.extractBaskets();
```

Next, we extract the reads and their offsets:

```
vector<vector <MyBasket>> readVectors;
rootUtils.getReadVectors(readVectors);
```

Finally, we connect the two:

```
vector <vector<MyBasket>> transReadVectors;
rootUtils.translateOffsetsToBaskets(allBaskets, readVectors, transReadVectors );
```

This is all done in:

```
# get translated baskets
.x root/src/translate_offsets_to_baskets.cpp("./2AC36403-8E7E-E711-A599-02163E01366D.root", "", "full-path", "./cmsdump.outerr")

# filter
grep  -v "READ" translated_baskets.txt > branchListFile.txt
sed -i '1,2d' branchListFile.txt
```

### Setup 1: Read from ROOT File

Read the branches with:

```
.x root/src/read_baskets_from_ROOT.cpp ("branchListFile.txt")
```

### Setup 3: Read from na

Read the ROOT file and generate the namespace:

```
.x root/src/write_baskets_to_file.cpp("./2AC36403-8E7E-E711-A599-02163E01366D.root")
.x root/src/read_baskets_from_file.cpp ("branchListFile.txt")
```
