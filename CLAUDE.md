# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

ASP.NET Core middleware that resizes images from URL query parameters. Published to NuGet as `Core5.ImageResizer` (assembly and namespace `ImageResizer.AspNetCore`). It is a maintained fork of keyone2693/ImageResizer.AspNetCore.

Dependencies must not need a commercial licence.

## Commands

```bash
dotnet build ImageResizing.sln
dotnet run --project TestExample --framework net11.0   # http://localhost:5000
dotnet pack ImageResizer.AspNetCore -c Release
```

- There are no test projects and no lint setup. To verify a change, run `TestExample` and request images, for example `/images/kurdcity.jpg?w=200&h=200&mode=crop`.
- A build also creates the NuGet package (`GeneratePackageOnBuild`).
- Both projects target `net10.0;net11.0`, so the build needs the .NET 11 SDK. On this Mac, Homebrew `dotnet` is SDK 10 only; use `/usr/local/share/dotnet/dotnet`.
- `.github/workflows/dotnet-core.yml` builds pull requests to `master` and `release`. A push to `release` also publishes the package to GitHub Packages and to nuget.org (trusted publishing, secret `NUGET_USER`).

## Architecture

`AddImageResizer()` / `UseImageResizer()` live in `Helpers/Extensions.cs`, in the namespace `ImageResizer.AspNetCore.Helpers`. `AddImageResizer()` only registers the memory cache. `UseImageResizer()` must come **before** `UseStaticFiles()`, or the static file middleware serves the original image.

`ImageResizerMiddleware.cs` holds the whole request pipeline:

1. Pass through unless the request has resize parameters and the file exists under `WebRootPath` (or `ContentRootPath`).
2. Read watermark definitions from `ImageResizerJson.json` in that root, on every request with resize parameters. The request selects one by `Key` with `wmtext` / `wmimage`.
3. Look up the output in `IMemoryCache`. The key is built from the file path, file write time and `ResizeParams.ToString()`.
4. Decode, autorotate, crop, resize, pad, text watermark, image watermark, encode. Each step is a static class in `Funcs/` that returns a new `SKBitmap` and normally disposes its input.

Things to know when you change it:

- A new query parameter needs a field in the `ResizeParams` struct (`Helpers/Params.cs`), parsing in `GetResizeParams`, and an entry in `ResizeParams.ToString()`. Field names are the accepted query keys, and `ToString()` feeds the cache key.
- `mode` applies only when both `w` and `h` are given. Otherwise it is `max`.
- The watermark JSON schema is defined by `Models/`. `TestExample/wwwroot/ImageResizerJson.json` is a correct text watermark example.
- Images are processed with SkiaSharp 4.x. `SKFilterQuality` is obsolete, so use `SKSamplingOptions`.

## Known problems

- The watermark JSON example and the `using` line in `README.md` do not match the code.
- There are two READMEs. `ImageResizer.AspNetCore/README.md` is the one packed into the NuGet package.
