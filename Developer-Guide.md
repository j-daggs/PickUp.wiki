### **Preferred IDE:** [Visual Studio Code](https://code.visualstudio.com/)

### Code Standards and Linting
**[Official Dart Code Standards/Style](https://dart.dev/guides/language/effective-dart/style)**
  * name types using `UpperCamelCase`
  * name packages, directories, and source files using `lowercase_with_underscores`
  * name import prefixes using `lowercase_with_underscores`
  * name other identifiers using `lowerCamelCase`
  * place `dart:` imports before other imports
  * place `package:` imports before relative imports
  * avoid lines longer than 80 characters
  * use curly braces for all flow control statements   
  * use the `dart format` command to replace the whitespace in your program with formatting that follows the Dart guidelines

**[Linting](https://dart.dev/tools/linter-rules)**
  * Flutter has their own Dart lints that we can use. https://github.com/flutter/flutter/blob/master/analysis_options.yaml is the configuration file we can use to update our `analysis_options.yaml` file and VSCode should automatically start using the new rules
  * The `dart analyze` command is another way to use the linter
* add `flutter_lints: ^2.0.1` to `pubspec.yaml` dependencies

**[Documentation](https://dart.dev/guides/language/effective-dart/documentation)**
* format comments like sentences
* don't use block comments for documentation (use `//` not `/*...*/`)
* use `///` doc comments to document members and types
* separate the first sentence of a doc comment into its own paragraph