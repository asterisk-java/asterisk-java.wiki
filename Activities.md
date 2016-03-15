Activities are a new layer coming to Asterisk-Java 2.0.

Traditionally when communicating with Asterisk you sent Actions and received Events and responses.
These raw asterisk tools allow fantastic control over Asterisk but they are complicated and often counter intuitive.

The aim of Activities is to hide the details behind Actions and Events and make working with Asterisk simple and intuitive.

So what's the catch?
There is only one, you need a fastagi entry point in your dial plan for Activities to manage some of the complexity. The fastagi entry point doesn't need to interact with your existing dialplan and can be stashed away in a context all of its own. Activities will use the fastagi entry point when required to manage some of the more complex activities but otherwise you can just forget about it.

So lets start of with a comparison between dialing with raw Actions and Events and using an Activity.

So this is how you dial using raw Asterisk Actions and events. Its worth noting that this example isn't complete as it gives you no way of cancelling the dial.

        ManagerConnection managerConnection = factory.createManagerConnection();
        // connect to Asterisk and log in
        managerConnection.login();

        OriginateAction originateAction;
        ManagerResponse originateResponse;

        originateAction = new OriginateAction();
        originateAction.setChannel("SIP/John");
        originateAction.setContext("default");
        originateAction.setExten("1300");
        originateAction.setPriority(new Integer(1));
        originateAction.setTimeout(new Integer(30000));

        // send the originate action (e.g. dial extension 1300) and wait for a maximum of 30 seconds 
        // for Asterisk to send a reply
        originateResponse = managerConnection.sendAction(originateAction, 30000);

        // print out whether the originate succeeded or not
        System.out.println(originateResponse.getResponse());

        // and finally log off and disconnect
        managerConnection.logoff();


Now lets compare the above incomplete example with an Activity


    iPBX pbx = PBXFactory.getActivePBX();

    iEndPoint from = pbx.buildEndPoint("100", Tech.SIP);
    iCallerID fromCLID = pbx.buildCallerID("8320 8100", "Noojee Telephony");
    
    iEndPoint to = pbx.buildEndPoint("555 1234", Tech.SIP);
    iCallerID toCLID = pbx.buildCallerID("555 1234", "Person I'm calling");
    
    
    // Dial 555 1234 from extension 100.
    iDialActivity dial = pbx.dial(null, to, toCLID, from, fromCLID);

    // The channel is now up but the remote end may not have answered as yet.

    // if you want to cancel (hangup the dial) even before it is answered.
    dial.markCancelled();

    // or wait for the call to be answered
    iCall call = dial.getNewCall();

    // Now hangup the call
    pbx.hangup(call.getLocalChannel());


The above code uses an 'synchronise' version of the iPBX.dial method. Each activity can be called synchronously or asynchronously. In real applications you would normally use the async version more examples later.

You probably notice a few unfamiliar classes and interfaces in the above example:
*iEndPoint
*iCall
*iChannel

Along with activities we have introduce a set of classes and interfaces that are designed to better encapsulate a number of key entities in asterisk java.

Traditionally 'channels' have been passed around as strings such as 'sip/100' the problem with this is that we can't take advantage of Java's type checking and we end up having lots of duplicated string manipulation logic for channels.
In many cases the asterisk-java events actually confuse channels and endpoints which makes it easy to mis-use the interfaces.

For clarity:

Channel - is an entity representing part of a call. A connected call is normally composed of two channels.
EndPoint - is a dial target such as an extension number or a phone number.

The iChannel and iEndPoint interface remove these difficulties as well as delivering a collection of useful methods that can be performed on each of these interfaces.

The second problem with passing channels with strings is that channels can be renamed during the life of a call.  Many asterisk-java applications fail to recognize that channels can be renamed (unless you us sjSIP). Renames are temporary states that a channel goes through (during actions like transfers) but if you try to perform an operation on a channel whilst it is being renamed your action will fail.
To fix this problem Activites actually use a ChannelProxy class which wraps the actual Channel class. When you receive an iChannel as the result you are actually receiving an ChannelProxy which then wraps the Channel. The power of the ChannelProxy is that it manages the Channel through any rename events so that you can always be certain that if you manipulate a channel your action will actually succeed even if a rename is in progress.

