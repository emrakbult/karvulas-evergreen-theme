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

Karvulas Evergreen Light uses dedicated syntax palettes for individual languages. Forest green leads key syntax roles across the palettes. Markdown Preview uses the same heading colors and adjusts code colors for its mint background.

- **Avalonia XAML (AXAML) and XML:** Green elements, deep green namespace prefixes, blue attributes and entities, cyan values, and slate punctuation
- **C#:** Forest green for declarations and types, deep green for modifiers and namespaces, brick red for control flow, blue for methods, cyan for text literals, gold for numeric and boolean types and values, and slate for operators and punctuation
- **C and C++:** Green declarations, types and templates, deep green modifiers and preprocessor directives, blue functions and macros, brick red control flow, cyan strings, gold literals, and slate operators and punctuation. Includes semantic colors for IntelliSense and clangd
- **Rust:** Forest green for declarations and types, deep green for modifiers and modules, brick red for control flow, blue for functions and macros, cyan for strings and lifetimes, gold for numbers and booleans, and slate for operators and punctuation
- **Kotlin:** Green declarations and types, deep green annotations and imports, brick red control flow, blue functions, cyan strings, gold numbers and constants, and slate operators and punctuation
- **Python:** Green declarations and types, deep green imports and decorators, brick red control flow, blue functions, cyan text, and gold built-in types and constants
- **JavaScript:** Green declarations and classes, deep green module keywords and modifiers, brick red control flow, blue calls, cyan text, and gold literals
- **TypeScript / TSX:** The JavaScript palette extends to green types, interfaces and enums, plus distinct colors for JSX tags, components and attributes
- **HTML:** Green elements, blue attributes and entities, cyan values, gold doctype declarations, and slate punctuation
- **CSS:** Green selectors and properties, blue functions and pseudo selectors, brick red conditional at-rules, cyan colors and strings, and gold numbers and units
- **JSON / JSONC:** Green keys, cyan strings, gold numbers and constants, blue escapes, and slate punctuation
- **TOML:** Green keys, deep green table names, cyan text, gold numbers, booleans and dates, and slate punctuation. Taplo semantic keys match the source colors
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
