**IMPORTANT:** This document is in a VERY early stage... Please ignore for now..

It is time to start thinking about replacing `angularjs 1.x`.

## Required from a new framework
* (xeor) - Support for web-components/shadow-dom so we can support 3rd parties without worrying about breakage.

   - (DCJ) - but must support IE and other "older" browsers - so not sure about this - more nice to have.

      * (xeor) - Do you have any ideas of how "old"? Supporting too old browsers will be a blocker for a lot. Maybe a better idea would be to say something like (use dashboard V1 if you are on X or earlier)..?

* (xeor) - Big enough community to get 3rd party devs interested to make widgets.
* (DCJ) - must be simple enough for 3rd parties to add widgets as they do nodes today
* (DCJ) - ideally use same coding skills as per nodes (ie Javascript)
* (xeor @ 2018-02-11) - After spending much more time reading, I think vuejs is a better match for `v2`. It's support for `.vue` bundles containing small components is also very nice for this project.

## Comparison of framework
### useful links
* https://medium.com/unicorn-supplies/angular-vs-react-vs-vue-a-2017-comparison-c5c52d620176

   - (DCJ) - good read - must say it draws me towards Vue for being lighter/simpler/javascript which is what we need for 3rd parties to get hang of and use.

### framework by framework matrix (related to `node-red-dashboard`)

| | Angular | Ember | React | vuejs |
| --- | --- |  --- | --- | --- |
| homepage | [angular.io][1] | [emberjs.com][2] | [reactjs.org][3] | [vuejs.org][4] |
| github url | [angular/angular][5] | [emberjs/ember.js][6] | [facebook/react][7] | [vuejs/vue][8] |
| github (S/C) | 30.5k/9k | 18.5k/15.2k | 82.7k/9.5k | 75.7k/2.3k |
| browser support | IE9+ | IE9+?? | IE9+ | IE9+ |


[1]: https://angular.io/
[2]: https://www.emberjs.com/
[3]: https://reactjs.org/
[4]: https://vuejs.org/
[5]: https://github.com/angular/angular
[6]: https://github.com/emberjs/ember.js
[7]: https://github.com/facebook/react
[8]: https://github.com/vuejs/vue