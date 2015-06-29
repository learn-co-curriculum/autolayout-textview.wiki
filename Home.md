[iOS-004 Review Video](https://vimeo.com/121084739) (Joe)

[iOS-004 Review Code](https://github.com/learn-co-students/lecture-code-ios-004/blob/master/week-5/day-21/afternoon/autolayout-textview-ios-004/textViews/textViews/ViewController.m) (`ViewController.m` where all code is written)


**REVIEW WALKTHROUGH**
=====
*Make a new [single view application] project? (not included in repo)*

Add UI elements to storyboard (**TOPTIP**: changing background color to easily see where [text]views are), make outlets, run that sucker.

**ASKQUESTION**: now before we write *ANY* CONSTRAINTS IN CODE — what must we do? (`removeConstraints` / `translatesAutoresizingMaskIntoConstraints` on `self.view`, textView, both Buttons)

**@jmburgess: whats the answer to "why dont we do `translatesAutoresizing...` for self.view?"** *iirc you dont have to? however im sure someone will demand a better answer.*

Start step 2 of lab— constraining buttons (**TALKINGPOINTS?**: *intrinsic size*, also only needing 2 constraints per direction? [any 2 of L/R/W || T/B/H] also what about centerX+Width and centerY+Height?)

start constraining buttons (`leftButtonLeft`, `leftButtonBottom`... 
**MISTAKE**: `leftButtonBottom` with +10 `offset`, run and show... (wait thats not right!), gotta do -10 [re-explain the coordinate plane in that down/right are positive, up/left are negative].

constrain `rightButtonRight` **ASKQUESTION**: whats this offset? (-10). 

constrain `rightButtonBottom`, same deal.

constrain textView (pending joes answer). **@jmburgess: should i show them centerX/Width? or just do left/right?**


**@jmburgess: i see you did centerX/Width the textView first, then leftButton left/top(to TextView), then rightButton right/top(to TextView) and finally rightButtonBottom. This shows that since they're all tied together, rightButtonBottom anchors them all down to the bottom of the screen. Do you want me to do it like that? I took a procedural approach, just the way the lab is structured/how I would approach it. I could do my approach and then demonstrate this other point about anchors, showing that if we didn't constrain leftButtonBottom but its tied to textView which is tied to rightButton which is tied @ bottom > pulls everything down. Lets chat about this (not expecting a response in writing)**
