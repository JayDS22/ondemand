<a href="https://openondemand.org/"><img src="https://openondemand.org/sites/default/files/svgs/ood-logo.svg" align="right" width="80" alt="Open OnDemand" hspace="10"/></a>

# Style guide

<br clear="right"/>

<p align="center">
  <a href="03-writing-tests.md">← Writing tests</a> ·
  <a href="../../CONTRIBUTING.md">Contributing home</a> ·
  <a href="05-review-and-merge.md">Review and merge →</a>
</p>

Linters enforce most of this. The sections below cover conventions linters cannot catch.

## Jump to your language

| You are touching | Jump to |
| :--------------- | :------ |
| Rails code, gems, Rakefiles (`.rb`) | [Ruby](#ruby) |
| Frontend behavior (`.js`) | [JavaScript](#javascript) |
| Templates and views (`.erb`, `.html`) | [HTML](#html) |
| Styles (`.scss`, `.css`) | [CSS / SCSS](#css--scss) |

> [!TIP]
> Ruby is the longest section because the codebase is predominantly Ruby. Frontend-only contributors can skip it.

## Running linters

A `.rubocop.yml` lives at the repo root. If your IDE opens only part of the repo:

```bash
rake lint:setup   # Copies lint configs into subdirectories
rake clean        # Removes them again (do not run mid-session)
```

ESLint config files are already in place for JavaScript.

## Project conventions

- **Prefer read-only objects.** Most of the codebase is immutable. Use `attr_reader`. Avoid `attr_writer` and `attr_accessor`. Pass state through initializers.
- **Simpler is better.** If 30 lines can be written in 8, prefer 8.
- **Standard-library errors first.** Use `StandardError`, `ArgumentError`. Only create a new named error if an upper layer branches on it.

## Ruby

Beyond [RuboCop](https://docs.rubocop.org/).

### Syntax and idioms

- `snake_case` for methods and variables.
- Favor functional style where appropriate.
- Use parentheses when they improve clarity.
- Avoid more than 3 levels of nesting.
- `!` not `not`. `&&` not `and`. `||` not `or`.
- `unless` over `!if`.
- `{...}` for single-line blocks, `do..end` for multi-line.
- Omit `return` for trailing values.
- `||=` only when the variable is not already initialized.
- `_` for unused block variables.
- Prefer `map` over `collect`, `find` over `detect`, `select` over `find_all`, `size` over `length`.
- UTF-8 source, 2-space indent, no tabs, no semicolons, end file with a newline.
- No trailing comma on the last element of a hash or array.

### Formatting

Spaces around `=`, `+`, `-`, `*`, `%`, around `{ }`, after `,` `:` `;`. No space after `#!` shebang or inside `[ ]` and `( )`.

```ruby
my_hash = { one: 'el1', two: 'el2' }
my_arr  = [a, b, c]

def my_func(arg: nil)
  if arg != something
    ...
  end
end
```

### Method chains

Align with the dot on subsequent lines:

```ruby
obj
  .compact
  .map { |elmt| ... }
```

### Multiline brackets

Closing bracket on its own line:

```ruby
arr = [
  this = 1,
  that = 2
]
```

### Classes

Order inside a class:

1. `attr_*` declarations
2. `class << self` block
3. `initialize`
4. Public methods
5. `private` (indented one level)

```ruby
class MyClass
  attr_reader :something, :another

  class << self
    def singleton_method
      ...
    end
  end

  def initialize
    ...
  end

  def public_method
    ...
  end

    private

    def my_private_method
      ...
    end
end
```

### Collections

Literal syntax over `%w` / `%i`. Literal initializers over `Array.new` / `Hash.new`.

```ruby
arr = ["one", "two", "three"]
hsh = {}
```

### Exceptions

Use implicit `begin` in methods:

```ruby
def some_method
  ...
rescue Psych::SyntaxError => e
  ...
  raise e
end
```

### Naming

- Avoid `is_` in method names.
- `?` suffix for methods returning a boolean.
- `save` for boolean return, `save!` for exception-raising variant.
- Break up long conditionals into named predicate methods.

```ruby
# Prefer
def some_method
  do_thing if conditions_true?
end

def conditions_true?
  var1 && bool2 && x > y || big % small > 1
end
```

### Comments

Comments are required. Explain **why**, not what. Every class and method gets a brief description at the top.

```javascript
/**
 * Format passed string to snake_case. All characters become lowercase. Existing
 * underscores are unchanged and dashes become underscores. Underscores are added
 * before locations where an uppercase character is followed by a lowercase character.
 */
function snakeCaseWords(str) {
```

## JavaScript

Beyond [ESLint](https://eslint.org/):

- File names use underscores for word separators.
- Variables are `camelCase`, declared with `const` or `let`. Avoid `var`.
- Functions are `camelCase`.

## HTML

- IDs use underscores for word separation (Rails `form_for` convention).

## CSS / SCSS

- SCSS variables are hyphenated and live in `_variables.scss`.
- Class names use hyphens for word separators (Bootstrap convention, used extensively).
- Prefer relative sizes (`em`, `rem`). Pixel values rarely.

---

<p align="center">
  <a href="03-writing-tests.md">← Writing tests</a> ·
  <a href="../../CONTRIBUTING.md">Contributing home</a> ·
  <a href="05-review-and-merge.md">Review and merge →</a>
</p>
