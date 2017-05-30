Users have the need to be able to add in extra js libraries, css files and markup, and also possibly mess with things like the icons and other meta information. All these should be part of the page `<head>` section, but need to be editable by the user.

Should this also cover Issue #71 - Yes

And ability to change touch-icon / favicon etc ? - Yes

So far DCJ thinks C is best option... but...


## Possible approaches

### A) Add inputs / fields to Dashboard sidebar (specific to icon, js, font, etc)
Add specific fields to the Dashboard sides bar for things like icon selector, pointer to css file etc.

#### Pluses
Makes specific tasks easier. Simpler for naive users.

#### Minuses
Not flexible enough to cope with everything people could want to include. EG would the icons be a selectable list (from where?) - or just you can insert an icon file name here... uurgh. Likewise other files like JS and CSS - what if more than one file ? - Or what about inline css ?

### B) Add general "insert filename here" field to Dashboard sidebar
Inject the referred to file as part of `<head>`. 

#### Pluses
Quick win

#### Minuses
Just ugly
Not exactly obvious/inspiring. 
Who knows what to put in there ? 
How do you include multiple things ?

### C) Add edit panel to ui_control node 

(which is currently global in style) that can contain lines of *html* including things to add/override - ie like a function/template node - the contents of which get added to the `<head>` section.

#### Pluses
The ui_control node is already sort of global in nature in that you only need to add one to your entire flow and it gets all the events and can send to any of the tabs, so adding code here would sort of make sense. (Nothing to prevent you adding multiple widgets of course - and that should work).

The ui_control node already has hooks to the page load event so any clients arriving would trigger the inject of the html. 

#### Minuses
Not a totally obvious place to do this - but it is a node and does have a decent size edit window as opposed to cramming into the sidebar, and this would be for more advanced users anyway. 

### D) Let a ui_template node be marked as global
Similar to C above but using the ui_template node as the place to add html to.

#### Pluses
Possibly a more obvious place to add code, as people are used to adding code here.

#### Minuses
Having to remember to distinguish between local and global - (not sure if folk understand how that works for existing control nodes or even use that capability as-is)

Would need more work to hook to global events... node would sort of exist in two different places. Not obvious it is global.

