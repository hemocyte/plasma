<img src="docs/logo.svg" width="128" alt="The logo of Plasma, a yellow drop with a package in it">

# Plasma

Packages that the programs of [Hemocyte](https://github.com/hemocyte) share, written in
[Blood](https://blood-lang.org).

| Package | What it's for |
| --- | --- |
| [update](packages/update) | The commands `update` and `update --check` of a program |

## Use a package

Each package has its own version, and a tag such as `update-v0.1.0`. Name it in the `package.blood` of your program,
next to what it may do:

```blood
caps: [.Env, .Fs, .Process, .Stdio]
deps: [
    Dep {
        name: "update"
        source: .Git { url: "https://github.com/hemocyte/plasma.git", tag: "update-v0.2.1", path: "packages/update" }
        caps: [.Fs, .Process]
    }
]
```

Then run `blood pkg lock`. The README of each package has an example.

## Work on it

You need the version of Blood that [workspace.blood](workspace.blood) names. `scripts/check` runs the checks. The one
of the workflows and scripts only runs on Linux on x86-64. CI also checks the shared rules, and the title and versions
for a release.

A new package goes into `packages/NAME`, with a README, and gets its own part in [birgus.toml](birgus.toml).

### Try a change in a project

Blood takes a package from a folder on your computer too, if the change is committed and has a tag there:

1. Clone this repository to another folder, commit the change there, and give it a tag such as `update-v0.0.0`.
2. In the project, change the `url` to `file:///path/to/that/folder` and the `tag` to yours.
3. Run `blood pkg lock`, and build the project.

Don't commit that in the project, because the path is only on your computer.

## Releases

[docs/releasing.md](docs/releasing.md) explains them.

All repositories of Hemocyte share the lower part of [AGENTS.md](AGENTS.md) and the skills in `.claude/skills`. They
come from [hemocyte/.github](https://github.com/hemocyte/.github), so change them there. CI fails if they're changed
here.

## License

[MIT](LICENSE)
