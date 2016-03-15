Activities are a new layer coming to Asterisk-Java 2.0.

Traditionally when communicating with Asterisk you sent Actions and received Events and responses.
These raw asterisk tools allow fantastic control over Asterisk but they are complicated and often counter intuitive.

The aim of Activities is to hide the details behind Actions and Events and make working with Asterisk simple and intuitive.

So what's the catch?
There is only one, you need a fastagi entry point in your dial plan for Activities to manage some of the complexity. The fastagi entry point doesn't need to interact with your existing dialplan and can be stashed away in a context all of its own. Activities will use the fastagi entry point when required to manage some of the more complex activities but otherwise you can just forget about it.

So lets start of with a comparison between dialing with raw Actions and Events and using an Activity.

