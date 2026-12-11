# Panda Touch UI Translation

This page is specifically for users looking to assist with translation into different languages. If you are looking for different languages to use with your Panda Touch UI then please look for the relevant IMG file (each IMG contains a different language).

Download the firmware `.bin` and your preferred language `.img` from the same [GitHub Release](https://github.com/bigtreetech/PandaTouch/releases). See the [firmware update instructions](../Firmware/readme.md) for installation details.

If you would like to help by translating the Panda Touch UI into your native language then please follow the steps below:

1. Create a fork of this repo.
2. Create your own branch on your fork.
3. Check your branch out locally.
4. Add this repo as an upstream source for your fork.
5. Create a new folder within this folder that uses the naming format "<2 char language ISO code>-<2 char country ISO code>".

   - You can find the two character language ISO code on this wikipedia page under the 'Set 1' column: https://en.wikipedia.org/wiki/List_of_ISO_639_language_codes
   - You can find the two character country ISO code on this wikipedia page under the 'Alpha-2' column: https://en.wikipedia.org/wiki/List_of_ISO_3166_country_codes
   - If your language is not country specific then don't worry about adding a country code. Languages like English have variations in spelling and grammar between UK and US variants and in such cases, a country code would be useful.

6. Use the [en-GB file](en-GB.yml) as the master file and then translate the phrases contained therein into your local language. For an existing language, update its current file and keep translations that do not need changes.
7. Change the first level key within the yml file to reflect the language and country code that you have translated into. For example, en-GB becomes en-US in the sample file.
8. Ensure that your translated file is named according to your language and country code (use country code only if applicable).
9. If you have any questions about the original meaning of a phrase then please post them here: https://github.com/bigtreetech/PandaTouch/issues/82
10. The GitHub Actions workflow parses the YAML files once a pull request is initiated. If parsing errors are reported, fix them, update the PR with a new commit, and check the result again. Parsing alone does not confirm that all keys, values, or on-screen text are correct. To expedite this process we recommend doing the following:

    - **a.** Use VS Code as your editor.
    - **b.** Ensure that you use two spaces (0x20) as your indentation characters for the YAML file. Do not use tabs or any other type of character.
    - **c.** Run your YAML file through an online validator such as https://yamlchecker.com/. Note that even these validators can miss the incorrect use of indentation characters so this is worth double checking in your editor.
    - **d.** You can also use the [online tool](https://ptimgtool.bttwiki.com) to check your file before committing. If generation fails, check the input file and the tool's requirements. Confirm that the tool supports your firmware version before using its output.
    - **e.** Keep keys and printf placeholders such as `%d` and `%s` in template order. Preserve formatting controls such as `\n` and `#ff0000 ...#`, and save the file as UTF-8.

11. Once the translation is complete, commit your changes to your fork and then create a PR to this repo.

Once the PR is accepted, we will generate an IMG file and publish it with the appropriate firmware release on [GitHub Releases](https://github.com/bigtreetech/PandaTouch/releases) for others to use. You can also generate your own IMG file online using the [online tool](https://ptimgtool.bttwiki.com).

If you struggle to use the git forking workflow but would still like to contribute a translation then please feel free to attach your translation to a comment in this thread: https://github.com/bigtreetech/PandaTouch/issues/82

As we make product updates, it is likely that more fields will become available for translation. Please keep new fields in English until they receive a translation update.

Printing screensaver font packages are separate from UI language IMG files. For firmware releases that support them, request additional languages or characters through [GitHub Issues](https://github.com/bigtreetech/PandaTouch/issues/new).

Thanks to all those who contribute translations.
