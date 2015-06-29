[iOS-004 Review Video](https://vimeo.com/121084739) (Joe)

[iOS-004 Review Code](https://github.com/learn-co-students/lecture-code-ios-004/blob/master/week-5/day-21/afternoon/autolayout-textview-ios-004/textViews/textViews/ViewController.m) (`ViewController.m` where all code is written)


**REVIEW WALKTHROUGH**
=====
*Make a new [single view application] project? (not included in repo)*

Add UI elements to storyboard (**TOP TIP**: changing background color to easily see where [text]views are), make outlets, run that sucker.

**ASKQUESTION**: NOW before we write *ANY* CONSTRAINTS IN CODE — what must we do? (`removeConstraints` / `translatesAutoresizingMaskIntoConstraints` on `self.view`, textView, both Buttons)

**@jmburgess: whats the answer to "why dont we do `translatesAutoresizing...` for self.view?"** *iirc you dont have to? however im sure someone will demand a better answer.*

Start step 2 of lab— constraining buttons (**TALKING POINTS?**: *intrinsic size*, also only needing 2 constraints per direction? [any 2 of L/R/W || T/B/H] also what about centerX+Width and centerY+Height?)

start constraining buttons (`leftButtonLeft`, `leftButtonBottom`... 
**MISTAKE**: `leftButtonBottom` with +10 `offset`, run and show... (wait thats not right!), gotta do -10 [re-explain the coordinate plane in that down/right are positive, up/left are negative].

`rightButtonRight` **ASKQUESTION**: whats this offset? (-10). 

`rightButtonBottom`, same deal.

**@jmburgess: should i show them centerX/Width? or just do left/right?**
constrain textView
