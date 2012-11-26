Antiarc
First point of criticism, you're using + for string building rather than <<, which is going to get you into GC trouble under high load

Sum1 Else: Mutex will cause a deadlock at 1000+ connections on broadcast

Antiarc
pong_everyone is...bad, as well. You're performing serial operations on an arbitrarily long socket list, rather than parallel operations, which effectively imposes an upper limit to your attached client number which I suspect will not be all that high

Antiarc
parse_line is called from an unprotected path, which calls send_message, which invokes sock_send which calls io.send
Antiarc
I don't really care enough to. Busy with my own stuff at the moment :P
jsilver
what do you mean ? whats the solution
jsilver
n/p
jsilver
i have tickets where i am gonna try to metasploit my server myself
Antiarc
The solution is to expect exceptions any time you do IO and handle them
jsilver
but i have begin/rescue/end ?
jsilver
and cleaning functions
jsilver
it doesnt crash the server
rohit has joined (~rohit@117.207.241.1)
Antiarc
metasploit works by using exploits against known vulnerabilities in existing packages. It isn't a magical vulnerability finder.
jsilver
remove_dead_socket and remove_handle_by_name
_huoxito has left IRC (Read error: Connection reset by peer)
jsilver
Antiarc: i know, i would create the sploits myself
Antiarc
Look at where you're rescuing, and then work out where you could raise a socket exception that wouldn't be handled. I already showed you one place.
Antiarc
(you only rescue when receiving data, not when sending it)
jsilver
ah ok, got it, thanks
Antiarc
So I could fire off data and close my socket immediately and your server would likely crash.
dc5ala has joined (~dc5ala@stgt-5f70cfec.pool.mediaWays.net)
jsilver
thanks, i will make ticket and try it