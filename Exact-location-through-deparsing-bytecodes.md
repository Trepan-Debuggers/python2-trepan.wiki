A pet peeve of mine is the use of a "line number" to indicate the current position in a program. That's why I provide in in the trepanning debuggers I provide an offset address in the location status. 

Yeah, I have been asked: do people really want this detail? I suppose for most people the answer is no, but debuggers are sometimes used for hard-to-solve problems. And I would argue that even a superficial glance is can be helpful. For example, if you are on a multi-statement line and the number gets bigger you are probably further down in the list of statements on that line. In a line that has multiple stopping points on that line, you might remember the offset of the part you are interested in. 

I've been working exposing the exact position in another way. And of course, it needs underneath this byte-code offset. There is a decompiler called uncompyle that will deparse CPython bytecodes. 

Last but not least, this idea is not just useful in a debugger. Other packages that print stack dumps could benefit from improved location reporting. So tell your friends! 

Let's get more programs giving better location information!

