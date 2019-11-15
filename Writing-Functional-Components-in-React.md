# Functional Components versus Class Components 
What's the big deal? Let's compare.

I am going to make a simple component as a class component and as a functional component.

**Example of a Class Component**
```
import React from 'react';

class Welcome extends React.Component {

    constructor() {
        super();
        this.state = {name: "Patrick"};
      }

    render() {
      return <h1>Welcome, {this.state.name}</h1>;
    }
  }

  export default Welcome;
```

**Example of a Functional Component**
```
import React, {useState} from 'react';

const Welcome = () => {

    const [name,setName] = useState("Patrick");

    return(
        <div>
            <h1>Welcome, {name} </h1>
        </div>
    )
}

export default Welcome;
```

When we compare these two components, they will be the same visually. But I would argue that the functional component is easier to read as there is less code and using the useState hook, it makes state management easier compared to the class component, because we access the state with name, and we can modify it with setName().

We want to maintain readability for a component depending on how complex it becomes, so I would recommend using Functional components over class components for this reason.

# **What's a Hook?**
If you want an in-depth explanation go [here](https://reactjs.org/docs/hooks-intro.html)
I am going to summarize the docs for Hooks.

From the docs:
"A Hook is a special function that lets you “hook into” React features. For example, useState is a Hook that lets you add React state to function components."

In a nutshell, hooks let you use more React features without class components. Hooks are a fairly new feature in React, (since March of this year I believe) and the idea is to use Hooks going forward, but for them to also work side by side with Class components so they work in projects that already have thousands of Class components.

So for example like before, to use the useState hook to use React's "state", you declare your hooks and initial state right before the return statement in your component.
```
import React, {useState} from 'react';

const Welcome1 = () => {
    //put your hooks here
    const [name,setName] = useState("Patrick");
    const [school, setSchool] = useState("Concordia");

    return(
        <div>
            <h1>Welcome, {name} from {school} </h1>
        </div>
    )
}

export default Welcome;
```

For this project I think we only really need the useState hook, but there are some ways you might use the useEffect hook.
For example fetching Data from axios with a GET request from the API. But for most components we are just declaring our own functions that are making the Axios calls, and this is working so I see no reason to change anything.

Another reason for using functional components and maintaining readability is when we connect it with Redux. Things just are clearer and more straight forward with functional components, Class components can get hairy real fast. 