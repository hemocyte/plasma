# update

The commands `update` and `update --check` for a program that has its releases on GitHub.

```blood
if update.requested(std.os.args()) is .Some(request) {
    let program = update.Program { name: "Limulus", command: "limulus", repository: "hemocyte/limulus", version: VERSION }
    let answer = update.answer(program, request)
    std.sys.Stdio.write_err_bytes(answer.problem)?
    std.sys.Stdio.write_out(answer.text)?
    return answer.status
}
```

The program itself also needs the capabilities `.Env`, to read its arguments, and `.Stdio`, to print the answer.

| | `update` | `update --check` |
| --- | --- | --- |
| Newest version already | `Limulus 0.2.0 is the newest version.`, exit status 0 | The same |
| There's a newer one | Gets it, and says `Updated Limulus from 0.1.4 to 0.2.0.`, exit status 0 | `Limulus 0.2.0 is available. You have 0.1.4.`, exit status 1 |
| You have a newer one than the release | `You have Limulus 0.3.0. The newest release is 0.2.0.`, exit status 0 | The same |
| It didn't work | Says why, exit status 2. The old program is still there, unless an [installer](#a-program-that-is-more-than-one-file) failed halfway | Says why, exit status 2 |

`update --check` doesn't look whether the release has a program for your system. `update` does, before it downloads
the program.

Without an installer, it replaces the file of the running program, wherever that is. If you started it through a
link, that's the file behind the link. If you may not change files in that folder, it stops before the download. It
never uses `sudo`.

The new file gets the name of the old one in one step, so there's always a whole program, also if the disk is full or
two updates run at once. If you stop an update, for example with Ctrl+C, a file or folder whose name starts with
`.update-` can stay next to the program. Nothing needs it, so you can delete it when no update is running.

## A program that is more than one file

Some programs also have an icon or an entry in the app menu. Then put a script into the archive, and name it in
`installer`:

```blood
update.Program { name: "Vein", command: "vein", repository: "hemocyte/vein", version: VERSION, installer: .Some("scripts/install.sh") }
```

`update` unpacks the archive next to the running program, and starts the script with the path of the new program as
its only argument. The script puts everything in its place. If it fails, `update` shows what it wrote to the
standard error. `update` doesn't look where the script installs the program, so the program itself has to check that
it runs from there.

What the script has to do:

- **Put the program in its place last, in one step.** If something before that fails, the user still has the old
  program, and can run `update` again. If the program is already the new one, `update` only says that it's the newest
  version, and the rest stays undone.
- **Find its own files through `$0`.** It starts in the folder that the user is in, and `update` deletes the unpacked
  archive when the script is done.
- **Ask nothing.** It has no standard input, and `update` doesn't show its standard output.
- **Keep its path and its argument in later releases.** The installed version decides what it starts, but the script
  comes from the new release. So a version without an `installer` also only replaces the file, even if the new release
  has a script.

The script and the program have to be executable in the archive.

## What a program needs

- The capabilities `.Fs` and `.Process`. It starts `curl` and `uname`, and the new program once with
  `--version`, to see that it works on this system. With an `installer` it also starts `tar` and that script.
- Releases on GitHub with tags such as `v0.2.0`, an archive for each platform such as
  `limulus-0.2.0-linux-x64.tar.gz`, and their checksums in `SHA256SUMS`. The platforms are `linux-x64`,
  `linux-arm64`, `macos-arm64` and `macos-x64`.
- The program in a folder with the name of the archive, such as `limulus-0.2.0-linux-x64/limulus`.
- A program that ends within 10 seconds and with exit status 0 when it's started with `--version`. Otherwise the old
  program stays. With an `installer`, this is before the script runs, so `--version` may not need anything that the
  script installs. `update` tries nothing else, so test each release before you publish it.

The newest version is the one that GitHub shows as "Latest", so it's never a prerelease. The checksum shows that the
download is complete and the one from the release. It doesn't show who made the release. For that, GitHub has
attestations, and `gh attestation verify` checks them.
