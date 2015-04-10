Software Notes
================
- 4/9/2015: Took a look at the existing code from our UAV research project tonight.  It may take a bit more work altering the software to accomodate multiple objects than I thought.  I want to revamp the software to take advantage of object-oriented programming concepts.  Perhaps a "found object" definition similar to below?  
```C++
    class foundObject()
    {
         /* properties of quadcopter for which we are searching */
         bool isFound = false;
         unknown objectColor = cv::Scalar( 0, 0, 0 );
         /* more properties... */
    }
```