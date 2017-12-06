```
npm run test
```
```
# typedefs
not ok 18 should be equivalent
  ---
    operator: deepEqual
    expected: |-
      []
    actual: |-
      [ { kind: 'infer', level: 'error', suppressions: [], message: [ { context: 'const td:TimeDeltaXXX = new Long1();', descr: 'identifier `Long1`', type: 'Blame', loc: { source: '/private/var/folders/4q/8gkb7ctn3hq8q5wt61225jwc0000gn/T/tmp-22913YV8DEoXzcGBO/index.js', type: 'SourceFile', start: [Object], end: [Object] }, path: '/private/var/folders/4q/8gkb7ctn3hq8q5wt61225jwc0000gn/T/tmp-22913YV8DEoXzcGBO/index.js', line: 13, endline: 13, start: 29, end: 33 }, { context: null, descr: 'Could not resolve name', type: 'Comment', path: '', line: 0, endline: 0, start: 1, end: 0 } ] }, { kind: 'infer', level: 'error', suppressions: [], message: [ { context: 'const ta:TimeDeltaXX = new Long();', descr: 'identifier `TimeDeltaXX`', type: 'Blame', loc: { source: '/private/var/folders/4q/8gkb7ctn3hq8q5wt61225jwc0000gn/T/tmp-22913YV8DEoXzcGBO/index.js', type: 'SourceFile', start: [Object], end: [Object] }, path: '/private/var/folders/4q/8gkb7ctn3hq8q5wt61225jwc0000gn/T/tmp-22913YV8DEoXzcGBO/index.js', line: 14, endline: 14, start: 10, end: 20 }, { context: null, descr: 'Could not resolve name', type: 'Comment', path: '', line: 0, endline: 0, start: 1, end: 0 } ] } ]
    at: __dirname (/Users/davidsu/Uber/Projects/thrift2flow/src/test/typedefs.spec.js:82:9)
```

To see pretty output, Copy the folder path and execute `flow check` in that folder

```
$ cd /private/var/folders/4q/8gkb7ctn3hq8q5wt61225jwc0000gn/T/tmp-22913YV8DEoXzcGBO/
$ flow check
Error: index.js:13
 13: const td:TimeDeltaXXX = new Long1();
                                 ^^^^^ Long1. Could not resolve name

Error: index.js:14
 14: const ta:TimeDeltaXX = new Long();
              ^^^^^^^^^^^ TimeDeltaXX. Could not resolve name


Found 2 errors

```