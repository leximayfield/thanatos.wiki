This project has two main roadmaps, the Javascript part and the not-Javascript part.

## Javascript

As is says on the tin, this goal is to get as much as possible of the game loop into Javascript.  I want to stick with Javascript because it is one of the most popular languages in the world, while Lua is...not exactly unpopular, but kind of specific to certain parts of the programming sphere and virtually unknown elsewhere.

### Javascript Engine

[Duktape](http://duktape.org/) is what I would like to start out with.  It's stable, regularly updated, has an API that's very much like Lua, and if we need something faster we can always upgrade and deal with the build-time headache later.

### Demo compatibility

Chocolate Doom has demo compatibility built in, and I would hate to lose demo compatibility unless it was strictly necessary.  It's also a good way to ensure whatever replacement code we write is similar to the original.  However, if it is **absolutely** necessary to ditch demo compatibility to proceed, I don't mind pitching it.

The question is where do we draw the line.  Personally, I just want demo compatibility that's good enough to run the built in demos.  Since we can't include those demos in a test suite, I suggest finding a reasonable subset of a few dozen demos that prove stability, including a smattering that exercise some specific easily-overlooked quirk.  I'd like to get automated testing of these on every commit set up, if possible.  As for the actual line, I'd say that emulation of undefined behavior is not desirable unless the fix is trivial.

### Numeric types

In the task of converting the source, the most visible problem is that Javascript's native number type is double, while Doom makes considerable use of fixed point 32-bit integers.  Javascript does give us an escape hatch, however:

- A number can be coerced to a signed 32-bit integer by sign-right-shifting it with 0. `(0x9FFFFFFF) >> 0`
- A number can be coerced to an unsigned 32-bit integer by zero-right-shifting it with 0. `(1 - 3) >>> 0`
- The odd semantics of integer multiplication of potentially large numbers can be simulated with [Math.imul()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/imul).
- Fixed-point multiplication and division can be implemented in C functions.