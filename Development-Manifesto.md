# Where are we even going?

I've been a Doom modder for a long time, but I have always been fascinated by Quake 2.  Doom might have been the first heavily modded game, but it was Quake 2 that actually hit on a great modding architecture, and that was to separate the game and renderer completely.  To make a mod, you took the Quake 2 gameplay source, modified it to your liking, and loaded it with Quake 2.  That was it.

And it worked beautifully.  The mods that were created with Quake 2 or games that shared its architecture - such as Half Life or Source Engine - were incredible, and far afield of what was possible with the original Doom or Quake 1.

Doom modding is certainly easier to start with and make small, insubstantial changes with.  However, the expectation that the mod fit into a WAD file and that the engine correctly parse, interpret the dozens of domain-specific lumps, and worse *provide backwards compatibility* results in...well, it results in GZDoom.  Tons of features, endless flexibility if you know what buttons to push, but an enormously complicated beast.

I want to bring the Quake 2 model of modding to a Doom port.  Actually, scratch that, I want Thanatos to be a 2.5D game engine that just so happens to play a reasonable facsimile of Doom out of the box†.

Thanatos is **not** meant to be a port that can play the combined creative output of the Doom community without modification.  GZDoom already exists.  So does Eternity, PrBoom+, Chocolate Doom and countless others.  I am fine with modest affordances for existing mods, but if such a feature would considerably complicate the code and only be of interest to existing Doom mods, I'd rather not implement it, or at the very least keep it in a separate branch.  I certainly do not care about supporting games that are not Doom like Heretic or even Chex Quest.  Frankly, you could even twist the above argument to argue in favor of removing things like DEHACKED, and I don't think you'd necessarily be wrong, but that might be a bridge too far...at least for now.

Thanatos is also not slavishly oldschool.  Demo compatibility would be nice to keep, but things that are anachronistic and unlikely to be noticed by the average player, or stuff that would be useless to modern eyes noodling around with the source should be removed.  Things like the reduced color accuracy of the VGA palette, ANSI `TEXTSCREEN` support, autorun via glitched `joyb_speed` settings, the deliberately vanilla-perfect way resource overriding is handled, low detail mode, sizing the viewport, those sort of thing should be improved or pitched.  Things that would be useful to modders, on the other hand, are very much wanted, things like PNG texture support, MP3/OGG music, etc. - though not necessarily supporting these in the same way that other ports do.

Backwards compatibility is an interesting subject.  Since the gameloop is going to be in a scripting language, any update made to the gameloop in mainline would either have to be backported by hand or simply left alone.  That leaves engine improvements and the API barrier between the scripting language and the engine.  I think it's a little early to make promises on that front.  It was my recollection that sometimes updates to Quake or Half Life could break mods, if that's any indication.

Multiplayer...I'm actually not sure how I'm going to handle that yet.  I'm going to try my best not to break any of the existing multiplayer code, and I want to keep the game deterministic, but it's not something that I'm planning on slavishly testing on every commit, and when it comes time to get it working again I'm incredibly dubious that pass-the-inputs and wait for-everybody is going to be how things are handled.

Now with the introduction out of the way, this project has two main roadmaps, the Javascript part and the Engine (not-Javascript) part:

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

## The Engine

Starting with Chocolate Doom has its perks.  It's a very well put together port that is still being maintained and doesn't have a huge glut of features cluttering the codebase.  However, as I mentioned above, it's also incredibly anarchistic in places, and in addition to making this port moddable, I want to make it comfortable to use and play as well.

Here, I have fewer platitudes and an actual roadmap of things that I consider essential:

### Support for arbitrary resolutions, changeable at any time

Pretty much what it says on the tin.  However, there is nuance to this - I'd like for there to be a "render resolution" and a "real resolution", kind of like modern games.  Thankfully, hardware rendering makes this incredibly easy.

### Hardware rendering

No, not an actual 3D renderer driven by the GPU, at least not yet and definitely not for 1.0.  Rather, I'd like to use the GPU to assist the existing software renderer.  The software 3D renderer should render to its own texture and be mostly left alone, but there is also a considerable amount of 2D stuff to render like the HUD, Status Bar, the menus, and the rest of the interface and I would like this to be largely GPU driven.  Using the GPU here gives us things like truecolor, transparency, scaling, and such for free.

The current in-progress hardware renderer uses OpenGL 3.3, but the implementation is intended to be pluggable, so if somebody wants to substitute in a Direct3D or OpenGL ES variant later on, they can feel free.

### Console

I have actually already implemented a console and a simple parser and command executor.  Using Javascript as the console language might make sense from a consistency standpoint, but just for binding keys and setting cvars it's not terribly convenient, due to its syntax.  The console should trivially be able to:

* Set CVARS (Chocolate Doom setting variables)
* Execute javascript via a command.
* Do various debug dumping.

There are some also nice-to-haves that probably require more thought in terms of implementation, such as binding keys, player input, and tab-completion.  On the other hand, I do not think it would be wise for the console to turn into its own mini-language - after all, Javascript already exists for that.  There probably shouldn't be any `exec` or way to execute multiple statements at once, and it should also not double as the engine configuration language.

### Uncapped Framerate

This actually isn't as hard as one might expect - I already implemented it once for Crispy Doom, so that code could be backported here.  The short version is that the framerate must be uncapped and bookkeeping must be done on how far into the tic you are.  Then, you simply interpolate between the current and previous tics - player positions, mobjs, psprite positions, and so on - to get the interpolated position, and thus more frames.

One thing that is absolutely necessary that can come long before uncapped framerate is an FPS and frametime counter.  This should be implemented sooner rather than later in the `console` branch, so I can make comparisons between almost-vanilla and my OpenGL/Variable Resolution branch.

---

† I am aware that GZDoom at this point is so flexible and has so many things put in the definition files that you could make a serious argument that it is already is a game engine that just so happens to play Doom/Heretic/Hexen/Strife/Total Conversions out of the box.  However, my goal is to do so without the gigantic underlying codebase, the mountain of domain-specific definition files or the domain-specific scripting languages.