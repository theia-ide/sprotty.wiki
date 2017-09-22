# Browsers and Compatibility

This page lists all measures we have to take to maintain compatibility to a large set of browsers.
It always is a good idea to update to the latest version if possible.

## Chrome
Our reference browser. Used during development and therefore well tested. Pretty fast.

## Safari
Works, but performance is well behind Chrome.

## Firefox
Well tested, but performance is a bit behind Chrome.
Workarounds in Code:
- `FocusFixDecorator` in order to react to key events, the SVG element needs to have a `tabindex`

## Microsoft Edge
Workarounds in Code
- use `Element#parentNode` instead of `Element#parentElement` to traverse DOM (the latter returns `null` for SVG elements)
- use `Element#childNodes` instead of `Element#children` to traverse DOM (the latter returns `null` for SVG elements)
- doesn't support CSS property `dominant-baseline` on `text` elements ([link](https://msdn.microsoft.com/en-us/library/gg558060(v=vs.85).aspx)). We therefore need to apply a layout to center text vertically, e.g. for the icon in the class diagram example.
- ~~~imported CSS stylesheets are not listed in `document.styleSheets` but in the non-standard `styleSheet.imports` of the importer.~~~

Polyfills:
- `dom4` to add `classList` to `SVGElements`

## Microsoft IE11
We have to support this as it is the only _current_ browser back-end that works in SWT's browser widget on windows.

Compilation:
- `es5` target in `tsconfig.json`

Workarounds in Code:
- all from MS Edge

Polyfills:
- `core-js` to shim ES6 features
- all from MS Edge

## Eclipse

### Windows
Eclipse's Internal Web browser uses Microsoft IE on Windows.
Bug:
- If the language in the internet options of IE is German, SVG export will produce numbers with comma as decimal delimiter instead of a dot. These SVGs are broken. See this [bug](https://bugs.eclipse.org/bugs/show_bug.cgi?id=522573).

### Other platforms
No issues yet

