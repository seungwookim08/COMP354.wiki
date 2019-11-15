Functional Components versus Class Components, what's the big deal? Let's compare.

I am going to make a simple component two different ways.

**Example of a Class Component**
```
import React from 'react';
class Welcome2 extends React.Component {

    constructor() {
        super();
        this.state = {name: "Patrick"};
      }

    render() {
      return <h1>Welcome, {this.state.name}</h1>;
    }
  }

  export default Welcome2;
```

**Example of a Functional Component**
```
import React, {useState} from 'react';

const Welcome1 = () => {

    const [name,setName] = useState("Patrick");

    return(
        <div>
            <h1>Welcome, {name} </h1>
        </div>
    )
}

export default Welcome1;
```