After researching for the gesture recognition technologies on iOS, the only that I found are the following:

#### Implementing a custom UIGestureRecognizer: 

The idea is to subclass [UIGestureRecognizer](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizer_Class/) and add the math needed to recognize the desired shape. This way, the custom class will inherit functionalities and attributes from the iOS framework. You can learn more  about this approach by visiting the following resources: 

* [Event Handling Guide for iOS](https://developer.apple.com/library/ios/documentation/EventHandling/Conceptual/EventHandlingiPhoneOS/GestureRecognizer_basics/GestureRecognizer_basics.html#//apple_ref/doc/uid/TP40009541-CH2-SW2), Scroll to the end of the page. 
* [Building Advanced Gesture Recognizers](https://developer.apple.com/videos/wwdc/2012/?id=233), this is a WWDC 2012 video that takes about advanced topics of gesture recognizer. 

As far as i can tell, this is probably the common way of doing gesture recognition on iOS. The advantages of this approach are: 

* The new gesture is easily integrate Cocoa framework and inheriting existing behaviour. 
* It also **might** be faster to recognize a gesture since it run the calculation for each gesture independently. Yet, I haven't run any tests to confirm my suspicion.

The downsides of this approach though: 
1-  The complexity of implementation, where each shape will need to have its math figured out when implemented. 
2- This also mean that each shape will have its own recognizer subclass implementation, where there will not be a single engine which will recognize each shape just based on its touch points.

* Using the $-family: