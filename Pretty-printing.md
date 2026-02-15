# [WIP] Pretty printing

`argos:pp/1` use default options.
```erlang
argos:pp(Json) -> string() | no_return()
```

`argos:pp/2` with options : 
 - `{style, Style}` where Style is an atom (see valid values below). 'k&r' by default.
 - `{nl, NL}` where NL is the newline character(s). "\n" by default.
 - `{tab, Tab}` where Tab is the tabulation character(s). "   " (three blanks) by default.

```erlang
argos:pp(Json, Options) -> string() | no_return()
```
Error handling : 
```erlang
catch argos:pp(A,[{style, unknown}]).
unknow_style
```

## Kernighan and Ritchie's styles
### 'k&r'
```json
{
   "menu": {
      "id": "file",
      "popup": {
         "menuitem": [
            {
               "value": "New",
               "onclick": "CreateNewDoc()"
            },
            {
               "value": "Open",
               "onclick": "OpenDoc()"
            },
            {
               "value": "Close", 
               "onclick": "CloseDoc()"
            }
         ]
      },
      "value": "File"
   }
}
```

### 'otbs'
```json
{
   "menu": {
      "id": "file",
      "popup": {
         "menuitem": [
            {
               "value": "New",
               "onclick": "CreateNewDoc()"
            },{
               "value": "Open",
               "onclick": "OpenDoc()"
            },{
               "value": "Close", 
               "onclick": "CloseDoc()"
            }
         ]
      },
      "value": "File"
   }
}
```
### 'stroustrup'
```json
{
   "menu": {
      "id": "file",
      "popup": {
         "menuitem": [
            {
               "value": "New",
               "onclick": "CreateNewDoc()"
            }
            ,{
               "value": "Open",
               "onclick": "OpenDoc()"
            }
            ,{
               "value": "Close", 
               "onclick": "CloseDoc()"
            }
         ]
      },
      "value": "File"
   }
}
```
## Allman style
'allman'
```json
{
   "menu": 
   {
      "id": "file",
      "value": "File",
      "popup": 
      {
         "menuitem": 
         [
            {
               "value": "New",
               "onclick": "CreateNewDoc()"
            },
            {
               "value": "Open",
               "onclick": "OpenDoc()"
            },
            {
               "value": "Close",
               "onclick": "CloseDoc()"
            }
         ]
      }
   }
}
```
## Whitesmiths' style
'whitesmiths'
```json
{
"menu": 
   {
   "id": "file",
   "value": "File",
   "popup": 
      {
      "menuitem": 
         [
            {
            "value": "New",
            "onclick": "CreateNewDoc()"
            },
            {
            "value": "Open",
            "onclick": "OpenDoc()"
            },
            {
            "value": "Close",
            "onclick": "CloseDoc()"
            }
         ]
      }
   }
}
```

## Hortsmann style
'hortsmann'
```json
{   "menu": 
    {   "id": "file",
        "value": "File",
        "popup": 
        {   "menuitem": 
            [
                {   "value": "New",
                    "onclick": "CreateNewDoc()"
                }
                ,
                {   "value": "Open",
                    "onclick": "OpenDoc()"
                }
                ,
                {   "value": "Close",
                    "onclick": "CloseDoc()"
                }
            ]
        }
    }
}
```

## Pico style
'pico'
```json
{  "menu": 
   {  "id": "file",
      "value": "File",
      "popup": 
      {  "menuitem": 
         [  {  "value": "New",
               "onclick": "CreateNewDoc()"  },
            {  "value": "Open",
               "onclick": "OpenDoc()"  },
            {  "value": "Close",
               "onclick": "CloseDoc()"  }  ]  }  }  }
```

## Ratliff style
'ratliff'
```json
{
   "menu": {
      "id": "file",
      "value": "File",
      "popup": {
         "menuitem": [
            {
               "value": "New",
               "onclick": "CreateNewDoc()"
               },
            {
               "value": "Open", 
               "onclick": "OpenDoc()"
               },
            {
               "value": "Close", 
               "onclick": "CloseDoc()"
               }
            ]
         }
      }
   }
```

## LISP style
'lisp'
```json
{
   "menu": {
      "id": "file",
      "value": "File",
      "popup": {
         "menuitem": [
            {
               "value": "New",
               "onclick": "CreateNewDoc()"},
            {
               "value": "Open", 
               "onclick": "OpenDoc()"},
            {
               "value": "Close",
               "onclick": "CloseDoc()"}]}}}
```

## GNU style (not available for now)
'gnu'
```json
{
   "menu": 
      {
         "id": "file",
         "value": "File",
         "popup": 
            {
               "menuitem": 
                  [
                     {
                        "value": "New", 
                        "onclick": "CreateNewDoc()"
                     },
                     {
                        "value": "Open", 
                        "onclick": "OpenDoc()"
                     },
                     {
                        "value": "Close",
                        "onclick": "CloseDoc()"
                     }
                  ]
           }
     }
}
```