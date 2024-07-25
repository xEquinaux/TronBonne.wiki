Welcome to the TronBonne wiki!

Inherit your main DLL page with the ``ChatInterface`` class. Be sure to add in an ``ApiVersion`` attribute to your class. It needs to be ``Version(0, 1)`` to be loaded. This requires the ``twitchbot`` DLL found here: https://github.com/xEquinaux/twitchbot.

The ``Load`` method is the first method run. It preempts all the Monogame logic and is there for validation. It will output a status message into the console.

``LoadContent`` is the next method that is run in the sequence.

``Initialize`` is loaded once inside the main Monogame ``Update`` method for doing things like variable properties that need to be run post-constructors.

Everything else should be what it looks like--or rather 'It's spelled how it sounds'.