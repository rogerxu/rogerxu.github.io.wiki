## Commands
### List

List installed packages

```sh
$ npm ls --depth 0
```

### Search

Search package

```sh
npm search eslint
```

### Install

Install package

```sh
$ npm install eslint@latest -D
```

### Upgrade

Check outdated packages

```sh
$ npm outdated --depth 0
```

Upgrade all packages

```sh
$ npm update --depth Infinity
```

### Uninstall

Uninstall package

```sh
$ npm uninstall eslint
```

### Cache

Get cache path

```sh
$ npm config get cache
$HOME/.npm
```

Get cache list

```sh
$ npm cache ls
```

Clear cache

```sh
$ npm cache clean
```

## Packages

### Global Packages

- bower@1.7.7
- coffee-script@1.10.0
- eslint@2.4.0
- grunt-cli@1.1.0
- gulp@3.9.1
- jade@1.11.0
- karma-cli@0.1.2
- npm@3.8.2
- typescript@1.8.9
- yo@1.7.0

## Install Package Process

1. npm install
2. npm query from registry
3. Download package to `~/.npm` directory
4. Extract package to `node_modules` directory