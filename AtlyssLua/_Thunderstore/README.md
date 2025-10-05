# LuaCSharp

This is a barebones wrapper mod that simply provides Lua scripting via a fork of Lua-CSharp.

It's primarily intended to be used as a dependency for ModAudio.

You can use it as part of your own code mods, but keep in mind that this package provides only the runtime assembly. To use Lua-CSharp's source generator, you will need to fork the [repository](https://github.com/Marioalexsan/Lua-CSharp-Atlyss) and reference the generator in your project.

This package was built from commit [053738b3b](https://github.com/Marioalexsan/Lua-CSharp-Atlyss/commit/053738b3b7d364b8059b0ff33a2edb1193b0f542).

# Licensing

Both the upstream [Lua-CSharp](https://github.com/nuskey8/Lua-CSharp) repository and the [fork version](https://github.com/Marioalexsan/Lua-CSharp-Atlyss) used in this package are licensed under the MIT license.