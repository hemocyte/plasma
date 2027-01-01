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

| | `update` | `update --check` |
| --- | --- | --- |
| Newest version already | `Limulus 0.2.0 is the newest version.`, exit status 0 | The same |
| There's a newer one | Gets it, and says `Updated Limulus from 0.1.4 to 0.2.0.`, exit status 0 | `Limulus 0.2.0 is available. You have 0.1.4.`, exit status 1 |
| It didn't work | Says why, exit status 2. The old program is still there | Says why, exit status 2 |

It replaces the file of the running program, wherever that is. If you started it through a link, that's the file
behind the link. If you may not change files in that folder, it stops before the download. It never uses `sudo`.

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

## What a program needs

- The capabilities `.Fs` and `.Process`. It starts `curl`, `uname` and `chmod`, and the new program once with
  `--version`, to see that it runs on this system. With an `installer` it also starts `tar` and that script.
- Releases on GitHub with tags such as `v0.2.0`, an archive for each platform such as
  `limulus-0.2.0-linux-x64.tar.gz`, and their checksums in `SHA256SUMS`. The platforms are `linux-x64`,
  `linux-arm64`, `macos-arm64` and `macos-x64`.
- The program in a folder with the name of the archive, such as `limulus-0.2.0-linux-x64/limulus`.

The newest version is the one that GitHub shows as "Latest", so it's never a prerelease. The checksum shows that the
download is complete and the one from the release. It doesn't show who made the release. For that, GitHub has
attestations, and `gh attestation verify` checks them.
