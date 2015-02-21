After researching for the gesture recognition technologies on iOS, the only approaches that I found are: 

#### Implementing a custom UIGestureRecognizer: 

The idea is to subclass [UIGestureRecognizer](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizer_Class/) and add the math needed to recognize the desired shape. This way, the custom class will inherit functionalities and attributes from the iOS framework. You can learn more  about this approach by visiting the following resources: 

* [Event Handling Guide for iOS](https://developer.apple.com/library/ios/documentation/EventHandling/Conceptual/EventHandlingiPhoneOS/GestureRecognizer_basics/GestureRecognizer_basics.html#//apple_ref/doc/uid/TP40009541-CH2-SW2), Scroll to the end of the page. 
* [Building Advanced Gesture Recognizers](https://developer.apple.com/videos/wwdc/2012/?id=233), this is a WWDC 2012 video that takes about advanced topics of gesture recognizer. 

As far as i can tell, this is probably the common way of doing gesture recognition on iOS. The advantages of this approach are: 

* The new gesture is easily integrate Cocoa framework and inheriting existing behaviour. 
* It also **might** be faster to recognize a gesture since it run the calculation for each gesture independently. Yet, I haven't run any tests to confirm my suspicion.

The downside of this approach is The complexity of implementation though. Each shape will need to have its math figured out when implemented to be recognized. 

#### Using the $-family:

The $-family (pronounced dollar-family) of recognizers, are algorithms that attempt to solve gesture recognition on tablet devices. There are currently three different algorithms, namely [$1](http://depts.washington.edu/aimgroup/proj/dollar/), [$N](http://depts.washington.edu/aimgroup/proj/dollar/ndollar.html), and [$P](http://depts.washington.edu/aimgroup/proj/dollar/pdollar.html). The basic idea is that each gesture is decomposed into various touch points and compared with existing templates for matching. Each algorithm does that differently, so please read the papers to have a better understanding of how this function. 

The advantage of this approach is that it is simple to implement. For example, $P has about 70 lines of pseudocode, a lot of which is a reuse of $1 implementation. Also there are reference implementations in various languages including Objective-C. 

The disadvantages are: 
* Each shape needs its training samples, which will be used to match what the user draws.
* No existing Swift implementation.

#### Conclusion:

Although, building custom recognizers may provide a better performance, which is yet to be proven, and conform more with the common approach, I have decided to use the $P algorithm for this app as it seems to satisfy what I will need. My decision is based on the simplicity of implementation, where there is need figure out the math for each shape before hand and the fact that reference implementations already exists. 

It is yet to be seen though, whether I will need to have a mix of both approaches to fully develop the application.