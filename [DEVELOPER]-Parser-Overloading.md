You can replace the markdown parser with an own parser, if you like.
This works by overloading the default parser with a plugin. To show you, how easy it is, take a look at the [Sundown-Parser-Plugin](https://github.com/PhileCMS/Sundown-Parser-Plugin).

To replace the parser, you need only one line of code to register a new parser:

`\Phile\ServiceLocator::registerService('Phile_Parser', new \Phile\Parser\Sundown($this->settings));`