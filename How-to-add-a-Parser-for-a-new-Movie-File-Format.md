This is a guide on how to add a new movie file parser to the TASVideos site code, allowing users to submit these files for Submissions and User Files.

Even though this repository contains the entire code for the site, building the whole thing is not necessary for writing parsers. The Parsers project is intentionally isolated from the rest of the code to make implementing and testing parsers as simple as possible.

## Movie File Requirements

All the types of information we use on the site are listed and explained in the [`IParseResult`](https://github.com/TASVideos/tasvideos/blob/main/TASVideos.Parsers/Result/IParseResult.cs) code file.
In general, most of this data is optional, and some are not applicable for all systems.

However, the following pieces of information are necessary:

- The movie file must contain the **inputs** required to reproduce the movie.
- The **duration of the movie** must be extractable from the movie file itself. Ideally this is calculated directly from the included inputs.
  - For systems with a constant frame rate, a frame count is enough.
  - For systems with variable frame rate, there must be a way to extract or calculate the total time of the movie. E.g. this could simply be a stored (milli)seconds value, a cycle count, etc.

## Technical Requirements

Our parsers are a C# project, so the basic C# requirements apply:
You either need Visual Studio, or you download the .NET 10 SDK manually and use Visual Studio Code or even the command line.
The [Local Development Setup](https://github.com/TASVideos/tasvideos/wiki/Local-Development-Setup) explains this in more detail, however, **you don't need PostgreSQL**.

In terms of the code, you need to write a class implementing the [`IParser` interface](https://github.com/TASVideos/tasvideos/blob/main/TASVideos.Parsers/Parsers/IParser.cs).
It contains a single `Parse` method outputing an [`IParseResult`](https://github.com/TASVideos/tasvideos/blob/main/TASVideos.Parsers/Result/IParseResult.cs), containing all the pieces of information the site needs to support all of the relevant site functionality.

The class must be assigned the FileExtensionAttribute, e.g. `[FileExtension("bk2")]`, to be automatically registered and usable in the rest of the site code.

Finally, we require [tests](https://github.com/TASVideos/tasvideos/tree/main/tests/TASVideos.MovieParsers.Tests) for every parser.
The tests should assure basic functionality and include example movie files.
The tests are a good way to execute and debug your parser implementation without building the entire site code, so you want them anyway.

The existing parsers can serve as a good example to get a feel what parsers look like.
In particular the [`.ctm` parser](https://github.com/TASVideos/tasvideos/blob/main/TASVideos.Parsers/Parsers/Ctm.cs) is simple.

## Step-by-step guide

### 1. Clone this git repository

For testing purposes, this can be done with the command `git clone https://github.com/TASVideos/tasvideos.git`.
However, if you plan to eventually make a Pull Request, you should make a personal GitHub fork of the repository and clone that. This is explained in the [Basic Git Contribution Tutorial](https://github.com/TASVideos/tasvideos/wiki/Basic-Git-Contribution-Tutorial).

### 2. Create a new file for your parser

This new file should be inside the folder `TASVideos.Parsers/Parsers/` and can e.g. take the form `Ext.cs` if your movie file extension is `.ext`.

You want to implement the IParser interface. This code can serve as a starting point:

```cs
namespace TASVideos.MovieParsers.Parsers;

[FileExtension("ext")]
internal class Ext : IParser
{
    public Task<IParseResult> Parse(Stream file, long length)
    {
        throw new NotImplementedException(); // Replace this with your implementation
    }
}
```

### 3. Create a test

To avoid running the entire site code to execute and debug your code, it's easier to write a test.

Put an example movie file into a new folder, e.g. `tests/TASVideos.MovieParsers.Tests/ExtSampleFiles/`, called e.g. `2frames.ext`.

Create a new file inside `tests/TASVideos.MovieParsers.Tests/` called e.g. `ExtTests.cs`. For example:

```cs
namespace TASVideos.MovieParsers.Tests;

[TestClass]
[TestCategory("ExtParsers")]
public class ExtTests : BaseParserTests
{
    private readonly Ext _extParser = new();

    protected override string ResourcesPath => "TASVideos.MovieParsers.Tests.ExtSampleFiles.";

    [TestMethod]
    public async Task Parse_CorrectFrameCount()
    {
        var result = await _extParser.Parse(Embedded("2frames.ext", out var length), length);
        Assert.IsTrue(result.Success);
        AssertNoWarningsOrErrors(result);
        Assert.AreEqual(2, result.Frames);
    }
}
```

### 4. Run tests and debug

How to run this test depends on your setup.

- In Visual Studio and Visual Studio Code you can right-click the method and select "Run Tests" or similar.
- On the Command Line you can execute `dotnet test --filter "FullyQualifiedName~ExtTests"`

If you followed this guide precisely, you should get a `NotImplementedException`.
Now you can start to implement your parser code, debug, iterate, and add some more tests.

### 5. Commit your changes and open a Pull Request

How to open a Pull Request is explained in the last step in the [Basic Git Contribution Tutorial](https://github.com/TASVideos/tasvideos/wiki/Basic-Git-Contribution-Tutorial).

### Final note

The examples in this article might be outdated and the syntax might have changed a bit, causing errors. This happens because we tend to refactor and optimize the code.
If this happens to you, a good idea is to examine the other parsers to get an understanding how a parser should look like.
