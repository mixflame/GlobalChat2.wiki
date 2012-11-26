Antiarc
First point of criticism, you're using + for string building rather than <<, which is going to get you into GC trouble under high load

Sum1 Else: Mutex will cause a deadlock at 1000+ connections on broadcast

Antiarc
pong_everyone is...bad, as well. You're performing serial operations on an arbitrarily long socket list, rather than parallel operations, which effectively imposes an upper limit to your attached client number which I suspect will not be all that high