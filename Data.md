It was a requirement to fetch data using an API. Because I wanted to showcase some of the projects I made, it was logical for me to use the github REST API. I use it to fetch the repo data from my github account.

```js
async function fetchProjects() {
    try {
        const res = await fetch("https://api.github.com/users/Mitchel-DS/repos"); // fetches repos from github
        const data = await res.json();
        console.log(data);

        showcaseLoader.style.display = "none"; // hides the skeleton loader
        showcase.style.display = "flex"; // shows the project cards

        const projects = document.querySelector('.showcase ul'); // selects the ul to append the projects to
        data.forEach(project => { // loops through the projects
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

            projects.appendChild(projectContainer); // appends the project to the ul
        });
    } catch (error) {
        console.log(error);
        showcaseLoader.style.display = "flex"; // shows the skeleton loader
        showcase.style.display = "none"; // hides the project cards
    }
}
```

Also we were gonna need to transfer data to our team website, so we made a info.json file with some data in it.

```json
{                  
    "firstName" : "Mitchel",
    "lastName" : "Staal",
    "avatar_url" : "https://mitchel-ds.github.io/web-app-from-scratch-2324/assets/images/avatar.png",
    "age" : 24,
    "city" : "Amsterdam",
    "hobbies" : [
        "Gaming", 
        "Reading manga", 
        "Listening to music",
        "Drawing"
    ],
    "truthsAndLies" : [
        "I went to Japan",
        "I don't like chocolate",
        "I collect Yu-Gi-Oh! cards"],
    "bio" : "YUURR, I'm literally him.",
    "favouriteAnimal" : "Ducks"
}
```

This data is the same for everyone, so it can be used by the teachers.

But I also wanted to use it in my personal website as well, to just showcase some simple information about me.

So, I fetched some of the data from the info.json.

```js
async function fetchdata() {

    const response = await fetch("./info.json"); // fetches the json file
    const data = await response.json();

    fullName.innerHTML += data.firstName + " "; // adds the data to the html
    fullName.innerHTML += data.lastName + ".";
    age.innerHTML += data.age;
    city.innerHTML += data.city + ".";
    hobbies.innerHTML += data.hobbies[0] + ", " + data.hobbies[1] + ", " + data.hobbies[2] + ".";
    favoriteAnimal.innerHTML += data.favouriteAnimal + ".";
    bio.innerHTML += data.bio;
}
```