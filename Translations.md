# Help translate

Translations for MO2 Batch Plugin Cleaner are welcome.

## Contributions

- Russian translation by subirs.
- The starter catalogs include AI-generated example translations for OK, Cancel, and Stop. They may be inaccurate, so please review them.

## Get the translation file

1. Download the [latest published release](https://github.com/tkoopman/MO2-Batch-Plugin-Cleaner/releases/latest) and extract its archive outside your MO2 installation.
2. In the extracted files, open the `translations` folder and choose the `.ts` file matching your MO2 language. For example, Russian uses `mo2_batch_plugin_cleaner_ru.ts`.
3. If there is no catalog for your language, contact me so a catalog can be prepared with the current source strings and the correct locale code.

Note: MO2 must support the language you are translating for, as we use its language setting.

## Translate with Qt Linguist

You can use other tools that support the Qt `.ts` format but these instructions are based on it.

1. Install [Qt Linguist](https://download.qt.io/linguist_releases/). Qt's [translator guide](https://doc.qt.io/qt-6/linguist-translators.html) and guide to [translating strings](https://doc.qt.io/qt-6/linguist-translating-strings.html) explain the tool.
2. Open the matching `.ts` file. Use the context and source text to understand where each string appears.
3. Enter your translation and mark it finished. Leave anything you do not want to translate blank or unfinished; MO2 will show the English source text for those entries.
4. Preserve placeholders such as `{plugin}`, `{name}`, or `{error}` exactly, including their braces and spelling. You may move them to a different position to fit your language; the plugin replaces them with values at runtime.
5. Save the `.ts` file.

Please translate in context and review translations before marking them finished. It is fine to leave uncertain strings unfinished.

## Test in MO2 (optional)

1. In Qt Linguist, use **File > Release** to create a compiled `.qm` file. Qt documents that only finished translations are included in the `.qm`.
2. The output should be named like the source file, for example `mo2_batch_plugin_cleaner_ru.qm`. Copy it to the `translations` folder in your MO2 installation.
3. Make sure MO2 is using the matching language, then check the plugin.

If you need to update the plugin for testing, close MO2 and replace its `plugins/mo2_batch_plugin_cleaner` folder with the folder from the latest release archive. You can skip this if you already have that release installed.

## Send your translation

Send the completed `.ts` file to me or submit it as a [pull request](https://github.com/tkoopman/MO2-Batch-Plugin-Cleaner/pulls). The `.qm` file is not needed for submission; I will generate it from the `.ts` file. If others helped with the translation, include their names so they can be credited.
