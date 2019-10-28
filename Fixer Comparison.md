# Fixer Comparison

## Context

This page documents where the fixer suites are at between 2to3 and 3to2. The proposed ideal would be to allow "round tripping" code through
2to3 and back with 3to2 which necessitates we have close to matching fixers on both sides (this is a little fluid an assertion due to the fact
that we're only allowing 3to2 to get one back to Python 2.7).

## Comparison

Note that :question: indicates there are outstanding concerns with this fixer that may include:

- Does it need to exist? It may already be valid enough in 2.7.
- Does the existing one do what it needs to?

| Fixer             |        2to3        |        3to2        | Description                                                                |
| :---------------- | :----------------: | :----------------: | :------------------------------------------------------------------------- |
| absimport         |   :interrobang:    | :heavy_check_mark: | Add future absolute_import to all files that import                        |
| annotations       |   :interrobang:    | :heavy_check_mark: | Removes function annotations                                               |
| apply             | :heavy_check_mark: | :heavy_minus_sign: | Converts apply calls into direct invokes                                   |
| asserts/unittest  | :heavy_check_mark: | :heavy_check_mark: | Replaces deprecated `unittest` methods                                     |
| basestring/str    | :heavy_check_mark: | :heavy_check_mark: | Replaces `basestring` with `str` in `isinstance` calls                     |
| bitlength         |   :interrobang:    | :heavy_check_mark: | Replace `bit_length` with `len(bin())`                                     |
| bool/nonzero      | :heavy_check_mark: | :heavy_check_mark: | Replace `__bool__` methods with `__nonzero__`                              |
| buffer            | :heavy_check_mark: | :heavy_check_mark: | Replace `memoryview` with `buffer`                                         |
| bytes             |   :interrobang:    | :heavy_check_mark: | Replace `bytes` with `str`                                                 |
| classdecorator    |   :interrobang:    | :heavy_check_mark: | Remove class decorators                                                    |
| collections       |   :interrobang:    | :heavy_check_mark: | Replace some `collections` types with `User*` types                        |
| dctsetcomp        |   :interrobang:    | :heavy_check_mark: | Fixes dictcomp/setcomp calls                                               |
| dict              | :heavy_check_mark: |        :x:         | Update various `key`/`value`/`item` APIs on dict                           |
| division          |   :interrobang:    | :heavy_check_mark: | Adds `division` future import if required                                  |
| except            | :heavy_check_mark: | :heavy_check_mark: | Updates `except` clauses as needed                                         |
| exec              | :heavy_check_mark: | :heavy_minus_sign: | Replace `exec` statement with `exec` function                              |
| execfile          | :heavy_check_mark: |        :x:         | Replace `execfile` statement with `exec` function                          |
| exitfunc          | :heavy_check_mark: | :heavy_minus_sign: | Replace `sys.exitfunc` with `atexit` module usage                          |
| filter            | :heavy_check_mark: |   :interrobang:    | Wrap `filter` with `list`                                                  |
| fullargspec       |   :interrobang:    | :heavy_check_mark: | Replace `getfullargspec` with `getargspec`                                 |
| funcattrs         | :heavy_check_mark: | :heavy_check_mark: | Update `f.__x__` to `f.func_x` and back                                    |
| future            | :heavy_check_mark: |   :interrobang:    | Replace `__future__` imports with empty line                               |
| getcwd            | :heavy_check_mark: | :heavy_check_mark: | Replaces `getcwd` with `getcwdu`                                           |
| has_key           | :heavy_check_mark: |   :interrobang:    | Replace `d.has_key(k)` with `k in d`                                       |
| idioms            | :heavy_check_mark: |   :interrobang:    | Update type checking expressions to use `isinstance`                       |
| import            | :heavy_check_mark: |   :interrobang:    | Update local imports to use relative import syntax                         |
| imports           | :heavy_check_mark: | :heavy_check_mark: | Replace standard library imports :question:                                |
| imports2          | :heavy_check_mark: | :heavy_check_mark: | Replace more complicated imports :question:                                |
| input/raw_input   | :heavy_check_mark: | :heavy_check_mark: | Replace `input` with `raw_input` :question:                                |
| intern            | :heavy_check_mark: | :heavy_check_mark: | Replace `sys.intern` with `intern`                                         |
| isinstance        | :heavy_check_mark: |   :interrobang:    | Clean up tuple-based `isinstance` calls if dupes occur due to other fixers |
| itertools_imports | :heavy_check_mark: |   :interrobang:    | Update `itertools` imports                                                 |
| itertools         | :heavy_check_mark: | :heavy_check_mark: | Replace `itertools` calls with built-ins                                   |
| long/int          | :heavy_check_mark: | :heavy_check_mark: | Replace `int` and `long`                                                   |
| map               | :heavy_check_mark: |   :interrobang:    | Wraps `map` calls with `list` unless future `map` is used                  |
| metaclass         | :heavy_check_mark: | :heavy_check_mark: | Replace `(metaclass=X)` with `__metaclass__ = X`                           |
| methodattrs       | :heavy_check_mark: | :heavy_check_mark: | Replace `method.__X__` with `method.in_X`                                  |
| ne                | :heavy_check_mark: |   :interrobang:    | Replace `<>` operator with `!=`                                            |
| newstyle          |   :interrobang:    | :heavy_check_mark: | Replace `class Foo:` with `class Foo(object)`                              |
| next              | :heavy_check_mark: | :heavy_check_mark: | Replace `itr.__next__` with `it.next()`                                    |
| numliterals       | :heavy_check_mark: | :heavy_check_mark: | Fixer for non-base-10 number literals                                      |
| open              |   :interrobang:    | :heavy_check_mark: | Replace `open` with `io.open`                                              |
| operator          | :heavy_check_mark: |   :interrobang:    | Replace `operator` calls to use built-ins                                  |
| paren             | :heavy_check_mark: | :heavy_minus_sign: | Adds missing parens in list comprehensions                                 |
| print             | :heavy_check_mark: | :heavy_check_mark: | Replace `print` function with statement                                    |
| printfunction     |   :interrobang:    | :heavy_check_mark: | Adds `__future__` `print_function` import                                  |
| raise             | :heavy_check_mark: | :heavy_check_mark: | Replace `raise E(V).with_traceback(T)` with `raise E, V, T`                |
| reduce            | :heavy_check_mark: | :heavy_check_mark: | Replace `functools.reduce` with `reduce`                                   |
| reload            | :heavy_check_mark: |   :interrobang:    | Replace `reload` built-in with `importlib.reload`                          |
| renames           | :heavy_check_mark: |   :interrobang:    | Change `sys.maxint` to `sys.maxsize`                                       |
| repr              | :heavy_check_mark: |   :interrobang:    | Replaces ``xyzzy`` with `repr(xyzzy)`                                      |
| set_literal       | :heavy_check_mark: | :heavy_check_mark: | Replace set literal with `set` function calls                              |
| standarderror     | :heavy_check_mark: |   :interrobang:    | Replace `StandardError` with `Exception`                                   |
| super             |   :interrobang:    | :heavy_check_mark: | Replace `super` with `super(self.__class__, self)`                         |
| sys_exc           | :heavy_check_mark: |   :interrobang:    | Replace `sys.exc_*` calls with `exc_info` calls                            |
| throw             | :heavy_check_mark: | :heavy_check_mark: | Replace `g.throw(E(V).with_traceback(T))` with `g.throw(E, V, T)`          |
| tuple_params      | :heavy_check_mark: |   :interrobang:    | Replace params declared as `tuple` with unpacking in method body           |
| types             | :heavy_check_mark: |   :interrobang:    | Replaces `type` module lookups                                             |
| unicode           | :heavy_check_mark: |   :interrobang:    | Various unicode fixes (unicode literals, unicode format specifier)         |
| unpacking         |   :interrobang:    | :heavy_check_mark: | Update unpacking :question:                                                |
| urllib            | :heavy_check_mark: |   :interrobang:    | Replace `urllib` imports/calls                                             |
| with              |   :interrobang:    | :heavy_check_mark: | Add `__future__` `with_statement`                                          |
| ws_comma          | :heavy_check_mark: |   :interrobang:    | Fixes whitespace before commas/colons used in collections, args, etc       |
| xrange            | :heavy_check_mark: |   :interrobang:    | Replace `xrange` with `range`                                              |
| xreadlines        | :heavy_check_mark: |   :interrobang:    | Replace `xreadlines` with  iterating over the actual iterable              |
| zip               | :heavy_check_mark: |   :interrobang:    | Wrap `zip` calls with `list` unless `future_builtins` used                 |


|       Symbol       | Meaning                                                                                   |
| :----------------: | :---------------------------------------------------------------------------------------- |
| :heavy_check_mark: | Fixer exists                                                                              |
| :heavy_minus_sign: | Fixer not required (syntax supported on Python 2.7 or Python 3.6+ depending on direction) |
|   :interrobang:    | Fixer does not exist and is unknown if it is required or not                              |
|        :x:         | Fixer does not exist but should and needs to be created                                   |
