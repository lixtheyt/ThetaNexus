# Contributing

Thanks for taking an interest in ThetaNexus.

## Before you open a pull request

Open an issue first and describe what you want to change. ThetaNexus is a personal
project with a settled design, and a change to how a screen works is much
easier to discuss before it is written than after.

## Code style

Pull requests are expected to match the style of the surrounding file:

- Keep the logic inline in the method where it runs. Helper functions are for
  blocks that are genuinely reused across a screen, not for structuring one
  algorithm.
- No explanatory comments on ordinary code.
- Prefer switch expressions, ternaries, LINQ chains and collection
  expressions. Allman braces.
- Talk to the engine through Docker.DotNet. Shelling out to the `docker`
  command is only for the things the API cannot do, such as the shell and the
  raw JSON view.
- Files follow `.editorconfig`: CRLF, and UTF-8 with a BOM for code.

## Building

```bash
dotnet build ThetaNexus/ThetaNexus.csproj
```

You need a running Docker engine to try it. ThetaNexus talks to Docker Desktop's
named pipe on Windows and to a socket on Linux and macOS, so a change to how it
finds or talks to the engine should be tried on both if you can.
