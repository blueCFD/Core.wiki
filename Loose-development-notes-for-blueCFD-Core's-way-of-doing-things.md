This wiki page is a temporary _catch-all_ page where we place the commands we have been using in certain development conditions.

# Finding duplicate entries in the `Make/options` files

```
foam
find src applications -name options | while read line
do
echo $line
grep "\-l.*" $line | sed -e 's= *\\$==g' -e 's= *\(-\)=-=' | sort | uniq -d
echo
done | less
```