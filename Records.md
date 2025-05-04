# Records

## Keys and values
Keys are atoms. If key cannot be converted to atom, an error `invalid_atom_key` is raised.

Values are strings by default but can be tuned with `{v, ...}`. If `{kv, ...}` is used, only `v` part will be applied, and `k` part ignored.

## Decoding

By default, unless `records` or `argonauts` option, record names are a hash (see ...).

Argonaut modules for such records are available in Erlang VM but are not dump-able.

```erlang
1> A = argos:decode_file("priv/ex1.json",[{mode, record}]).
{'22207878',{'34707836',"example glossary",
                        {'6257036',"S",
                                   {'131402670',{'49933946',"SGML","SGML",
                                                            "Standard Generalized Markup Language","SGML",
                                                            "ISO 8879:1986",
                                                            {'111785629',"A meta-markup language, used to create markup languages such as DocBook.",
                                                                         ["GML","XML"]},
                                                            "markup"}}}}}
2> '22207878':def().
"-record('22207878', {glossary  = '34707836':new()  :: '34707836':'34707836'()})."
3> '22207878':module_info().
[{module,'22207878'},
 {exports,[{new,0},
           {fields,0},
           {size,0},
           {def,0},
           {glossary,1},
           {glossary,2},
           {module_info,0},
           {module_info,1}]},
 {attributes,[{vsn,[141951163957686635262459506369861876215]},
              {argos,[argonaut]}]},
 {compile,[{version,"8.6"},{options,[debug_info]}]},
 {md5,<<106,202,204,187,38,62,126,198,11,153,86,217,216,
        221,121,247>>}]
4> '22207878':glossary(A).
{'34707836',"example glossary",
            {'6257036',"S",
                       {'131402670',{'49933946',"SGML","SGML",
                                                "Standard Generalized Markup Language","SGML",
                                                "ISO 8879:1986",
                                                {'111785629',"A meta-markup language, used to create markup languages such as DocBook.",
                                                             ["GML","XML"]},
                                                "markup"}}}}
5> '131402670':new().
{'131402670',{'49933946',[],[],[],[],[],
                         {'111785629',[],[]},
                         []}}
6> '49933946':fields().
['ID','SortAs','GlossTerm','Acronym','Abbrev','GlossDef',
 'GlossSee']
7> '49933946':size().
8
```