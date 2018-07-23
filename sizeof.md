## sizeof( obj )

オブジェクトの容量を返します。

```coffee
_.sizeof(1999)# '8 B'
```

```coffee
obj = [0..10000].map (i) -> {name: "testName#{i}",value: i}
_.sizeof(obj)# '576 kB'
```