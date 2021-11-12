## All available commands
* generate {path to settings file} - First call generate files for each language in localization_utils_settings.json, other calls updates hash for each localization file and add keys from original language.
* debug_build {path to settings file} {output path} - Create Localization.dll file for debug builds. You can pass alternative output path in second parameter.
* release_build {path to settings file} {output path} - Create Localization.dll file for release builds. You can pass alternative output path in second parameter.