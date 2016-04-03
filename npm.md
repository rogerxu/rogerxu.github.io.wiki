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
- eslint@2.6.0
- express-generator@4.13.1
- grunt-cli@1.2.0
- gulp@3.9.1
- jade@1.11.0
- karma-cli@0.1.2
- npm@3.8.5
- node-dev@3.1.0
- typescript@1.8.9
- yo@1.7.0


### Local Packages

#### dependencies

- express@4.13.1

#### devDependencies

- grunt@0.4.5
- grunt-contrib-clean@1.0.0
- grunt-contrib-connect@1.0.1
- grunt-contrib-copy@1.0.0
- grunt-eslint@18.0.0
- grunt-openui5@0.8.1

## Install Package Process

1. npm install
2. npm query from registry
3. Download package to `~/.npm` directory
4. Extract package to `node_modules` directory