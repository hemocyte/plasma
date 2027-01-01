# Releases

1. Merge pull requests. Each becomes one commit on `main`, with the title of the pull request as its message.
2. [Birgus](https://github.com/hemocyte/birgus) keeps a pull request open for each package that has something new, with
   its next version and changelog. `feat`, `fix` and `perf` commits and breaking changes lead to a release, and others
   wait for the next one. The changed files decide which package a commit counts for.
3. Merge that pull request when you want to release.
4. The workflow [release.yml](../.github/workflows/release.yml) makes the tag, such as `update-v0.1.0`, and the release.
   There's nothing to build, because projects fetch the source by its tag.

Nothing can change in a release after it's published, and nobody can move or delete its tag.

The workflow needs a GitHub App, which [hemocyte/.github](https://github.com/hemocyte/.github/blob/main/docs/releasing.md)
explains. Without one it does nothing. If it fails, fix the cause in a pull request. The next push to `main` tries
again.

[birgus.toml](../birgus.toml) names the files with a version.
