
The first operation's
<code>
 For i = 0 To 6100
   a.Multiply(5000001)
 Next
</code>
<br>
 result after multiplying number 1 by 5000001 6101 time (mathematically, this equals to 5000001<sup>6101</sup>) gives us:

<code>
+25164886e+2121
 +1422148752185721623e+2120
 +6963071817127141528e+2119
 -1253503209065829446e+2118
 -2720155040703081208e+2117
 -6139238349445607654e+2116
 +659240562815459102e+2115
 + ...
</code>

<br>
Keep in mind that <code>e+2121</code> means (2<sup>64)</sup>)<sup>2121</sup>

<br>

The second operation

<code>
 For i = 0 To 6100
   a.Divide(5000001)
 Next
</code>
<br>
produces the resulting value back to 1 <code>a(0) = 1</code>

If we divide again, that is, perform the above operation again (6101 time divide 1 by 5000001), we get the following result

<code>
 +733035071854e-2122
 -8347354123734555380e-2123
 +130731725961279415e-2124
 -6132637542230523750e-2125
 +8288682421849758113e-2126
 +4228682366386341133e-2127
 +2189847801768379705e-2128
 + ...
</code>
<br>

