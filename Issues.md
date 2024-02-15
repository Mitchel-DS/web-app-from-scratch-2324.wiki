## Issues

### Back to top micro interaction

I tried to give the top button some micro interaction, by giving it an animation during the duration of the page scroll back up. It didn't really go to well. 

```js
function backTop() {
    document.documentElement.scrollTop = 0; // brings the user to the top of the page

    if (document.documentElement.scrollTop === 0) {
        topButton.classList.remove('topClicked');
    } else {
        topButton.classList.add('topClicked');
    }
}
```
Here is the function that brings the user back up, and I wanted to give the button a class, so I could play the animation, but it doesn't remove the class right after, because it only checks when clicked on (it's a eventlistener that checks the scroll.)

### Infinite scrollable carousel

Here I tried making an infinite scroll carousel, where you could still scroll back and see, but I just couldn't figure out the proper calculation to make it fit the width and where it would reset.

This did make it scroll automatically, but it would reset the carousel too early, and not showing most of the projects. This also made it, so the carousel wasn't actually scrollable.

```css
container {
    animation: scroll 5s linear infinite;
	width: calc(250px * 14);
}
```

```js
@keyframes scroll {
	0% { transform: translateX(0); }
	100% { transform: translateX(calc(-250px * 17))}
}
```

sources: 
- https://codepen.io/studiojvla/pen/qVbQqW


### Skeleton loader for loading state (fixed)

I didn't know how to implement a loading state into my application, because I have never worked with states before, so it was difficult finding out how it works. But it was easier to figure out then I thought.

So here during the fetching of the api data with the try and catch I just made it, so if the data is not picked up in any way it will hide the container and show the placeholder and also the other way around (pretty easy :D).

```js
async function fetchProjects() {
    try {
        const res = await fetch("https://api.github.com/users/Mitchel-DS/repos");
        const data = await res.json();
        console.log(data);

        showcaseLoader.style.display = "none";
        showcase.style.display = "flex";

        const projects = document.querySelector('.showcase ul');
        data.forEach(project => {
            const projectContainer = document.createElement('li');
            projectContainer.classList.add('project');

            const projectName = document.createElement('h3');
            projectName.innerHTML = project.name;
            projectContainer.appendChild(projectName);

            const projectDesc = document.createElement('p');
            projectDesc.innerHTML = project.description;
            projectContainer.appendChild(projectDesc);

            const projectLink = document.createElement('a');
            projectLink.innerHTML = "View project";
            projectLink.href = project.html_url;
            projectLink.target = "_blank"; // opens the link in a new tab
            projectContainer.appendChild(projectLink);

            projects.appendChild(projectContainer);
        });
    } catch (error) {
        console.log(error);
        showcaseLoader.style.display = "flex";
        showcase.style.display = "none";
    }
}
```

sources: 
- https://www.freecodecamp.org/news/how-to-build-skeleton-screens-using-css-for-better-user-experience/

### Scroll issues

One of the biggest problems I encountered was trying to make the website work with the scroll behaviour I implemented and also the responsive design.

1. To hide the nav when on mobile I made this function, but because of this if you don't refresh and increase the screen size it is still gone. Because it's an onload it doesn't happen until you reload.

2. Here I made a click event where pressing the hamburger menu on mobile would show the navigation menu, but because the default display isn't assigned, you have to click twice, so it will added 'display: none' first before adding flex and showcasing it.

```js
navMenu.addEventListener('click', () => {
    if (nav.style.display === 'none') { // checks if the nav bar is hidden
        nav.style.display = 'flex';
    } else {
        nav.style.display = 'none';
    }
});
```
That's why I tried adding an onload to already assign that 'display: none'. It kinda works, but it's not nice.

```js
window.onload = function () {
    // setTimeout(function() {
    //     document.documentElement.scrollTop = 0;
    // }, 5000);
    if (window.innerWidth <= 768) { // checks if the window is mobile
        nav.style.display = 'none'; // hides the nav bar
    } else {
        nav.style.display = 'flex'; // shows the nav bar
    }
};
```

3. I had it so the navigation menu changed colors when scrolling down a bit and added a button to go back to the top.

I had to make it, so when on mobile the navigation isn't effected, but the button still appears, so I made an if statement with an else if as well. 

```js
window.addEventListener('scroll', () => {
    if (window.scrollY > 10 && window.innerWidth >= 768) { // checks how far the user has scrolled and if its NOT  mobile
        headerNav.classList.add('scroll'); // adds class to change color of nav
        topButton.style.display = "flex"; // shows the back to top button
    } else if (window.scrollY > 10 && window.innerWidth <= 768) { // if it is mobile only the button will work
        topButton.style.display = "flex";
    } else {
        headerNav.classList.remove('scroll');
        topButton.style.display = "none";
    }
});
```

4. I added a loading animation/screen when you visit the website, but it shifts the page a bit making the scroll position not exactly 0, which made it so the scroll up button appeared even though it was in the top position.

5. Footer position was annoying.

6. (can't reproduce) Sometimes when spamming the navbar it just doesn't work.