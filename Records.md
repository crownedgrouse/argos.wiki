# Records

## Keys and values
Keys are atoms. If key cannot be converted to atom, an error `invalid_atom_key` is raised.

Values are strings by default but can be tuned with `{v, ...}`. If `{kv, ...}` is used, only `v` part will be applied, and `k` part ignored.

## Decoding

### Basic decoding

By default, unless `records` or `argonauts` option, record names are a hash (see ...).

Argonaut modules for such anonymous records are immediately available in Erlang VM after parsing, but are not dump-able.

Those modules export three kinds of functions : 

* Arity 0 functions : 
   * `new` : instantiate a new record with default values from expected types, including any deeply nested records.
   * `fields` : give an atom list of records field names.
   * `size` : size of record.
   * `def` : definition of record as a string. This string is a valid definition in a Erlang code.
   * `schema` : definition in GraphQL syntax of local object (non scalar types used are not described). 

* Arity 1 functions : 
   * For each field of record, an arity 1 function is exported to get content of field by giving a valid record in the context.

* Arity 2 functions : 
   * For each field of record, an arity 2 function is exported to set a value of field by giving a valid record in the context, and a valid value. If type is invalid (including if a record is expected) the function will fail. An update value is returned on success.

**Important**: as `module_info/0` and `module_info/1` are automatically exported by Erlang module, record fields cannot use this reserved word.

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
8> B = '22207878':glossary(A).    % Get content of field 'glossary' in record A
{'34707836',"example glossary",
            {'6257036',"S",
                       {'131402670',{'49933946',"SGML","SGML",
                                                "Standard Generalized Markup Language","SGML",
                                                "ISO 8879:1986",
                                                {'111785629',"A meta-markup language, used to create markup languages such as DocBook.",
                                                             ["GML","XML"]},
                                                "markup"}}}}
9> C = '34707836':title(B, "a new example").  % Update a new title field from B content
{'34707836',"a new example",
            {'6257036',"S",
                       {'131402670',{'49933946',"SGML","SGML",
                                                "Standard Generalized Markup Language","SGML",
                                                "ISO 8879:1986",
                                                {'111785629',"A meta-markup language, used to create markup languages such as DocBook.",
                                                             ["GML","XML"]},
                                                "markup"}}}}
10> '22207878':glossary(A,C).  % update content of A and return a new record
{'22207878',{'34707836',"a new example",
                        {'6257036',"S",
                                   {'131402670',{'49933946',"SGML","SGML",
                                                            "Standard Generalized Markup Language","SGML",
                                                            "ISO 8879:1986",
                                                            {'111785629',"A meta-markup language, used to create markup languages such as DocBook.",
                                                                         ["GML","XML"]},
                                                            "markup"}}}}}

```

### Using record definition helper

Same example than before, but helped by loading a record definition in the shell.

This is achieved by asking `argos` to dump record definitions in a file with option `{to, ...}`.

```erlang
1> A = argos:decode_file("priv/ex1.json",[{mode, record},{to,"/tmp/records.hrl"}]).
{'22207878',
    {'34707836',"example glossary",
        {'6257036',"S",
            {'131402670',
                {'49933946',"SGML","SGML",
                    "Standard Generalized Markup Language","SGML",
                    "ISO 8879:1986",
                    {'111785629',
                        "A meta-markup language, used to create markup languages such as DocBook.",
                        ["GML","XML"]},
                    "markup"}}}}}
2> rr("/tmp/records.hrl").
['111785629','131402670','22207878','34707836','49933946',
 '6257036']
3> A#'22207878'.glossary#'34707836'{title = "a new example" }.
#'34707836'{
    title = "a new example",
    'GlossDiv' =
        #'6257036'{
            title = "S",
            'GlossList' =
                #'131402670'{
                    'GlossEntry' =
                        #'49933946'{
                            'ID' = "SGML",'SortAs' = "SGML",
                            'GlossTerm' = "Standard Generalized Markup Language",
                            'Acronym' = "SGML",'Abbrev' = "ISO 8879:1986",
                            'GlossDef' =
                                #'111785629'{
                                    para =
                                        "A meta-markup language, used to create markup languages such as DocBook.",
                                    'GlossSeeAlso' = ["GML","XML"]},
                            'GlossSee' = "markup"}}}}

