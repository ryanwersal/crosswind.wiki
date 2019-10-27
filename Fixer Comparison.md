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
| absimport         |        :o2:        | :white_check_mark: | Add future absolute_import to all files that import                        |
| annotations       |        :o2:        | :white_check_mark: | Removes function annotations                                               |
| apply             | :white_check_mark: |        :o2:        | Converts apply calls into direct invokes                                   |
| asserts/unittest  | :white_check_mark: | :white_check_mark: | Replaces deprecated `unittest` methods                                     |
| basestring/str    | :white_check_mark: | :white_check_mark: | Replaces `basestring` with `str` in `isinstance` calls                     |
| bitlength         |        :o2:        | :white_check_mark: | Replace `bit_length` with `len(bin())`                                     |
| bool/nonzero      | :white_check_mark: | :white_check_mark: | Replace `__bool__` methods with `__nonzero__`                              |
| buffer            | :white_check_mark: | :white_check_mark: | Replace `memoryview` with `buffer`                                         |
| bytes             |        :o2:        | :white_check_mark: | Replace `bytes` with `str`                                                 |
| classdecorator    |        :o2:        | :white_check_mark: | Remove class decorators                                                    |
| collections       |        :o2:        | :white_check_mark: | Replace some `collections` types with `User*` types                        |
| dctsetcomp        |        :o2:        | :white_check_mark: | Fixes dictcomp/setcomp calls                                               |
| dict              | :white_check_mark: |        :o2:        | Update various `key`/`value`/`item` APIs on dict                           |
| division          |        :o2:        | :white_check_mark: | Adds `division` future import if required                                  |
| except            | :white_check_mark: | :white_check_mark: | Updates `except` clauses as needed                                         |
| exec              | :white_check_mark: |        :o2:        | Replace `exec` statement with `exec` function                              |
| execfile          | :white_check_mark: |        :o2:        | Replace `execfile` statement with `exec` function                          |
| exitfunc          | :white_check_mark: |        :o2:        | Replace `sys.exitfunc` with `atexit` module usage                          |
| filter            | :white_check_mark: |        :o2:        | Wrap `filter` with `list`                                                  |
| fullargspec       |        :o2:        | :white_check_mark: | Replace `getfullargspec` with `getargspec`                                 |
| funcattrs         | :white_check_mark: | :white_check_mark: | Update `f.__x__` to `f.func_x` and back                                    |
| future            | :white_check_mark: |        :o2:        | Replace `__future__` imports with empty line                               |
| getcwd            | :white_check_mark: | :white_check_mark: | Replaces `getcwd` with `getcwdu`                                           |
| has_key           | :white_check_mark: |        :o2:        | Replace `d.has_key(k)` with `k in d`                                       |
| idioms            | :white_check_mark: |        :o2:        | Update type checking expressions to use `isinstance`                       |
| import            | :white_check_mark: |        :o2:        | Update local imports to use relative import syntax                         |
| imports           | :white_check_mark: | :white_check_mark: | Replace standard library imports :question:                                |
| imports2          | :white_check_mark: | :white_check_mark: | Replace more complicated imports :question:                                |
| input/raw_input   | :white_check_mark: | :white_check_mark: | Replace `input` with `raw_input` :question:                                |
| intern            | :white_check_mark: | :white_check_mark: | Replace `sys.intern` with `intern`                                         |
| isinstance        | :white_check_mark: |        :o2:        | Clean up tuple-based `isinstance` calls if dupes occur due to other fixers |
| itertools_imports | :white_check_mark: |        :o2:        | Update `itertools` imports                                                 |
| itertools         | :white_check_mark: | :white_check_mark: | Replace `itertools` calls with built-ins                                   |
| long/int          | :white_check_mark: | :white_check_mark: | Replace `int` and `long`                                                   |
| map               | :white_check_mark: |        :o2:        | Wraps `map` calls with `list` unless future `map` is used                  |
| metaclass         | :white_check_mark: | :white_check_mark: | Replace `(metaclass=X)` with `__metaclass__ = X`                           |
| methodattrs       | :white_check_mark: | :white_check_mark: | Replace `method.__X__` with `method.in_X`                                  |
| ne                | :white_check_mark: |        :o2:        | Replace `<>` operator with `!=`                                            |
| newstyle          |        :o2:        | :white_check_mark: | Replace `class Foo:` with `class Foo(object)`                              |
| next              | :white_check_mark: | :white_check_mark: | Replace `itr.__next__` with `it.next()`                                    |
| numliterals       | :white_check_mark: | :white_check_mark: | Fixer for non-base-10 number literals                                      |
| open              |        :o2:        | :white_check_mark: | Replace `open` with `io.open`                                              |
| operator          | :white_check_mark: |        :o2:        | Replace `operator` calls to use built-ins                                  |
| paren             | :white_check_mark: |        :o2:        | Adds missing parens in list comprehensions                                 |
| print             | :white_check_mark: | :white_check_mark: | Replace `print` function with statement                                    |
| printfunction     |        :o2:        | :white_check_mark: | Adds `__future__` `print_function` import                                  |
| raise             | :white_check_mark: | :white_check_mark: | Replace `raise E(V).with_traceback(T)` with `raise E, V, T`                |
| reduce            | :white_check_mark: | :white_check_mark: | Replace `functools.reduce` with `reduce`                                   |
| reload            | :white_check_mark: |        :o2:        | Replace `reload` built-in with `importlib.reload`                          |
| renames           | :white_check_mark: |        :o2:        | Change `sys.maxint` to `sys.maxsize`                                       |
| repr              | :white_check_mark: |        :o2:        | Replaces ``xyzzy`` with `repr(xyzzy)`                                      |
| set_literal       | :white_check_mark: | :white_check_mark: | Replace set literal with `set` function calls                              |
| standarderror     | :white_check_mark: |        :o2:        | Replace `StandardError` with `Exception`                                   |
| super             |        :o2:        | :white_check_mark: | Replace `super` with `super(self.__class__, self)`                         |
| sys_exc           | :white_check_mark: |        :o2:        | Replace `sys.exc_*` calls with `exc_info` calls                            |
| throw             | :white_check_mark: | :white_check_mark: | Replace `g.throw(E(V).with_traceback(T))` with `g.throw(E, V, T)`          |
| tuple_params      | :white_check_mark: |        :o2:        | Replace params declared as `tuple` with unpacking in method body           |
| types             | :white_check_mark: |        :o2:        | Replaces `type` module lookups                                             |
| unicode           | :white_check_mark: |        :o2:        | Various unicode fixes (unicode literals, unicode format specifier)         |
| unpacking         |        :o2:        | :white_check_mark: | Update unpacking :question:                                                |
| urllib            | :white_check_mark: |        :o2:        | Replace `urllib` imports/calls                                             |
| with              |        :o2:        | :white_check_mark: | Add `__future__` `with_statement`                                          |
| ws_comma          | :white_check_mark: |        :o2:        | Fixes whitespace before commas/colons used in collections, args, etc       |
| xrange            | :white_check_mark: |        :o2:        | Replace `xrange` with `range`                                              |
| xreadlines        | :white_check_mark: |        :o2:        | Replace `xreadlines` with  iterating over the actual iterable              |
| zip               | :white_check_mark: |        :o2:        | Wrap `zip` calls with `list` unless `future_builtins` used                 |
