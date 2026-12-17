# nemomobile-ux/.github

Shared GitHub configuration of the nemomobile-ux organization.

- `.github/workflows/clang-format.yml`: reusable clang-format check (clang-format 18 on Ubuntu 24.04) of the lines a
  pull request or push changes; the repository's own `.clang-format` applies.
  A second job validates all `.desktop` files of the repository with `desktop-file-validate`.
- `.github/workflows/build-test.yml`: reusable build and test in an openSUSE Tumbleweed container. It installs the
  build dependencies of the repository's devel:NemoMobile package (`zypper source-install -d`, like `dnf builddep`)
  and runs the command block the caller gives for each job: `plain`, and optionally `asan` and `valgrind`. The
  commands stay in the caller's `.github/workflows/tests.yml`. Caller: `workflow-templates/build-test.yml`.
  Pictures that the tests save in `build/screenshots` are attached to the run as `screenshots-VARIANT`.
- `profile/README.md`: the organization page on github.com/nemomobile-ux.
- `workflow-templates/clang-format-check.yml`: the caller each repository uses, also offered as a template under
  **Actions > New workflow**.

Repositories call the `v1` tag (clang-format) and the `v2` tag (build and test). After a compatible change here,
move the tag: `git tag -f v2 && git push -f origin v2`.

Fix the formatting of your branch locally:

    git diff -U0 origin/master...HEAD | clang-format-diff-18 -p1 -i
