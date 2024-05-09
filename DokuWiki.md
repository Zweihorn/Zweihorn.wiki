# The DokuWiki wiki engine

**[DokuWiki](https://www.dokuwiki.org/dokuwiki)** is a simple to use and highly versatile [Open Source](https://en.wikipedia.org/wiki/Free_and_open-source_software) [wiki software](https://en.wikipedia.org/wiki/wiki%20software) that doesn't require a database. The original DokuWiki engine is licensed under the [GNU General Public License](http://www.gnu.org/licenses/gpl.html) Version 2.

[This wiki](https://github.com/Zweihorn/Zweihorn/wiki) here obviously is NOT a part of [DokuWiki](http://forum.dokuwiki.org/) and provides just some independent background information which I find useful.

# Changing the DokuWiki Logo

The default `dokuwiki-logo.svg` DokuWiki Logo is provided in the versatile SVG data format. Nevertheless, changing the default [DokuWiki Logo](https://www.dokuwiki.org/logo) might be useful if localizing the DokuWiki engine for one's local needs. This is described sufficiently in principal at that page already as follows:

* [Changing the Logo for the default DokuWiki Template](http://www.dokuwiki.org/template:dokuwiki#changing_the_logo)
* [Changing the Logos for the sprintdoc Template](http://www.dokuwiki.org/template:sprintdoc#logos)

However, not everybody has a logo available out of the box and might even welcome some more basic understanding of the technical background.

## Image Tools for Logos & Icons

The Open Source community provides some excellent tools for establishing and transforming graphical data in almost all image formats and there is some additional explanations on the technical background available, like:
1. [Inkscape](https://inkscape.org/) – A powerful, free design tool
1. [GIMP](https://www.gimp.org/) – The Free & Open Source Image Editor
1. [GraphicsMagick](http://www.graphicsmagick.org/) – Free Image Processing System
1. [RealFaviconGenerator](https://realfavicongenerator.net/) – Favicon Generator. For real.
1. [The one-size-fits-all myth](https://stackoverflow.com/a/48969053) – There is no „one size fits all“ icon.
1. [How to use macOS SIPS to batch resize images](https://havecamerawilltravel.com/macos-sips-batch-resize-images/)

Hope this helps and feel free to use any tools of your choice. Naturally, this short list cannot be exhaustive.

## Transforming Data Formats

The a.m. `dokuwiki-logo.svg` DokuWiki Logo is provided in SVG data format quite appropriately. The [Scalable Vector Graphics (SVG)](https://en.wikipedia.org/wiki/SVG) is an vector image format for defining two-dimensional graphics, providing excellent support for interactivity and animation.

However, there may be the need to provide other graphical data formats for both compatibility and usability reasons. Please read the a.m. [article](https://stackoverflow.com/a/48969053) for background information.

### MS-Windows

Please follow the [GraphicsMagick Windows Installation](http://www.graphicsmagick.org/INSTALL-windows.html) procedure. After successful installation select „Command Prompt“ from the Windows Start menu[^1] and within the window type:

```
gm convert input.gif output.png
```

NOTE: One may consult the article [How to Open Command Prompt (Windows 11, 10, 8, 7, etc.)](https://www.lifewire.com/how-to-open-command-prompt-2618089) if unsure.

Quite similar to the GNU/Linux example described below.


### GNU/Linux

The Debian GNU/Linux package [graphicsmagick](https://packages.debian.org/bookworm/graphicsmagick) provides a set of graphic tools aiming at stability.

```
gm convert input.gif output.png
```

The above command would just transform and copy the `input.gif` GIF to a new `output.png` PNG file. Please be aware of [many more options](http://www.graphicsmagick.org/utilities.html) as GraphicsMagick's _gm_ provides a full suite of utilities for creating, comparing, converting, editing, and displaying image formats.


### Mac OS X / macOS

Transforming several files over a range of graphical data formats is easily supported by help of the CLI[^2] tool _Scriptable Image Processing System (SIPS)_ on Mac OS X / macOS out of the box e.g., as follows:

```
sips -s format png ./*.gif --out mypng-folder
```

NOTE: This operation needs the Command Line Interface (CLI) by help of the Apple Terminal app and please first read the [Terminal User Guide for Mac - Apple Support](https://support.apple.com/guide/terminal/welcome/mac) if unsure.

The above command would collect any GIF files in the working directory i.e. the current folder and would produce a new sub-folder containing the new PNG files in the result of graphical transformation. By help of the command line `man sips` one may read the applicable manual page on Apple Mac OS X / macOS first.


## Legacy

### DokuWiki.org

In the past there was a [text with similar content on DokuWiki](https://www.dokuwiki.org/logo?rev=1714913653) which was established by myself but became shortened occasionally. Please note this shorting finds my full support and complete understanding of the rationale.

As the quite active [DokuWiki developers](https://www.dokuwiki.org/development) and the [DokuWiki Community](https://www.dokuwiki.org/teams:getting_involved) want to streamline their collaborative efforts a too broad background information might look somewhat "off-topic" to them. Thus my extra content was moved here accordingly.

### SVG Data Format

One may open the `dokuwiki-logo.svg` file of the [default DokuWiki Logo](https://www.dokuwiki.org/logo) by help of the Inkscape design tool.  An example picture from the current Inkscape GUI is given below:
![Inkscape example 2024-05-04](https://github.com/Zweihorn/Zweihorn/assets/4863737/80740027-ec53-47ee-9766-a617d7b480db)

Obviously, the a.m. `dokuwiki-logo.svg` DokuWiki Logo was created in an older version of Inkscape (90 DPI) and we may want to make it more compatible with newer versions (96 DPI). Thus „Scaling the whole document – This file contains digital artwork for screen display“ would be the most appropriate option for this document in the current [Inkscape 1.3.2 release](https://inkscape.org/release/inkscape-1.3.2/).

### GIF & PNG

One may recall the former [Unisys and LZW patent enforcement](https://en.wikipedia.org/wiki/GIF#Unisys_and_LZW_patent_enforcement) discussion concerning the legal availability of the GIF data format. Nevertheless, the [Lempel–Ziv–Welch (LZW)](https://en.wikipedia.org/wiki/Lempel%E2%80%93Ziv%E2%80%93Welch) class of lossless data-compression algorithms itself (and consequently GIF) have been free to use since July 2004.

However, the [Portable Network Graphics (PNG)](https://en.wikipedia.org/wiki/PNG) was designed as a replacement for GIF during that time. Please note PNG offers better compression and more features than GIF, with animation being the only significant exception apparently. Nevertheless, a specially crafted GIF like the a.m. dokuwiki-16.gif document can offer an excellent choice and till today is state of the art.


***

[Footnotes now supported in Markdown fields](https://github.blog/changelog/2021-09-30-footnotes-now-supported-in-markdown-fields/) should work but something at GitHub or with my current markdown coding went wrong, obviously. Thus I provided the extra notes above.

[^1]: One may consult the article [How to Open Command Prompt (Windows 11, 10, 8, 7, etc.)](https://www.lifewire.com/how-to-open-command-prompt-2618089) if unsure.

[^2]: This operation needs the Command Line Interface (CLI) by help of the Apple Terminal app and please first read the [Terminal User Guide for Mac - Apple Support](https://support.apple.com/guide/terminal/welcome/mac) if unsure.
