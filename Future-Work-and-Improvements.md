This page suggests future work an improvements for TouchGRL. The list should be updated as work is done or new ideas is discovered.

#### Quadratic Bezier Curves

When the user draws a shape, TouchGRL shows a feedback by drawing the user's finger movement on the screen. Currently though, this feedback line or curve is rough. By changing the drawing calculation to use Bezier Curves instead, TouchGRL will draw a smother line that better represent the user's finger movement. 

To understand more about how to do that, please check Apple's WWDC2012 [Building Advanced Gesture Recognizers video](https://developer.apple.com/videos/wwdc/2012/?id=233) starting around 38:00 minutes in. 