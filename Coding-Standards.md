# Here are the coding standards that we followed whilst creating this application:
## [ESLint Coding Standards](https://www.bigbinary.com/blog/enhance-code-quality-and-performance-with-eslint):
### Here are some General Guidelines:

#### <b> Guidelines: <b> <br>

- Use meaningful variable and function names.
- Write self-documenting code.
- Limit line length to improve readability (commonly 80-100 characters per line).
- Use comments to explain complex logic or non-obvious code.
- Avoid overly complex code structures.
#### <b> Formatting: <b> <br>
- Use consistent indentation (spaces or tabs).
- Enforce consistent line endings (LF or CRLF).
- Use single or double quotes consistently for strings.
- Always terminate statements with semicolons.
#### <b> Syntax <b> <br>
- Use strict equality (===) and inequality (!==) operators.
- Avoid eval() and with statements.
- Prefer const and let over var for variable declarations.
- Use arrow functions (() => {}) for anonymous functions.
- Avoid unnecessary type coercions.
#### <b> Errors and Warnings <b> <br>
- Enable ESLint's recommended ruleset (eslint:recommended).
- Address all ESLint errors and warnings before committing code.
- Configure ESLint rules based on project requirements and coding standards.


## [Pylint Coding Standards](https://pylint.pycqa.org/en/1.6.0/tutorial.html):
### Here are some General Guidelines:

#### Guidelines
- Use meaningful variable and function names.
- Write clear, concise, and self-documenting code.
- Limit line length to improve readability (commonly 80-100 characters per line).
- Use comments to explain complex logic or non-obvious code segments.
- Avoid overly complex code structures.
#### Formatting
- Use consistent indentation (spaces or tabs).
- Enforce consistent line endings (LF or CRLF).
- Follow Python's official style guide (PEP 8) for formatting conventions.
- Ensure each file has a proper docstring describing its purpose and contents.
#### Syntax
- Use snake_case for variable names, function names, and module names.
- Follow PEP 8 naming conventions for classes and constants.
- Prefer list comprehensions and generator expressions over traditional loops where appropriate.
- Use context managers (with statement) for resource management.
#### Errors and Warnings
- Enable Pylint's recommended ruleset (pylint:recommended).
- Address all Pylint errors and warnings before committing code.
- Customize Pylint rules based on project requirements and coding standards.

## [Stylelint Coding Standards](https://stylelint.io/developer-guide/rules/):
### Here are some General Guidelines:

#### Guidelines
- Use meaningful class and identifier names.
- Write modular, reusable, and maintainable CSS/Sass code.
- Use comments to provide context and explanations for complex styles or selectors.
- Avoid excessive nesting and specificity.
#### Formatting
- Use consistent indentation (tabs or spaces) and line breaks.
- Maintain consistent spacing around selectors, properties, and values.
- Use single or double quotes consistently for strings.
- Limit line length to improve readability (commonly 80 characters per line).
#### Syntax
- Use lowercase letters for all CSS properties and values.
- Prefer shorthand properties where applicable (e.g., margin, padding, background).
- Use vendor prefixes when necessary for cross-browser compatibility.
- Avoid using !important except in rare cases where overriding is absolutely necessary.
#### Errors and Warnings
- Enable Stylelint's recommended ruleset (stylelint-config-standard).
- Address all Stylelint errors and warnings before committing stylesheets.
- Customize Stylelint rules based on project requirements and coding standards.