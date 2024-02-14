I did some testing for the accessibility, on a few aspects. I checked using Google's Lighthouse extension to see if there were any obvious accessibility issues that I could fix right away.

![lighthouse](https://github.com/Mitchel-DS/web-app-from-scratch-2324/blob/main/docs/assets/images/access1.png)

![lighthouse](https://github.com/Mitchel-DS/web-app-from-scratch-2324/blob/main/docs/assets/images/access2.png)

The results from Lighthouse were:
1. Because it was a forked repository it already had an index.html, which disabled the user zooming in this isn't good for people that are partial blind or just have bad eyesight.
2. The color contrast between the background and everything else wasn't very good. (but wasn't priority)
3. I had a few links without an aria-label and didn't have a discernible class name.
