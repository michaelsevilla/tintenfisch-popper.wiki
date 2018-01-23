Start the container:

```
docker run --rm -it \
  -v `pwd`:/root \
  -w /root \
  --entrypoint=root \
  rootproject/root-ubuntu16 \
  -b /root/2AC36403-8E7E-E711-A599-02163E01366D.root
```

Print some metadata:

```
.ls
MetaData->Print()
```

Run some programs:
```
.x root/src/dump_tree_structure.cpp("./2AC36403-8E7E-E711-A599-02163E01366D.root", "Events")
```
