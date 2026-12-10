# Neon Tokyo

A neon green [Starship](https://starship.rs) prompt that tells you when a
project expects a different Java version than the one on your PATH.

<!-- Replace with a real screenshot: docs/screenshot.png -->
```
░▒▓ 󰀵 you  …/billing-service   main  ☕ v21.0.13  ⚠ wants 17   22:47
❯
```

## Why

You work on many projects. The prompt shows the JDK that will run, but not
the JDK the project was built for. A build then fails with an
`invalid target release` error, or it compiles against the wrong version.

Neon Tokyo reads the project's Java version and shows a pink `⚠ wants 17`
when it differs from your JDK. When the two match, it shows nothing extra.

## What the prompt shows

| Segment | Shows |
|---|---|
| OS and user | your OS icon and user name |
| Folder | the current folder, shortened to the repository root |
| Git | the branch, and changes in pink |
| Java | the JDK on your PATH, and `⚠ wants N` on a mismatch |
| Node | the Node version, pink when `package.json` "engines" asks for another |
| Python, Rust, Go | the version on your PATH |
| Status | a pink `✘ 1` after a command fails |
| RAM | memory use, only at 80% or more |
| Time | the clock, and the duration of a command that ran 2 seconds or more |

Versions show only inside a real project: a folder with `pom.xml`,
`build.gradle`, `build.gradle.kts`, `package.json`, `pyproject.toml`, or
`requirements.txt`. A loose `.java` or `.py` file does not count.

## Where the Java version comes from

| Build tool | Reads |
|---|---|
| Maven | `java.version`, `maven.compiler.release`, `maven.compiler.source`, or `<release>` in `pom.xml` |
| Gradle | `JavaLanguageVersion.of(N)`, or `sourceCompatibility` / `targetCompatibility` |

A version written as `1.8` counts as `8`. A version set through a property
such as `${jdk.version}` is not resolved, so no warning shows.

## Install

You need:

- [Starship](https://starship.rs/guide/#%F0%9F%9A%80-installation). Tested on 1.27.
- a [Nerd Font](https://www.nerdfonts.com), set as your terminal font
- `sh`, `grep`, and `sed` on your PATH. macOS and Linux have them. On
  Windows, use Git Bash or WSL, or add Git for Windows' `usr\bin` to PATH.

Back up your current config, then download this one:

```sh
cp ~/.config/starship.toml ~/.config/starship.toml.bak 2>/dev/null
curl -fsSL https://raw.githubusercontent.com/darthrevanyunka/neon-tokyo-starship/main/starship.toml -o ~/.config/starship.toml
```

Open a new terminal tab. In Warp, also go to Settings > Appearance >
Prompt and select "Shell prompt (PS1)".

## Change the colours

All colours sit in one palette near the top of `starship.toml`:

```toml
[palettes.neon_tokyo]
neon = '#39ff14'   # first block, prompt arrow
mint = '#00e5a0'   # folder
pink = '#ff2a6d'   # warnings and errors
```

Change a hex value there, and every segment that uses it follows.

## Credits

The layout is based on the `tokyo-night` preset that ships with Starship.

## License

MIT. See [LICENSE](LICENSE).
