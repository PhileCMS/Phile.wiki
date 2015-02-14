please write down any kind of feature you are missing. any people can vote for a feature, simply add a +1 or increase counter for the feature. If you will start working on an feature, please move the feature into the "features in progress" section and link your github profile, to make it possible to contact you.

## Ideas for features
* search posts functions built in
* more documentation :) +4  
 But actually, `documentation` is very "general" concept. I propose to clarify it:
 * doc about cache system (how it works(idea), how long cache lives, which kinds are available)
 * doc about available Utills/snippets, like `\Phile\Utills` and so on
 * may be, how Phile works (concept, usefull for plugin/core-developers)
 * other docs

* better navigation concept: e.g. multi level navigations, navigation templates +3
* not a *feature*, but perhaps replace the masterfile README.MD with something less Pico-comparative. Phile can stand on its own (with attribution, of course.)
 * maybe I don't understand you, but the README.md file is for github
* a "PhileCMS-announce" mailing list that announces new releases as they become available

## Approved features

## features in progress

## features done
* code refactoring: rework the plugin handling and hooking system [@NeoBlack](https://github.com/NeoBlack/)
* optimize performance: e.g. do not parse content in get_pages call [@NeoBlack](https://github.com/NeoBlack/)
* code refactoring: build model and repository classes for objects like pages [@NeoBlack](https://github.com/NeoBlack/)
* code refactoring: code cleanup for Pico::__construct() split of in some init methods [@NeoBlack](https://github.com/NeoBlack/)
* code refactoring: use a registry pattern instead of "passing by reference" e.g. for template engine [@NeoBlack](https://github.com/NeoBlack/)
* multiple column/block support see https://github.com/NeoBlack/Pico/tree/feature/multiColumnSupport [@NeoBlack](https://github.com/NeoBlack/) **this is done by template engines**
* optimize performance: use singleton classes for objects like a page [@NeoBlack](https://github.com/NeoBlack/)
* allow Markdown configuration. e.g set in config (DONE, parse can be replaced by plugin and the config can be overwritten)
