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

### Infinite scroll carousel

Here I tried making an infinite scroll carousel, where you could still scroll back and see, but I just couldn't figure out the proper calculation to make it fit the width and where it would reset.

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


### Skeleton loader for loading state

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