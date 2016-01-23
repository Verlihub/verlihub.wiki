# Main

Unload
---------
This is called before the script is unloaded. For example:

        import vh
        def Unload():
			 vh.SendPMToAll('Python script has just been unloaded', vh.opchatname, 3, 10);

or to remove a BOT previously added with <code>AddRobot</code>:

        import vh
        def UnLoad():
            vh.DelRobot('Crazy BOT')

OnTimer
-----------------
Called every seconds as the time specified in the <code>timer_serv_period</code> variable. For example to print the date in OPChat:

        import vh, time
        time = time.time ()
        def OnTimer():
             if(time.time () - (time+10) <= 10):
				  vh.SendPMToAll('Hurry up!', vh.opchatname, 3, 10);

It will print the given string in OP Chat twenty times.

> **Note** that in Python functions if no return value is specified, or you don't use the return keyword, Python automatically returns the value None. Return 1 to perform the hub action.

> The input parameters are always strings and they never contains end-pipe

# Hub

OnOperatorKicks
------------------
This method is called when an operator makes a new kick. It returns the op who executed the command, the kicked user's<code>nick</code> and the kick <code>reason</code>. Return false to ignore the kick, otherwise return true. For example:

        import vh
        def OnOperatorKicks (op, nick, reason):
             vh.SendPMToAll('LOGGER: ' + op + ' has just kicked "' + nick + '" with reason: "' + class + '"', vh.opchatname, 3, 10);
             return 1;

**Input parameters:** **1=** op, **2=** nick, **3=** reason

OnOperatorDrops
------------------
This method is called when an operator drops a user using the !drop command. It returns the <code>op</code> who executed the command and user's <code>nick</code>. Return false to ignore the drop, otherwise return true. For example:

        import vh
        def OnOperatorDrops (op, nick):
              vh.SendPMToAll('LOGGER: ' + op + ' has just dropped "' + nick + '"', vh.opchatname, 3, 10);
              return 1;
 

**Input parameters:** **1=** op, **2=** nick

OnNewBan
------------------
This method is called when an operator bans a user. It returns the <code>op</code> who executed the command, the user's <code>nick</code> and <code>ip</code> and the ban <code>reason</code>. For example:

        import vh
        def OnNewBan (op, ip, nick, reason):
              vh.SendPMToAll('LOGGER: ' + op + ' has just banned "' + nick + '" (IP: ' + ip + ')with reason: "' + reason + '"', vh.opchatname, 3, 10);
              return 1;

Return false to ignore the ban, otherwise return true.

**Input parameters:** **1=** op, **2=**ip, **3=** nick, **4=** reason


> **Note** that in Python functions if no return value is specified, or you don't use the return keyword, Python automatically returns the value None. Return 1 to perform the hub action.

> The input parameters are always strings and they never contains end-pipe
# Users

OnNewReg
-----------
This method is called when a new user is registered. It returns the <code>op</code> who made the registration, the registered <code>nick</code> with given <code>class</code>.  For example:

        import vh
        def OnNewReg (op, nick, class):
            if nick == 'Mario':
                 vh.SendPMToAll('Mario has just registered "' + nick + '" with class ' + class, vh.opchatname, 3, 10);
            return 1;

**Input parameters:** **1=** op, **2=** nick, **3=** class  


OnNewConn
------------------
This method is called when there is a new incoming connection.. It returns the user's <code>ip</code>.  For example:

        import vh
        def OnNewConn (ip):
            if ip == '127.0.0.1':
                 vh.SendPMToAll('A new connection has just started with local IP: ' + ip, vh.opchatname, 3, 10);
            return 1;

**Input parameters:** **1=** ip

OnCloseConn
------------------
This method is called when a new user with <code>ip</code> starts to log out.  For example:

        import vh
        def OnCloseConn (ip):
            if ip == '127.0.0.1':
                 vh.SendPMToAll('A new user has just started to log out with a local IP: ' + ip, vh.opchatname, 3, 10);
            return 1;

This event cannot be discarded.

**Input parameters:** **1=** ip

OnUserLogin
------------------
This method is called when the user ends the login protocol and he get the MOTD. It returns the <code>nick</code>.  For example:

        import vh
        def OnUserLogin (nick):
              vh.SendPMToAll('LOGGER: ' + nick +' has just entered in the hub', vh.opchatname, 3, 10);
              return 1;

This event cannot be discarded.

**Input parameters:** **1=** nick


OnUserLogout
-------------------------
This method is called when a user logout with <code>nick</code> is completed. This event cannot be discarded.

**Input parameters:** **1=** nick

> **Note** that in Python functions if no return value is specified, or you don't use the return keyword, Python automatically returns the value None. Return 1 to perform the hub action.

> The input parameters are always strings and they never contains end-pipe
# Kicks & Bans

OnOperatorKicks
------------------
This method is called when an operator makes a new kick. It returns the op who executed the command, the kicked user's<code>nick</code> and the kick <code>reason</code>. Return false to ignore the kick, otherwise return true. For example:

        import vh
        def OnOperatorKicks (op, nick, reason):
             vh.SendPMToAll('LOGGER: ' + op + ' has just kicked "' + nick + '" with reason: "' + class + '"', vh.opchatname, 3, 10);
             return 1;

