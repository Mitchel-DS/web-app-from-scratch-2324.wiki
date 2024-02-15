I did some testing for the accessibility, on a few aspects. I checked using Google's Lighthouse extension to see if there were any obvious accessibility issues that I could fix right away.

![lighthouse](https://github.com/Mitchel-DS/web-app-from-scratch-2324/blob/main/docs/assets/images/access1.png)

![lighthouse](https://github.com/Mitchel-DS/web-app-from-scratch-2324/blob/main/docs/assets/images/access2.png)

The results from Lighthouse were:

1. Because it was a forked repository it already had an index.html, which disabled the user zooming in this isn't good for people that are partial blind or just have bad eyesight.
2. The color contrast between the background and everything else wasn't very good. (but wasn't priority)
3. I had a few links without an aria-label and didn't have a discernible class name.
4. Some of the buttons didn't have a accessible name. Not good for screen readers.

## Screen reader / voice over

First, I checked if the website was tabable, which it is, because of the logical hierarchy of the elements. Also the tab order is makes sense as well. 

Aria-labels have been added to some elements for better reading.

### Issue

One of the issues I didn't have enough time to fix, was the color contrast. The contrast score wasn't that great and might make it difficult for people with bad eyesight or partial blindness.

