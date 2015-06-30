[iOS-004 Review Video](https://vimeo.com/121084739) (Joe)

[iOS-004 Review Code](https://github.com/learn-co-students/lecture-code-ios-004/blob/master/week-5/day-21/afternoon/autolayout-textview-ios-004/textViews/textViews/ViewController.m) (`ViewController.m` where all code is written)


[iOS-0615 Review Video](http://vimeo.com/132245393) (Tom)

[iOS-0615 Review Code](https://github.com/learn-co-students/lecture-code-ios-0615/blob/master/day-22/autolayout-textView-review/playingWithAutolayout/ViewController.m) (`ViewController.m`)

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
For the rotation question: 
   1. implement `viewWillTransitionToSize:withTransitionCoordinator:`. **dont forget to call it on `super`**, as we do with most other view life-cycle methods.
       * Log it and run so we can "make sure" that it fires on orientation change (spoiler: it does) 
   2. Now we need to access the [textViewBottom] constraint in this method. 
       * **ASKQUESTION**: how do we make a variable accessible to multiple methods in a class? 
          * Answer: make it a property. 
   4. call `animateAlongsideTransition:completion:` on `coordinator` and auto-complete the animationBlock. Put nil in the completion (we don't need it). 
       * **ASKQUESTION**: How should we change this constraint? remove/re-add or just edit it?
          * Answer: edit the constant. (it's just padding, cleaner/easier to edit)
   5. Get the orientation, make the `constant` change within an if statement for portrait/landscape (see below)

```obj-c
-(void) viewWillTransitionToSize:(CGSize)size withTransitionCoordinator:(id<UIViewControllerTransitionCoordinator>)coordinator
{
  [super viewWillTransitionToSize:size withTransitionCoordinator:coordinator];
    
  [coordinator animateAlongsideTransition:^(id<UIViewControllerTransitionCoordinatorContext> context)
    {
        UIInterfaceOrientation orientation = [[UIApplication sharedApplication] statusBarOrientation];
        
        if(UIInterfaceOrientationIsPortrait(orientation))
        {
            NSLog(@"switching to portrait");
            self.textViewBottom.constant = -20;
        }
        else if(UIInterfaceOrientationIsLandscape(orientation))
        {
            NSLog(@"switching to landscape");
            self.textViewBottom.constant = -10;
        }
    } completion:nil];
}
```