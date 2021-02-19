Welcome to the vscode-language-sample wiki!

## Right-to-left scripts

We want to provide a straightforward way for users to work with right-to-left (RTL) scripts, such as Arabic.  Unfortunately Visual Studio Code doesn't natively support them, as reported several times:

* [Issue with most of the discussion](https://github.com/microsoft/vscode/issues/11770)
* [Similar issue with discussion of possible solution](https://github.com/microsoft/vscode/issues/86667)
* [Another related issue which is in backlog of the developers](https://github.com/microsoft/vscode/issues/83365)

If proper support for RTL scripts was included in Visual Studio Code, there would basically be nothing for us to do in this regard.  However we need to work around this limitation.  One way to do it is to show the Arabic translation of the text in a separate pane, using [webviews](https://code.visualstudio.com/api/extension-guides/webview), similar to how the default Markdown extension shows the preview of the text, see below for further details.

## Webview investigations

We looked at the Markdown preview functionality which is built into VS code.

- The Markdown extension seems to be split in two: markdown-basic has, well, basic stuff, and [markdown-language-features](https://github.com/microsoft/vscode/tree/master/extensions/markdown-language-features) has all the webview stuff.
- The latter seems to be pretty generic? Or at least the general structure could be replicated, even if not inheriting from the code directly.
- Commands can be defined in a [separate class](https://github.com/microsoft/vscode/blob/ff1887be3e07b5d16760376106d6234cad5356a6/extensions/markdown-language-features/src/commands/refreshPreview.ts#L10)...
- ...and then registered by [instantiating that class](https://github.com/microsoft/vscode/blob/master/extensions/markdown-language-features/src/extension.ts#L69)
- A command to refresh the webview goes through several layers of managers, collections etc, until eventually it calls a method in a [content provider class](https://github.com/microsoft/vscode/blob/ff1887be3e07b5d16760376106d6234cad5356a6/extensions/markdown-language-features/src/features/previewContentProvider.ts#L51).
- There is [a check so that the webview is not rendered needlessly](https://github.com/microsoft/vscode/blob/d1280418d7276fb4f950c8caf75b3493a6dfec77/extensions/markdown-language-features/src/features/preview.ts#L267) (through a concept of versions).
- All of this is done in Typescript, without embedding a Javascript script (or at least [the script that is embedded](https://github.com/microsoft/vscode/blob/master/extensions/markdown-language-features/media/pre.js) does not seem relevant).
- We think that the preview is automatically refreshed by [listening to changes in the underlying document](https://github.com/microsoft/vscode/blob/d1280418d7276fb4f950c8caf75b3493a6dfec77/extensions/markdown-language-features/src/features/preview.ts#L153).