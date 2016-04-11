Types supported by ACC:

* `int` - an signed 32-bit integer, like `1`
* `str` - an ACS string, like `"Hello"`
* `bool` - a boolean value, either `true` or `false`

Types made up for this documentation:

* `fixed` - a fixed-point 16.16 integer, like `1.0`
* `num` - any kind of number, either `int` or `fixed`
* `angle` - a [fixed-point angle](http://zdoom.org/wiki/Definitions#Fixed_point_angles) in the range [`0.0`:`1.0`], such angles are returned by [`GetActorAngle()`](http://zdoom.org/wiki/GetActorAngle) and [`GetActorPitch()`](http://zdoom.org/wiki/GetActorPitch) and accepted by [`sin()`](http://zdoom.org/wiki/Sin) and [`cos()`](http://zdoom.org/wiki/Cos). **Not** the so called [byte angles](http://zdoom.org/wiki/Definitions#Byte_angles).
* `actor` - a [thing ID](http://zdoom.org/wiki/TID)
* `player` - a player number.
* `hid` - a [HudMessage ID](http://zdoom.org/wiki/HudMessage#Parameters)
