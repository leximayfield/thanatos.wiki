## Where are we even going?

I've been a Doom modder for a long time, but I have always been fascinated by Quake 2.  Doom might have been the first heavily modded game, but it was Quake 2 that actually hit on a great modding architecture, and that was to separate the game and renderer completely.  To make a mod, you took the Quake 2 gameplay source, modified it to your liking, and loaded it with Quake 2.  That was it.

And it worked beautifully.  The mods that were created with Quake 2 or games that shared its architecture - such as Half Life or Source Engine - were incredible, and far afield of what was possible with the original Doom or Quake 1.

Doom modding is certainly easier to start with and make small, insubstantial changes with.  However, the expectation that the mod fit into a WAD file and that the engine correctly parse, interpret the dozens of domain-specific lumps, and worse *provide backwards compatibility* results in...well, it results in GZDoom.  Tons of features, endless flexibility if you know what buttons to push, but an enormously complicated beast.

I want to bring the Quake 2 model of modding to a Doom port.  Actually, scratch that, I want Thanatos to be a 2.5D game engine that just so happens to play a reasonable facsimile of Doom out of the box†.

Thanatos is **not** meant to be a port that can play the combined creative output of the Doom community without modification.  GZDoom already exists.  So does Eternity, PrBoom+, Chocolate Doom and countless others.  I am fine with modest affordances for existing mods, but if such a feature would considerably complicate the code and only be of interest to existing Doom mods, I'd rather not implement it, or at the very least keep it in a separate branch.  Besides, even if I wanted to, supporting those sorts of things would massively blow up the scope of the project.

Backwards compatibility is an interesting subject.  Since the gameloop is going to be in a scripting language, any update made to the gameloop in mainline would either have to be backported by hand or simply left alone.  That leaves engine improvements and the API barrier between the scripting language and the engine.  I think it's a little early to make promises on that front.  It was my recollection that sometimes updates to Quake or Half Life could break mods, if that's any indication.

Now with the introduction out of the way, this project has two main roadmaps, the Javascript part and the not-Javascript part:

## Javascript

As is says on the tin, this goal is to get as much as possible of the game loop into Javascript.  I want to stick with Javascript because it is one of the most popular languages in the world, while Lua is...not exactly unpopular, but kind of specific to certain parts of the programming sphere and virtually unknown elsewhere.

### Javascript Engine

[Duktape](http://duktape.org/) is what I would like to start out with.  It's stable, regularly updated, has an API that's very much like Lua, and if we need something faster we can always upgrade and deal with the build-time headache later.

### Demo compatibility

Chocolate Doom has demo compatibility built in, and I would hate to lose demo compatibility unless it was strictly necessary.  It's also a good way to ensure whatever replacement code we write is similar to the original.  However, if it is **absolutely** necessary to ditch demo compatibility to proceed, I don't mind pitching it.

The question is where do I draw the line.  Personally, I just want demo compatibility that's good enough to run the built in demos.  Since we can't include those demos in a test suite, I suggest finding a reasonable subset of a few dozen demos that prove stability, including a smattering that exercise some specific easily-overlooked quirk.  I'd like to get automated testing of these on every commit set up, if possible.  As for the actual line, I'd say that emulation of undefined behavior is not desirable unless the fix is trivial.

### Numeric types

In the task of converting the source, the most visible problem is that Javascript's native number type is double, while Doom makes considerable use of fixed point 32-bit integers.  Javascript does give us an escape hatch, however:

- A number can be coerced to a signed 32-bit integer by sign-right-shifting it with 0. `(0x9FFFFFFF) >> 0`
- A number can be coerced to an unsigned 32-bit integer by zero-right-shifting it with 0. `(1 - 3) >>> 0`
- The odd semantics of integer multiplication of potentially large numbers can be simulated with [Math.imul()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/imul).
- Fixed-point multiplication and division can be implemented in C functions.

### Loading scripts

To start, game scripts should live on and be loaded from the hard drive.  The scripts should be located in their own subfolder of the game directory, like... `game` or `based2` or something similar.

Scripts in ZIP files that mirror the on-disk file layout could be an interesting future endeavor, though not a priority before 1.0.  Scripts that live in WAD files are not a priority, and frankly is not something I care to ever implement without an incredibly good reason.

---

† I am aware that GZDoom at this point is so flexible and has so many things put in the definition files that you could make a serious argument that it is already is a game engine that just so happens to play Doom/Heretic/Hexen/Strife/Total Conversions out of the box.  However, my goal is to do so without the gigantic underlying codebase, the mountain of domain-specific definition files or the domain-specific scripting languages.