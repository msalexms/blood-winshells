<p align="center"><img src=".github/header.svg" alt="blood-winshells: Find the shells installed on Windows and Linux" width="100%"></p>

# blood-winshells

[![BloodPkg](https://bloodpkg.org/badge/msalexms/blood-winshells.svg)](https://bloodpkg.org/pkg/msalexms/blood-winshells/)

[![CI](https://github.com/msalexms/blood-winshells/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/msalexms/blood-winshells/actions/workflows/test.yml) [![Release](https://img.shields.io/github/v/release/msalexms/blood-winshells?color=d3202f)](https://github.com/msalexms/blood-winshells/releases) ![Blood 0.0.23](https://img.shields.io/badge/Blood-0.0.23-d3202f) ![Platforms: Windows and Linux](https://img.shields.io/badge/platforms-Windows%20%7C%20Linux-grey) [![Licence: MIT](https://img.shields.io/badge/licence-MIT-grey)](LICENSE)

**Shell discovery for Blood, on Windows and Linux.**

For terminal programs that offer a choice of shell: it returns the installed ones with a label, the program path and the arguments to start them, and says which to open by default. No dependencies.

Requires Blood 0.0.23. With Blood 0.0.19, use [`v0.2.0`](https://github.com/msalexms/blood-winshells/tree/v0.2.0). Blood is pre-alpha, so expect this library to change with it.

## Features

- Windows: PowerShell 7, Windows PowerShell, Command Prompt, Git Bash and WSL.
- Linux: the user's `$SHELL` and the shells of `/etc/shells`, without repeats.
- System shells are looked for under `System32` first, so a file on the `PATH` cannot stand in.
- Git Bash is not confused with the WSL launcher also called `bash.exe`.
- `parse_wsl_distros` reads the list of WSL distributions.

## Install

In your `package.blood`:

```blood
deps: [
    Dep { name: "winshells", source: .Git { url: "https://github.com/msalexms/blood-winshells", tag: "v0.2.1" }, caps: [.Env, .Fs] }
]
```

Then run `blood pkg lock`.

## Quick start

List the shells of this computer:

```blood
namespace app

pub fn main() -> u8 {
    provide { std.sys.Host } {
        for shell in winshells.detect_shells() {
            say("${shell.label}: ${shell.program}\n")
        }
    }
    0
}

fn say(text: str) needs { std.sys.Stdio } {
    let _ = try { std.sys.Stdio.write_out(std.bytes.of_str(text))?; true } catch { _ => false }
}
```

## API

| Item | What it does |
| --- | --- |
| `Shell` | `id`, `label`, `program` and `args` |
| `detect_shells()` | The installed shells, the preferred ones first |
| `default_shell()` | The path of the one to open: PowerShell 7, else Windows PowerShell, else `cmd.exe`; on Linux `$SHELL`, else bash, else `sh`, else the first listed |
| `parse_wsl_distros(bytes)` | Names from the output of `wsl -l -q` |
| `is_wsl_launcher(path)` | Whether a `bash.exe` is Windows' WSL launcher |

## Platforms

Windows and Linux. It may work on other Unix systems with `/etc/shells`, but nobody has tried it. CI runs the tests on Linux.

## Limits

- `detect_shells` offers WSL as one entry; run `wsl -l -q` yourself and use `parse_wsl_distros` to list distributions.
- `parse_wsl_distros` decodes only the ASCII range of UTF-16.
- On Linux a shell that is installed but isn't in `/etc/shells` nor in `$SHELL` isn't found.

## Development

```sh
blood test
```

## Related

- [blood-console](https://github.com/msalexms/blood-console): raw mode, size and keys of the terminal your program runs in.
- [blood-sessions](https://github.com/msalexms/blood-sessions): saved sessions, which for local ones keep a shell id.

## Licence

MIT, see [LICENSE](LICENSE).
