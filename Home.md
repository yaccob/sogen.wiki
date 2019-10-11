# `sogen`

**S**hellscript **O**ption **Gen**erator

`sogen` generates a shell-script with ...

* a powerful option parser,
* a help function that displays a well-formatted help-text
* and some other goodies

... from a template that contains definitions in a simple DSL for specifying options and corresponding help text.

***`sogen` keeps help-items always in sync with corresponding options***

## Quick Start

Before we go into details let's start with a sample.
Following a long tradition we'll implement a _Hello World_ shell-script.

As a *template* we use the file `hello.sogen` with the following content:


```
@sogenstart

opt:  o output
param FILE
help  Write output to FILE

opt:  name
param NAME . "World"
help  To whom we want to say "Hello"
:     DEFAULT: "World"

@sogenend

if [ "$output" ]; then
	exec >"$output"
fi

echo "Hello $name"
```

Now let's `sogen` do its' magic...

```
$ sogen -e hello.sogen
```

... and see what we've got:


```
$ ./hello.sh -h
  -h, --help         Display this help text and exit
  -o, --output=FILE  Write output to FILE
      --name=NAME    To whom we want to say "Hello"
                     DEFAULT: "World"
```

Okay, that's the help.

But what about the program's functionality?\
Let's try it:

```
$ ./hello.sh
Hello World
```

Also looks good.

And now let's use an option we introduced:


```
$ ./hello.sh -o hello.txt
$ cat hello.txt 
Hello World

```

Great!

As we saw in the help-output we defined the short-option `-o` with the corresponding long-option `--output`.\
So let's try the long-option as well:


```
$ ./hello.sh --output=hello1.txt
$ cat hello1.txt
Hello World
```

And last but not least we'll try the long-option without `=`:


```
$ ./hello.sh --output hello2.txt
$ cat hello2.txt
Hello World
```

So far, we were only using the default `name`.\
As the `sogen` specification suggests we can also pass a name. Let's see:

```
$ ./hello.sh --name sogen
Hello sogen
```

Obviously we've got quite some functionality by pretty few lines of code.

## Benefits

## Template Syntax

```
sogendef   ::= '@sogenstart' '\n' usage? option* '@sogenend' '\n'

usage      ::= 'usage:' '[[:blank:]]+' TEXT '\n' (':' '[[:blank:]]+' TEXT '\n')*

option     ::= optdef (namedef? paramsdef? helpdef?) '\n'*

optdef     ::= ('OPT' | 'opt') ':'? '[[:blank:]]+' (shortlong) '[[:blank:]]*' '\n'

namedef    ::= 'name' '[[:blank:]]+' ID '[[:blank:]]*' '\n'

paramsdef  ::= ('param' | 'params') pdef (':' pdef)*

helpdef    ::= 'help' '[[:blank:]]+' TEXT '\n' (':' '[[:blank:]]+' TEXT '\n')*


shortlong  ::= (SHORT LONG) | (LONG SHORT) | SHORT | LONG

pdef       ::= '[[:blank:]]+' PNAME ('[[:blank:]]+' ID ('[[:blank:]]+' DEFAULT)?)? '[[:blank:]]*' '\n'


SHORT      ::= '[[:lower:]]'

LONG       ::= '[[:lower:]]'+ ('-' '[[:lower:]]'+)+

PNAME      ::= '[[:upper:]]'+

ID         ::= '[_[:alpha:]]' '[_[:alnum:]]'* | '.'

DEFAULT    ::=  TEXT

TEXT       ::= '[^\n]*'

```

## Multi-Parameter Options

## Debugging