**Input parameters:** **1=** op, **2=** nick, **3=** reason

OnOperatorDrops
------------------
This method is called when an operator drops a user using the !drop command. It returns the <code>op</code> who executed the command and user's <code>nick</code>. Return false to ignore the drop, otherwise return true. For example:

        import vh
        def OnOperatorDrops (op, nick):
              vh.SendPMToAll('LOGGER: ' + op + ' has just dropped "' + nick + '"', vh.opchatname, 3, 10);
              return 1;
 

**Input parameters:** **1=** op, **2=** nick

OnNewBan
------------------
This method is called when an operator bans a user. It returns the <code>op</code> who executed the command, the user's <code>nick</code> and <code>ip</code> and the ban <code>reason</code>. For example:

        import vh
        def OnNewBan (op, ip, nick, reason):
              vh.SendPMToAll('LOGGER: ' + op + ' has just banned "' + nick + '" (IP: ' + ip + ')with reason: "' + reason + '"', vh.opchatname, 3, 10);
              return 1;

Return false to ignore the ban, otherwise return true.

**Input parameters:** **1=** op, **2=**ip, **3=** nick, **4=** reason


> **Note** that in Python functions if no return value is specified, or you don't use the return keyword, Python automatically returns the value None. Return 1 to perform the hub action.

> The input parameters are always strings and they never contains end-pipe
# Messages & MyINFO

OnParsedMsgChat
------------------
Method is called when a incoming chat <code>message</code> arrives from user with <code>nick</code>. Return false to ignore the protocol message and not to send it to all users, otherwise return true. For example:

        import vh
        def OnParsedMsgChat (nick, data):
             if nick == 'Mario':
                 vh.SendPMToAll('MARIO has just wrote: "' + data + '"', vh.opchatname, 3, 10);
                 return 1;

**Input parameters:** **1=** nick, **2=** message.

OnParsedMsgPM
---------------------------
Method is called when a incoming private <code>message</code> is sent to <code>dest</code> from user with <code>nick</code>. Return false to ignore the protocol message and not to send it to the user, otherwise return true. For example:

        import vh
        def OnParsedMsgPM (nick, data, dest):
             if nick == 'Mario':
                 vh.SendPMToAll('MARIO has just wrote to ' + dest + ' : "' + data + '"', vh.opchatname, 3, 10);
                 return 1;

**Input parameters:** **1=** nick, **2=** message, **3=** dest

OnParsedMsgSearch
------------------
Method is called when $Search message arrives from user with <code>nick</code> with <code>data</code>. This event cannot be discarded. For example:

        import vh
        def OnParsedMsgSearch (nick, data):
             if nick == 'Mario':
                 vh.SendPMToAll('New $Search message from MARIO: "' + data + '"', vh.opchatname, 3, 10);
                 return 1;

**Input parameters:** **1=** nick, **2=** data. 

OnUnknownMsg
------------------
This method is called when a no-NMDC protocol <code>message</code> arrives from user with <code>nick</code>. This event cannot be discarded. For example:

       import vh
       def OnUnknownMsg (nick, message):
             vh.SendPMToAll('A new unknown message arrives from "' + nick + '": "' + data + '"', vh.opchatname, 3, 10);
             return 1;

**Input parameters:** **1=** nick/ip, **2=** message, **3=** is_nick 

OnParsedMsgAny
------------------
This method is called when **any** type of <code>data</code> arrives from user with <code>nick</code> to the hub. For example when hub pinger enters in the hub:

       import vh
       def OnParsedMsgAny (nick, message):
             vh.SendPMToAll('nick: "' + nick + '" data: ' + data, vh.opchatname, 3, 10);
             return 1;

you will see:

       nick: "dchublist" data: $BotINFO DcHublistPinger
       nick: "dchublist" data: $Version 1,0091
       nick: "dchublist" data: $GetNickList
       nick: "dchublist" data: $MyINFO $ALL dchublist DcHublistPinger<++ V:0.761,M:A,H:0/0/1,S:5>$ $Cable1$admin@dchublist.com$163353712394$

Return false to ignore the protocol message otherwise return true. Please <span class="label label-info">be carefull</span> with this event.

**Input parameters:** **1=** nick, **2=** data