```
File generated content definition of all records found from bottom to top.

```shell
$ cat /tmp/records.hrl 
-record('111785629', {para  = []  :: list(), 'GlossSeeAlso'  = []  :: list()}).
-record('49933946', {'ID'  = []  :: list(), 'SortAs'  = []  :: list(), 'GlossTerm'  = []  :: list(), 'Acronym'  = []  :: list(), 'Abbrev'  = []  :: list(), 'GlossDef'  = '111785629':new()  :: '111785629':'111785629'(), 'GlossSee'  = []  :: list()}).
-record('131402670', {'GlossEntry'  = '49933946':new()  :: '49933946':'49933946'()}).
-record('6257036', {title  = []  :: list(), 'GlossList'  = '131402670':new()  :: '131402670':'131402670'()}).
-record('34707836', {title  = []  :: list(), 'GlossDiv'  = '6257036':new()  :: '6257036':'6257036'()}).
-record('22207878', {glossary  = '34707836':new()  :: '34707836':'34707836'()}).
```
*Note : Since OTP26, record definition in shell can use Erlang code syntax, and therefore copy/paste file content works either.*

```shell
1> -record('111785629', {para  = []  :: list(), 'GlossSeeAlso'  = []  :: list()}).
ok
```

### Customizing record definitions

Once a .hrl file written to disk, you can easily use it for your own :

- include it in your own modules' code
- modify it to set your own default values (default are : string = "", integer = 0, float = 0.0 and literal = null)
- give a more human readable name to record instead of hash atoms.

Below we rename records with simpler names.

```erlang
-record('F', {para  = []  :: list(), 'GlossSeeAlso'  = []  :: list()}).
-record('E', {'ID'  = []  :: list(), 'SortAs'  = []  :: list(), 'GlossTerm'  = []  :: list(), 'Acronym'  = []  :: list(), 'Abbrev'  = []  :: list(), 'GlossDef'  = 'F':new()  :: 'F':'F'(), 'GlossSee'  = []  :: list()}).
-record('D', {'GlossEntry'  = 'E':new()  :: 'E':'E'()}).
-record('C', {title  = []  :: list(), 'GlossList'  = 'D':new()  :: 'D':'D'()}).
-record('B', {title  = []  :: list(), 'GlossDiv'  = 'C':new()  :: 'C':'C'()}).
-record('A', {glossary  = 'B':new()  :: 'B':'B'()}).
```

In the Erlang shell, you can cut and paste those record definitions (do not use legacy `rr/1` for now, see this [bug](https://github.com/erlang/otp/issues/9816). 

Then create a module with abstract code ( ` c(mymodule, [debug_info]). ` ) and pass this module name to `argos`.

```erlang
1>-record('F', {para  = []  :: list(), 'GlossSeeAlso'  = []  :: list()}).
ok
16> -record('E', {'ID'  = []  :: list(), 'SortAs'  = []  :: list(), 'GlossTerm'  = []  :: list(), 'Acronym'  = []  :: list(), 'Abbrev'  = []  :: list(), 'GlossDef'  = 'F':new()  :: 'F':'F'(), 'GlossSee'  = []  :: list()}).
ok
2> -record('D', {'GlossEntry'  = 'E':new()  :: 'E':'E'()}).
ok
3> -record('C', {title  = []  :: list(), 'GlossList'  = 'D':new()  :: 'D':'D'()}).
ok
4> -record('B', {title  = []  :: list(), 'GlossDiv'  = 'C':new()  :: 'C':'C'()}).
ok
5> -record('A', {glossary  = 'B':new()  :: 'B':'B'()}).
ok
6> save_module("/tmp/mymodule.erl").
File exists, do you want to overwrite it? (y/N)
y
% *** skipping unused records warning ***

{ok,mymodule}
7> c(mymodule, [debug_info]).
Recompiling /tmp/mymodule.erl

% *** skipping unused records warning ***

{ok,mymodule}
8> Z = argos:decode_file("priv/ex1.json", [{mode, record}, {records, [mymodule]}]).
#'A'{glossary = #'B'{title = "example glossary",
                     'GlossDiv' = #'C'{title = "S",
                                       'GlossList' = #'D'{'GlossEntry' = #'E'{'ID' = "SGML",
                                                                              'SortAs' = "SGML",
                                                                              'GlossTerm' = "Standard Generalized Markup Language",
                                                                              'Acronym' = "SGML",'Abbrev' = "ISO 8879:1986",
                                                                              'GlossDef' = #'F'{para = "A meta-markup language, used to create markup languages such as DocBook.",
                                                                                                'GlossSeeAlso' = ["GML","XML"]},
                                                                              'GlossSee' = "markup"}}}}}
9> Z#'A'.glossary#'B'{title = "a new example"}.
#'B'{title = "a new example",
     'GlossDiv' = #'C'{title = "S",
                       'GlossList' = #'D'{'GlossEntry' = #'E'{'ID' = "SGML",
                                                              'SortAs' = "SGML",
                                                              'GlossTerm' = "Standard Generalized Markup Language",
                                                              'Acronym' = "SGML",'Abbrev' = "ISO 8879:1986",
                                                              'GlossDef' = #'F'{para = "A meta-markup language, used to create markup languages such as DocBook.",
                                                                                'GlossSeeAlso' = ["GML","XML"]},
                                                              'GlossSee' = "markup"}}}}

```