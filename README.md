# Mk-Vid-Prj

`mk-vid-prj` makes a yt video project scaffolding.

It is a python CLI tool that does the followings,
- Creates a poetry project.
- Runs git init.
- Creates a license file.

This tool is built with [`chef`](https://github.com/kkibria/chef) which uses
[`prj-gen`](https://github.com/kkibria/prj-gen) library to perform generation.

## Install
`mk-vid-prj` requires `poetry` and `git` installed in your system and added to
`path` already. Recommended way is to install `mk-vid-prj` globally and you will
have to install in administrative mode.

### Using uv
```
uv tool -n install  git+https://github.com/kkibria/mk-vid-prj.git
```

### Using pip
```
pip install mk-vid-prj@git+https://github.com/kkibria/mk-vid-prj.git
```

Without the administrative privilege, you can install it in a virtual
environment as well.

## Running
It can be executed directly from command line,
```
mk-vid-prj <path>
```

You can also run this as a python module,
```
python -m mk-vid-prj <path>
```