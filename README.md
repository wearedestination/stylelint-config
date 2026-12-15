# Destination Stylelint Config

Defines a set of rules used by [Stylelint](https://stylelint.io/) to enforce our SCSS/CSS coding standards

## Requirements

- Stylelint 18

## Installation

```console
npm install stylelint @destination/stylelint-config --save-dev
```

## Usage

Add the following to your project's ruleset e.g. in `package.json`:

```json
{
  "stylelint": {
    "extends": "@destination/stylelint-config"
  }
}
```

For plain CSS projects (no preprocessor), extend the CSS config instead. It applies the same rules
on top of `stylelint-config-standard`, without the SCSS parser and plugin:

```json
{
  "stylelint": {
    "extends": "@destination/stylelint-config/css"
  }
}
```

### Working with Vue

You must add the `stylelint-config-recommended-vue` package:

```console
npm install stylelint-config-recommended-vue --save-dev
```

Then update your stylelint config in package.json:

```json
"stylelint": {
    "extends": [
        "@destination/stylelint-config",
        "stylelint-config-recommended-vue"
    ]
}
```

## License

Released under the [MIT license](LICENSE)
