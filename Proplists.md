# Proplists

## Keys and values
Keys are atoms. If key cannot be converted to atom, an error `invalid_atom_key` is raised.

Values are strings by default but can be tuned with `{binary, ...}`. If `kv` is used, only `v` part will be evaluated, and `k` part ignored.

## Decoding

JSON decoding to Erlang proplists need the option `{mode, proplist}`, `{mode, proplists}` or `{mode, p}` .

```erlang
1> argos:decode_file("priv/ex1.json",[{mode, proplist}]).
[{glossary,[{title,"example glossary"},
            {'GlossDiv',[{title,"S"},
                         {'GlossList',[{'GlossEntry',[{'ID',"SGML"},
                                                      {'SortAs',"SGML"},
                                                      {'GlossTerm',"Standard Generalized Markup Language"},
                                                      {'Acronym',"SGML"},
                                                      {'Abbrev',"ISO 8879:1986"},
                                                      {'GlossDef',[{para,"A meta-markup language, used to create markup languages such as DocBook."},
                                                                   {'GlossSeeAlso',["GML","XML"]}]},
                                                      {'GlossSee',"markup"}]}]}]}]}]
```
