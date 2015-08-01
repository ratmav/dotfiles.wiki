### Pretty Print XML

>```bash
:%!xmllint --format %
```

### Clear Out Zombie Swap Files

>```bash
$ cd directory/you/were/working/in
$ find ./ -type f -name "\.*sw[klmnop]" -delete
```
>>**NOTE**: Do _not_ do this while Vim is running. That's a good way to crash Vim and/or corrupt your files!