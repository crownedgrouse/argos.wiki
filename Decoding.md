# Decoding

## Exported functions

* `argos:decode/1` 
```erlang
argos:decode(binary() | list() | atom()) 
   -> term() | no_return()
```
* `argos:decode/2`
```erlang
argos:decode(binary() | list() | atom(), Options) 
   -> term() | no_return() | {ok, Term} | {error, Reason} | {error, Reason, Stack}
```
* `argos:decode_file/1` : Same than `decode/1`.
* `argos:decode_file/2` : Same than `decode/2`.

 POSIX error code returned on file access error.

## Options
Arity 2 functions accept a property list of `{key, Value}` tuples.

**Key**          | **Value type**| **Value**                                        | **Comment**
-----------------|---------------|--------------------------------------------------|---------------------------------
`argonauts`      | See `records` | See `records`                                    | Same than `records` but (dumpable) argonaut modules will be created
`kv`             | `atom()`      | `atom`, `string`, `binary`                       | How keys and values must be converted. Shortcut for `k`and `v` separated but identical declaration.
`k`              |  `atom()`      | `atom`, `string`, `binary`                      | How keys must be converted (See default depending mode)
`v`              |  `atom()`      | `atom`, `string`, `binary`                      | How values must be converted (if not an object). Apply to array content too. (See default depending mode)
`mode`           | `atom()`      | `otp`, `struct`, `proplist`, `map`, `record`, `graphql`    | Output mode. `otp` by default.
`records`        | `[{atom(), [atom(), ...]},...]`  | `[{RecName, RecFields}, ...]` | (List of) Record definitions               
`records`        | `[atom(), ...]` | Module name(s) where record(s) declared        | Extract record info from (list of) module (slower)
`return`         | `atom()`      | `tuple`                                          | Return mode.
`to`             | `list()`      | Path to non existing or empty file               | Export Record definitions to file.
`binary`         | `atom()`      | `k`, `v`, `kv`                                   | Return respectively keys, values or both as binary, except mode `otp` or other contraints (see documentation)

When using `records`, argonaut modules are not created when a match is found between declaration and data, but only a record in ouput. 

When using `argonauts` instead, the argonaut modules helpers will be created and can be dumped on disk also.

*Note : Mode `map` with `{binary, kv}` is equivalent, but less efficient, to mode `otp` which should be preferred.*

## Data Input

`argos:decode/x` functions can accept binary, string and even atom data to decode. 

Tip : it is worth noting that using atom in Erlang shell is easier than using string or binary for character escaping . For your mental health, use atoms in the shell for short JSON statements ! 

Note : As OTP `json` library require binary, atom or list will be converted first before anything done. If speed is your main requirement, use binaries to avoid overhead required for conversion.

```erlang
1> argos:decode('["a","b\\""]').              % Atom (but limited to 255 characters !)
[<<"a">>,<<"b\"">>]
2> argos:decode(<<"[\"a\",\"b\\\"\"]">>).     % Binary
[<<"a">>,<<"b\"">>]
3> argos:decode("[\"a\",\"b\\\"\"]").         % String
[<<"a">>,<<"b\"">>]
```

## Return value
### `decode` functions
By default, returns Erlang term on success, or throw `Reason` exception on error (either atom or tuple).

Using option `{return, tuple}` let return : 

- `{ok, Term, Map}` on success
   - `Term` is the decoded JSON term
   - `Map` is a map with key atoms
      - `leftover` containing any unparsed data remaining as binary
      - `duration` containing duration in milliseconds
- `{error, Atom, Map}` on error
   - `Atom` is an error atom ([POSIX error](https://www.erlang.org/doc/apps/kernel/file.html#module-posix-error-codes), or [json library error](https://www.erlang.org/doc/apps/stdlib/json.html#decode/3-errors))
   - `Map` is a map with key atoms
      - `stack` containing stack context
      - Optionally `errmsg` containing a more precise error message (string)
      - Optionally `bytes` containing invalid bytes for `invalid_byte` or `invalid_sequence` error atom


```erlang
% Success
1> argos:decode('{"ab": "cd"}').    
#{<<"ab">> => <<"cd">>}
2> argos:decode('{"ab": "cd"}', [{return, tuple}]).
{ok,#{<<"ab">> => <<"cd">>},
    #{duration => 0.013,leftover => <<>>}}
% TODO
3> argos:decode('{"ab": "cd"}', [{return, tuple}, {mode, map}, {binary, k}]).
{ok,#{<<"ab">> => "cd"},
    #{duration => 0.023,leftover => <<>>}}
4> argos:decode('{"ab": "cd"}', [{return, tuple}, {mode, map}, {binary, v}]).
{ok,#{"ab" => <<"cd">>},
    #{duration => 0.019,leftover => <<>>}}
5> argos:decode('{"ab": "cd"}', [{return, tuple}, {mode, map}, {binary, kv}]).
{ok,#{<<"ab">> => <<"cd">>},
    #{duration => 0.017,leftover => <<>>}}
6> argos:decode('{"ab": "cd"} blah', [{return, tuple}]).
ok,#{<<"ab">> => <<"cd">>},
    #{duration => 0.014,leftover => <<" blah">>}}

```
### Errors 

Error code returned are `json`,`argos` or POSIX errors (always an atom, with optional or possibly extra info in map). (See error reference table).

```erlang
1> json:decode(<<"{\"ab\": \"cd\"">>).
** exception error: unexpected_end
     in function  json:decode/1 (json.erl, line 888)
2> argos:decode('{"ab": "cd"', [{return, tuple}]).
{error,unexpected_end,
       #{stack => [ ... ]}}
```
### `decode_file` functions

Same than `decode` functions, but POSIX atom error returned instead `{Line, Reason}` on IO errors.

```erlang
1> argos:decode_file("/tmp/notfound").         
** exception throw: enoent
     in function  argos:decode_file/2 (src/argos.erl, line xxx)
 
2> argos:decode_file("/tmp/notfound", [{return, tuple}]).         
{error,enoent}
```
