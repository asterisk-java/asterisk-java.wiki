Activities are a new layer coming to Asterisk-Java 2.0.

Development of Activities is still a work in progress and so the final API is likely to change.

We are really looking for feedback on cleaning up the API and additional testing.
We are currently using a subset of the Activities in a production environment but there are some activities that we rarely use and as such are poorly tested. We need more help with testing as well as work to flesh out the set of Activities on offer.

Whilst there is a chunk of work todo Activities already make working with Asterisk a pleasant experience rather than the night mare it can be.

So come and help us we need:

    *Unit test
    *Improved documentation
    *Cleanup of the API
    *Additional activities identified and implemented.
    *Better model for naming/organising Channel operands.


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


        PBX pbx = PBXFactory.getActivePBX();

        // The trunk MUST match the section header (e.g. [default]) that appears
        // in your /etc/asterisk/sip.d file (assuming you are using a SIP trunk).
        // The trunk is used to select which SIP trunk to dial through.
        Trunk trunk = pbx.buildTrunk("default");

        // We are going to dial from extension 100
        EndPoint from = pbx.buildEndPoint(TechType.SIP, "100");
        // The caller ID to show on extension 100.
        CallerID fromCallerID = pbx.buildCallerID("100", "My Phone");

        // The caller ID to display on the called parties phone
        CallerID toCallerID = pbx.buildCallerID("83208100", "Asterisk Java is calling");
        // The party we are going to call.
        EndPoint to = pbx.buildEndPoint(TechType.SIP, trunk, "5551234");

        // Trunk is currently ignored so set to null
        // The call is dialed and only returns when the call comes up (it
        // doesn't wait for the remote end to answer).
        DialActivity dial = pbx.dial(from, fromCallerID, to, toCallerID);

        Call call = dial.getNewCall();
		
		 // leave the call up for 20 seconds so we can play        
        Thread.sleep(20000);

        pbx.hangup(call);


The above code uses a 'synchronise' version of the iPBX.dial method. Each activity can be called synchronously or asynchronously. In real applications you would normally use the async version, more examples later.

You probably notice a few unfamiliar classes and interfaces in the above example:
*EndPoint
*Call
*Channel
*Trunk

Along with activities we have introduce a set of classes and interfaces that are designed to better encapsulate a number of key entities in asterisk java.

Traditionally 'channels' have been passed around as strings such as 'sip/100'. The problem with this method is that we can't take advantage of Java's type checking and we end up having lots of duplicated string manipulation logic for channels.
In many cases the asterisk-java events actually confuse channels and endpoints which makes it easy to mis-use the interfaces.

For clarity:

Channel - is an entity representing part of a call. A connected call is normally composed of two channels.
EndPoint - is a dial target such as an extension number or a phone number.

The Channel and EndPoint interface remove these difficulties as well as delivering a collection of useful methods that can be performed on each of these interfaces.

The second problem with passing channels with strings is that channels can be renamed during the life of a call.  Many asterisk-java applications fail to recognize that channels can be renamed (unless you us sjSIP). Renames are temporary states that a channel goes through (during actions like transfers) but if you try to perform an operation on a channel whilst it is being renamed your action will fail.
To fix this problem Activities actually use a ChannelProxy class which wraps the actual ChannelImpl class. When you receive a Channel you are actually receiving an ChannelProxy which then wraps the ChannelImpl. The power of the ChannelProxy is that it manages the underlying Asterisk channel through any rename events so that you can always be certain that if you manipulate a Channel your action will actually succeed even if a rename is in progress.

So now that we can easily dial a number and get an 'Call' object back, lets do some interesting things to the call.

    // Need to get the list of channels that make up a call?
    // Remember that a call could be a conference call so it could have three or more channels.
    List<Channel> channels = call.getChannels();

    // Lets do a blind transfer of the call.
    EndPoint mySuperviser = pbx.buildEndPoint("101", Tech.SIP);
    CallerID toCallerID = pbx.buildEndPoint("100", "Show this to my supervisor");

    // blind transfer the remote party (the person we originally dialed) to my supervisor
    // don't auto answer the call (that would be rude) and 
    // wait 30 seconds for the call to be answered or give up
    iBlindTransferActivity blindTransfer = pbx.blindTransfer(call, OperandChannel.REMOTE_PARTY, mySupervisor,  toCallerID, false, 30);

    if (blindTransfer.getCompletionCause() == CompletionCause.BRIDGED)
    {
        // call was answered.
        Call callTransferedToSupervisor = blindTransfer.getNewCall();
        // be rude and now hangup
        pbx.hangup(callTransferedToSupervisor);
    }
    
This time lets put the call on hold

    // First we need to split the call into its two channels
    iSplitActivity split = pbx.split(call);
    
    // now we have split the call into two separate calls we can deal with them separately.
    pbx.hangup(split.getLHSCall());
    Call heldCall = split.getRHSCall();
    // Now hold the call.
    pbx.hold(heldCall);


The above code splits the call into two separate calls, hangs up the call to your handset and puts the remote party on hold.
The methods getLHSCall and getRHSCall mean get LEFT HAND SIDE and get RIGHT HAND SIDE. This terminology is somewhat opaque and we are looking for a better way of naming these methods.
For now the LHS will always be the originating party and the RHS the called party.
After a split there is only one channel per Call and both are marked as the local party.

So now lets take the call off hold. We do this by blind transferring the call back to your extension using autoanswer.

    // Lets do a blind transfer of the onhold call back to your own extension
    EndPoint myPhone = pbx.buildEndPoint("100", Tech.SIP);
    CallerID toCallerID = pbx.buildEndPoint("100", "Show this to my supervisor");

    // blind transfer the remote party (the person we originally dialed) to my supervisor
    // don't auto answer the call (that would be rude) and 
    // wait 30 seconds for the call to be answered or give up
    iBlindTransferActivity blindTransfer = pbx.blindTransfer(heldCall, OperandChannel.LOCAL_PARTY, myPhone,  toCallerID, true, 30);

    if (blindTransfer.getCompletionCause() == CompletionCause.BRIDGED)
    {
        // call was answered and is no longer on hold.
        Call callTransferedToSupervisor = blindTransfer.getNewCall();
    }


So now lets Mute a call. Firstly we need to check that our version of asterisk supports the mute operation.

    if (pbx.isMuteSupported())
    {
    	// We mute the remote party so we can hear them but they can't hear us.
        pbx.mute(call.getChannel(OperandChannel.REMOTE_PARTY));
    }