OnParsedMsgConnectToMe
------------------------
This method is called when a ConnectToMe data arrives from user with <code>nick</code> to <code>other_nick</code>. The method also provides the <code>ip</code> and <code>port</code> of the destination. For example:

       import vh
       def OnParsedMsgConnectToMe (nick, other_nick, ip, port):
             vh.SendPMToAll('New CTM from "' + nick + '": $ConnectToMe " + other_nick.. " " + ip + ":" + port, vh.opchatname, 3, 10)
             return 1;

> $ConnectToMe message is sent by the user <code>nick</code> to user <code>other_nick</code> in order to initiate a connection at the destination <code>ip</code>:<code>port</code>.

**Input parameters:** **1=** nick, **2=** othernick, **3=** ip, **4=** port


OnParsedMsgRevConnectToMe
------------------------
This method is called when <code>nick</code> sends a RevConnectToMe data to <code>other_nick</code>. Return false to ignore the protocol message and not to send it, otherwise return true. For example:

       import vh
       def OnParsedMsgRevConnectToMe (nick, other_nick):
             vh.SendPMToAll('"' + nick + '" has just sent a $RevConnectToMe to ' + other_nick + '"', vh.opchatname, 3, 10);
             vh.SendPMToAll('$RevConnectToMe ' + nick + ' ' + other_nick, vh.opchatname, 3, 10);
             return 1;

> $RevConnectToMe message is sent by the passive user <code>nick</code> to the active user <code>other_nick</code> in order to ask him to send the $ConnectToMe message.

**Input parameters:** **1=** nick, **2=** other_nick

OnParsedMsgSR
----------------
This method is called when an incoming <code>search_reply</code> arrives from a user with <code>nick</code>. Return false to ignore the protocol message otherwise return true.

> $SR message is sent by a client as a search reply to a previous $Search message

**Input parameters:** **1=** nick, **2=** search_reply

OnParsedMsgMyINFO
----------------
Called when $MyINFO <code>data</code> arrives to the hub from <code>nick</code>. Return false to ignore the protocol message otherwise return true. For example:

        import vh
        def OnParsedMsgMyINFO (nick, data):
             vh.SendPMToAll('New MyINFo from "' + nick + '": ' + data, vh.opchatname, 3, 10);
             return 1;

If user Mario enters in the hub you will read in OPChat:

         New MyINFO from "Mario": $MyINFO $ALL Mario  <EiskaltDC++ V:2.2.7,M:A,H:0/0/3,S:3>$ $20$$15012006720$

**Input parameters:** **1=** nick, **2=** data

OnParsedMsgSupport
----------------
This method is called when a $Support message with <code>data</code> arrives from user with <code>nick</code>. Return false to ignore the protocol message otherwise return true.

> $Supports message is used to negotiate protocol extensions, to indicate what extended features a client possesses. 

**Input parameters:** **1=** nick, **2=** data

OnParsedMsgMyPass
----------------
This method is called when $MyPass message arrives from user with <code>nick</code>. It provides also the sent password in the <code>data</code> variable. Return false to ignore the protocol message otherwise return true. For example:

        import vh
        def OnParsedMsgMyPass (nick, data):
             vh.SendPMToAll('User "' + nick + '" has just typed his password: ' + data, vh.opchatname, 3, 10);
             return 1;

> $MyPass message is sent by  <code>nick</code> to the hub in response to $GetPass message and contains the password in the plain text format.

**Input parameters:** **1=** nick, **2=** data

OnParsedMsgValidateNick
----------------
This method is called when a $ValidateNick message <code>data</code> arrives. Return false to ignore the protocol message otherwise return true. 
<span class="label label-info">CHECK ME</span>

> ValidateNick message is sent by the client to the hub, after the client has received the $Key message.

**Input parameters:** **1=** data

OnParsedMsgMCTo
----------------
This method is called when a new main chat <code>message</code> is parsed. Message is sent by <code>nick</code> to <code>target_nick</code>. This method can be useful for anti-spam check.

**Input parameters:** **1=** nick, **2=** message, **3=** target_nick

OnParsedMsgAnyEx
----------------
This method is called when user with <code>ip</code> sends <code>data</code> to the hub before login is completed. Return false to ignore the protocol message otherwise return true.

**Input parameters:** **1=** ip, **2=** data

OnParsedMsgBotINFO
----------------
This method is called when a $BotINFO message arrives from hublist pinger from user with <code>nick</code> with <code>data</code>. Return false to ignore the protocol message otherwise return true. For example:

        import vh
        def OnParsedMsgBotINFO (nick, data):
             vh.SendPMToAll('Pinger "' + nick + '" has just sent: ' + data, vh.opchatname, 3, 10);
             return 1;

you will read in OPChat:

        Pinger "dchublist" has just sent: $BotINFO DcHublistPinger

**Input parameters:** **1=** nick, **2=**data

OnParsedMsgVersion
----------------
This method is called when a $Version message arrives from <code>ip</code> with <code>data</code>, where data represents the version of the DC client. Return false to ignore the protocol message otherwise return true. For example:

> $Version message is sent by a client to a hub in response to the $Hello message sent by a hub.

**Input parameters:** **1=** ip, **2=** data

OnFirstMyINFO
----------------
This method is called when user with  <code>nick</code> sends first $MyINFO during handshake. Additional information is returned.

**Input parameters:** **1=** nick, **2=** description+tag, **3=** speed, **4=** email, **5=** sharesize

OnValidateTag
----------------
This method is called when a <code>tag</code> is parsed and validated from user with <code>nick</code>. Return false to close the user connection, otherwise return true.

**Input parameters:** **1=** nick, **2=** tag

> **Note** that in Python functions if no return value is specified, or you don't use the return keyword, Python automatically returns the value None. Return 1 to perform the hub action.

> The input parameters are always strings and they never contains end-pipe