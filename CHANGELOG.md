# Changelog

## 0.1.5

- Add SQL highlighting for single-line and multiline strings passed to the
  query builder's `selectRaw()` method.

## 0.1.4

- Give embedded queries the standard `source.sql` root scope so colour themes
  apply the same SQL-specific rules used in standalone SQL documents.
- Mark embedded query tokens as source code rather than PHP string content.
- Prevent competing PHP string-injection grammars from claiming a multiline
  query's closing quote when it starts at the beginning of a line.

## 0.1.3

- Prevent competing PHP string grammars from intercepting the closing quote of
  a multiline Laravel DB query.

## 0.1.2

- Prevent other PHP string-injection grammars from intercepting the closing
  quote of a single-line Laravel DB query and leaking SQL highlighting into
  subsequent PHP code.

## 0.1.1

- Prevent embedded SQL string rules from consuming the closing PHP quote and
  incorrectly highlighting the rest of the PHP file as SQL.

## 0.1.0

- Add SQL highlighting for direct raw-query strings passed to Laravel's `DB`
  facade.
- Support double-quoted and single-quoted PHP strings.
- Preserve simple PHP variable interpolation in double-quoted query strings.
- Register the injection with VS Code's mixed HTML/PHP grammar so highlighting
  works in normal `.php` documents.
