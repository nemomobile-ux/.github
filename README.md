# nemomobile-ux/.github

Shared GitHub configuration of the nemomobile-ux organization.

- `.github/workflows/clang-format.yml`: reusable clang-format check (clang-format 18 on Ubuntu 24.04) of the lines a
  pull request or push changes; the repository's own `.clang-format` applies.
- `.github/workflows/build-test.yml`: reusable build and test of a CMake project in an openSUSE Tumbleweed
  container, with the build dependencies of its devel:NemoMobile package (`zypper source-install -d`, like
  `dnf builddep`); jobs `plain`, `asan` and `valgrind`. Caller: `workflow-templates/build-test.yml`.
- `profile/README.md`: the organization page on github.com/nemomobile-ux.
- `workflow-templates/clang-format-check.yml`: the caller each repository uses, also offered as a template under
  **Actions > New workflow**.

Repositories call the `v1` tag. After a change here, move the tag: `git tag -f v1 && git push -f origin v1`.

Fix the formatting of your branch locally:

    git diff -U0 origin/master...HEAD | clang-format-diff-18 -p1 -i
