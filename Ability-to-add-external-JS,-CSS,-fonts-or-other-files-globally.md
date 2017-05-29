Should this also cover #71
and ability to change touch-icon / favicon etc ?

## Possible approaches

### A) Add inputs / fields to Dashboard sidebar (specific to icon, js, font, etc)

#### Pluses
Makes specific tasks easier. Easier for naive users.

#### Minuses
Not flexible enough to cope with everything people could want to include.

### B) Add general "insert filename here" field to Dashboard sidebar
Inject the referred to file as part of <head>. 

#### Pluses
Quick win

#### Minuses
Not exactly obvious/inspiring. 
Who knows what to put in there ? 
How do you include multiple things ?

### C) Add edit panel to ui_control node 

(which is currently global in style) that can contain lines of html including things to add/override - ie like a function/template node - the contents of which get added to the <HEAD>

#### Pluses


#### Minuses


### D) Let a ui_template node be marked as global
Similar to C above but using the ui_template node as the place to add html to.

#### Pluses


#### Minuses

