# MacDown

MacDown is an open source Markdown editor for macOS, released under the MIT License. The author stole the idea from [Chen Luo](https://twitter.com/chenluois)’s [Mou](http://mouapp.com) so that people can make crappy clones.

This repository is an **unofficial community fork** maintained independently from the original MacDown project. It provides an Apple Silicon build for macOS 12 and later. The fork is not affiliated with MacDownApp or the original author.

## Install

[Download the ARM64 build from GitHub Releases](https://github.com/zadyd/macdown/releases). The archive is ad-hoc signed and is not notarized. On first launch, Control-click the app, choose **Open**, and confirm the macOS prompt. If macOS blocks the app, use **System Settings → Privacy & Security → Open Anyway** after the first attempt.

The SHA-256 checksum for each release archive is listed in the attached `SHA256SUMS.txt` file. Verify it from Terminal with `shasum -a 256 -c SHA256SUMS.txt` from the directory containing both files.

The **Check for Updates…** menu opens this fork's Releases page. It does not install updates automatically.

## Apple Silicon community build

The distributed application is built for `arm64` and requires macOS 12 or later. It does not include Intel support. Its bundle identifier is `com.zadyd.macdown`, so it can be installed alongside the original app. Source changes and release notes are published in this fork.

Builds made from this repository are community builds. Please report fork-specific issues in the [fork issue tracker](https://github.com/zadyd/macdown/issues).

## Screenshot

![screenshot](assets/screenshot.png)

## License

MacDown is released under the terms of MIT License. You may find the content of the license [here](http://opensource.org/licenses/MIT), or inside the `LICENSE` directory.

You may find full text of licenses about third-party components in the `LICENSE` directory, or the **About MacDown** panel in the application.

The following editor themes and CSS files are extracted from [Mou](http://mouapp.com), courtesy of Chen Luo:

* Mou Fresh Air
* Mou Fresh Air+
* Mou Night
* Mou Night+
* Mou Paper
* Mou Paper+
* Tomorrow
* Tomorrow Blue
* Tomorrow+
* Writer
* Writer+
* Clearness
* Clearness Dark
* GitHub
* GitHub2

## Development

### Requirements

If you wish to build MacDown yourself, you will need the following components/tools:

* macOS 12 or later
* Xcode 14 or later
* Git
* Ruby 3.3 or later and [Bundler](http://bundler.io)
* CocoaPods 1.17 or later

### Environment Setup

After cloning the repository, run the following commands inside the repository root (directory containing this `README.md` file):

    git submodule update --init
    bundle install
    bundle exec pod install
    make -C Dependency/peg-markdown-highlight

Then build the app with:

    xcodebuild -workspace MacDown.xcworkspace -scheme MacDown -configuration Release -sdk macosx ARCHS=arm64 MACOSX_DEPLOYMENT_TARGET=12.0 CODE_SIGN_IDENTITY=- CODE_SIGNING_REQUIRED=NO build

The generated application will be in Xcode's build products directory. Building from source does not notarize the app.

### Translation

Please help translation on [Transifex](https://www.transifex.com/macdown/macdown/).

![Transifex translation percentage](https://www.transifex.com/projects/p/macdown/resource/macdownxliff/chart/image_png/)

## Discussion

[![Gitter](https://badges.gitter.im/Join%20Chat.svg)](https://gitter.im/MacDownApp/macdown)

Join our [Gitter channel](https://gitter.im/MacDownApp/macdown) if you have any problems with MacDown. Any suggestions are welcomed, too!

For this community build, please [file an issue in this fork](https://github.com/zadyd/macdown/issues/new). For issues in the original project, use the [upstream issue tracker](https://github.com/MacDownApp/macdown/issues).

MacDown depends a lot on other open source projects, such as [Hoedown](https://github.com/hoedown/hoedown) for Markdown-to-HTML rendering, [Prism](http://prismjs.com) for syntax highlighting (in code blocks), and [PEG Markdown Highlight](https://github.com/ali-rantakari/peg-markdown-highlight) for editor highlighting. If you find problems when using those particular features, you can also consider reporting them directly to upstream projects as well as to MacDown’s issue tracker. I will do what I can if you report it here, but sometimes it can be more beneficial to interact with them directly.

## Tipping

If you find MacDown suitable for your needs, please consider [giving me a tip through PayPal](http://macdown.uranusjr.com/faq/#donation). Or, if you prefer to buy me a drink *personally* instead, just [send me a tweet](https://twitter.com/uranusjr) when you visit [Taipei, Taiwan](http://en.wikipedia.org/wiki/Taipei), where I live. I look forward to meeting you!

