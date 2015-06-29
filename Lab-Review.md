[iOS-004 Review Video](https://vimeo.com/121084739) (Joe)

[iOS-004 Review Code](https://github.com/learn-co-students/lecture-code-ios-004/blob/master/week-5/day-21/afternoon/autolayout-textview-ios-004/textViews/textViews/ViewController.m) (`ViewController.m` where all code is written)


**REVIEW WALKTHROUGH**
=====
0. Make a new [single-view application] project **(skip-able with preparation)**

1. Add UI elements to storyboard, make outlets, run that sucker. 
    * **TOPTIP**: change background color to easily see where [text]views are

2. **ASKQUESTION**: now before we write *ANY* CONSTRAINTS IN CODE — what must we do? 

    * `removeConstraints` on `self.view`, textView, both Buttons
    * `.translatesAutoresizingMaskIntoConstraints = NO` on textView, both Buttons
    * **IFTHEYASK**: *Why don't we do `translatesAutoresizing...` on `self.view`?* 
        * Because it borks views wrapped in `UINavigationControllers`. We need that to make sure `self.view` is the full size of the screen. If it is the only thing on, then it knows that regardless, but once it's inside of a UINavController it can get confused. tl;dr - because its bad.

3. Read step 2 of lab (constraining buttons) — **ASKQUESTION**: what dimensions do we need to constrain everything? 
  
   * Discuss only needing 2 constraints per direction [any 2 of L/R/W || T/B/H] 
   * Explain that centerX/centerY takes the place of LR/TB (leaving them to pair only with W/H)
   * Explain *intrinsic size* (means we get W/H for free)

4. Start constraining buttons — `leftButtonLeft`, `leftButtonBottom`... 

   * **MAKEMISTAKE**: constrain `leftButtonBottom` with +10 `offset`, run and show. 
      * *wait thats not right!* => gotta do -10.
   * Review the coordinate plane in that down/right are positive, up/left are negative

5. Constrain `rightButtonRight` **ASK**: whats this offset? (-10). 

6. Constrain `rightButtonBottom`, same deal.

7. Constrain textView. **ASKQUESTION**: What is our goal? (this is a good teaching moment here) 
    * Do we want the TextView to be constrained on it's left + right? Or is our goal to have the TextView centered? 
    * Another way to answer this question is, if the buttons were moved in towards the center, how should the textView react? Should it move in as well or just remain centered? 


**BONUS**: Show them that its awesome to clean up your `viewDidLoad` by moving these out to methods. 


### Extra Credit
For the rotation one, implement this method: 
   * `viewWillTransitionToSize:(CGSize)size withTransitionCoordinator:(id<UIViewControllerTransitionCoordinator>)coordinator`
   * made the textViews bottomConstraint a property, removed and re-added within ^ as necessary
