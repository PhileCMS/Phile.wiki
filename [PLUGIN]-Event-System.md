# The Event System

## The Basics ##

One of the main feature of Phile is new event system, which replace the hook system of pico.

In the core Phile triggers a lot of events, and for every event you can register your plugin to get informed. Depending on the event data is passed along an can be manipulated by the plugin. 

You can find a list of all triggered events on the startpage of the demo pages after installing Phile.

The easiest way to subscribe to events is using the `$events` property in your plugin:

```php
class Plugin extends \Phile\Plugin\AbstractPlugin {

	protected $events = ['after_load_content' => 'doStuff'];

	protected doStuff($eventData) { 
		// do something
	}
}
```

That's it. Now when the `after_load_content` event happens `doStuff()` is called.

## Choosing the Right Event ##

The two major stages in Phile are:

1. bootstrap the environment (load configs, load plugins, populate services, …)
2. process request into response (evaluate incoming request, find content, render content, serve response, …) 

Plug-ins should consider in which phase they are doing what. As a rule of thumb:

If a plugin *provides facilities* to the core (e.g. implements a  ServiceLocator), then it probably wants to register its functionality during the bootstrap stage (e.g. `plugins_loaded` event). The bootstrap phase *should not create or send output*.

The more common case is that a plugin *requires facilities* from the core (current page, template engine) to *create or manipulate output*. This  should be done in events during the processing phase.
