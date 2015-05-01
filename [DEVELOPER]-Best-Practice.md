## Plugin Best Practices ##

Phile's code-base is compact. You're free to use it as you see fit. That's one of the great aspects of Phile. 

Nevertheless you're strongly encouraged to take advantage of events and data passed by events. You should also always prefer methods and attributes provided by the `Phile\Plugin\AbstractPlugin` class. There's a special effort that those facilities stay as stable as possible when developing the Phile core.

For example:

| todo | so instead of 	| do this |  
| ------------------------- | --------------------------------- | ---- |  
| resolve plugin path	| ~~`Utility::resolvePath()`~~	| `$this->getPluginPath()` |
| access the global config	| ~~`Registry::get('Phile_Settings')`~~ 	| `$data['config']` in `config_loaded` event   |
| access and/or manipulate template variables | ~~`Registry::get('templateVars')`~~	| `$data['data']` in `template_engine_registered` event |  
