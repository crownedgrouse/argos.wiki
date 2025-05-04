# Records

## Keys and values
Keys are atoms. If key cannot be converted to atom, an error `invalid_atom_key` is raised.

Values are strings by default but can be tuned with `{v, ...}`. If `{kv, ...}` is used, only `v` part will be applied, and `k` part ignored.

## Decoding

```erlang
1> argos:decode_file("priv/ex1.json",[{mode, record}]).
{'22207878',{'34707836',"example glossary",
                        {'6257036',"S",
                                   {'131402670',{'49933946',"SGML","SGML",
                                                            "Standard Generalized Markup Language","SGML",
                                                            "ISO 8879:1986",
                                                            {'111785629',"A meta-markup language, used to create markup languages such as DocBook.",
                                                                         ["GML","XML"]},
                                                            "markup"}}}}}
```