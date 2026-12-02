# Karvulas Evergreen Theme

An evergreen-inspired light theme for Visual Studio Code with dedicated language palettes.

Available theme:

- **Karvulas Evergreen Light:** White and soft slate surfaces, evergreen accents, and colorful syntax tuned for a light editor

## Highlights

- Coordinated editor, panel, sidebar, and Activity Bar surfaces
- Evergreen accents with soft borders, separators, and selection states
- Matching menus, notifications, hovers, IntelliSense, and Command Palette
- A custom terminal ANSI palette for the light theme
- Markdown Preview styles for headings and syntax-highlighted code blocks

## Language Support

Karvulas Evergreen Light uses dedicated syntax palettes for individual languages. Vivid green leads declarations and keys, deep green distinguishes modifiers, red marks control flow, and orange highlights numeric and boolean values. Markdown Preview uses the same heading colors and adjusts code colors for its mint background.

- **Avalonia XAML (AXAML) and XML:** Green elements, deep green namespace prefixes, blue attributes and entities, cyan values, and slate punctuation
- **XAML:** The XML palette extends to green markup extension names such as `Binding` and `StaticResource`, blue argument names, and slate braces
- **C#:** Green declaration keywords and types, deep green modifiers, red control flow and namespace names, blue methods, cyan text, orange numeric and boolean types and values, and slate punctuation
- **C and C++:** Green declarations, types and templates, deep green modifiers, red control flow and namespace names, blue functions and macros, cyan strings, orange literals, and slate punctuation. Includes semantic colors for IntelliSense and clangd
- **Rust:** Green declarations and types, deep green modifiers, red control flow and module names, blue functions and macros, cyan strings and lifetimes, orange numbers and booleans, and slate punctuation
- **Kotlin:** Green declarations, types and import keywords, deep green modifiers, red control flow and package names, blue functions, cyan strings, orange numbers and constants, and slate punctuation
- **Python:** Green declarations, types and import keywords, green decorators, red control flow and semantic module names, blue functions, cyan text, and orange built-in types and constants
- **JavaScript:** Green declarations, classes and module keywords, deep green modifiers, red control flow, blue calls, cyan text, and orange literals
- **TypeScript / TSX:** The JavaScript palette extends to green types, interfaces and enums, plus distinct colors for JSX tags, components and attributes
- **HTML:** Green elements, blue attributes and entities, cyan values, gold doctype declarations, and slate punctuation
- **CSS:** Green selectors and properties, blue functions and pseudo selectors, red conditional at-rules, cyan colors and strings, and orange numbers and units
- **JSON / JSONC:** Green keys, cyan strings, orange numbers and constants, blue escapes, and slate punctuation
- **YAML:** Green keys, cyan strings and block scalars, orange numbers and constants, coordinated anchors and aliases, and slate separators
- **TOML:** Green keys, darker green table names, cyan text, orange numbers, booleans and dates, and slate punctuation. Taplo semantic keys match the source colors
- **Dotenv:** Green variable names, cyan values, blue substitutions, orange numeric and boolean values, and slate separators in `.env` and `.env.*` files
- **CSV:** Five repeating column colors with matching headers and values and quiet slate separators
- **Markdown:** Graduated green headings, green list markers and table pipes, gold inline code, blue links, and slate punctuation
- **Other languages:** Quoted strings use the shared cyan color; other text uses the theme's base colors until a dedicated palette is added

TOML syntax highlighting is included for `.toml`, `Cargo.lock`, and `uv.lock` files. **Even Better TOML** (Taplo) is optional for validation, completion, and formatting; its semantic key colors also match the theme.

Kotlin syntax colors use a language extension such as [Kotlin by JetBrains](https://marketplace.visualstudio.com/items?itemName=jetbrains.kotlin-server).

## Installation

1. Open the **Extensions** view in Visual Studio Code.
2. Search the Visual Studio Marketplace for **Karvulas Evergreen Theme** by **Karvulas**.
3. Select **Install**.
4. Open **Preferences: Color Theme** and choose **Karvulas Evergreen Light**.

## Feedback

Found an issue or have a suggestion? Open an issue on the [GitHub repository](https://github.com/emrakbult/karvulas-evergreen-theme/issues).

## License

Karvulas Evergreen Theme is available under the [MIT License](LICENSE).

The bundled TOML grammar is from Taplo; see [third-party notices](THIRD_PARTY_NOTICES.md).
