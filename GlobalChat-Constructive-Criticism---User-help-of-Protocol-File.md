Antiarc
First point of criticism, you're using + for string building rather than <<, which is going to get you into GC trouble under high load