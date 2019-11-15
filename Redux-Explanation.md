# What is Redux?
I'm going to try and compile my knowledge of Redux but as a design principle for this project I'm going to say going forward that:
* If the state is local to a component, use Hooks
* If the state needs to be shared by components, use Redux

Hopefully, my explanation satisfies why, and we could even add this to the Design document as some form of frontend architecture.

You can think of Redux as Global State. The problem it solves is that when applications become bigger, each component must pass down the state to its nested component as a prop, to be used by that nested component. When there are many nested components this becomes very inefficient.

With redux, there is a global state which is accessible by any component making state management much easier for large projects. 

There are 3 principles that redux follow:
*There is one state (the single source of truth)
*State is read only (immutability)
*State can only change using pure functions

The first principle is self-explanatory, there is only one state, this picture might help:

![Redux Diagram](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQUkoATapyahBkh6tgu1Fd7ydnE4NjCyjgu_XpPwtdXklTlh3t-&s)

On the right the “Store” is the state, and each component can access it, where on the left each component has to pass state down to its child component and on and on it goes.

The second principle basically means that you cannot modify the state, however each time something changes we are just creating a new state. We modify the state with actions, more on this later.

The third principle, the changes on state only occurs with pure functions, which are function that receive an input and returns a predictable output every single time.

So the Flux pattern looks like this:
![redux flux pattern](https://res.cloudinary.com/practicaldev/image/fetch/s--VtRaY29J--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/fewc8ez6r2e2agah717y.png)

I will use the User Login as an example to demonstrate the Redux cycle:
1. A User successfully enters their username and password and clicks the login button
2. Attached to this button we have an action defined with a type "SET_CURRENT_USER" and a payload of the user in user.actions.js
Here the action is being fired and sending the user information from our login get request as the payload
3. This action goes through our user reducer (user.reducer.js) which recognizes the type and then updates the state accordingly with the payload of user
4. React notices the state change and applies them to our UI

All actions go through one reducer to make things predictable. In this project so far, we have a user and cart reducer which both go through the root reducer. It's just easier to separate reducers to their specific functions than to write one big long root reducer.

# How to use Redux
Hopefully, now you have an idea of how Redux works, we use actions to trigger a state change, the reducer manipulates the state with information from the action, React notices the state change and updates the UI.

Now let's talk about how to use Redux in practice. I'm going to break it down into the following categories:
1. Using information from the State 
2. Writing actions to modify State

Again, I am going to use the user Login as an example, since most components need the user information in some way or another. However, down the line we will need to use the State cart items to send a post request to the backend to complete a purchase.

**Using information from the State**
Let's check out the Header component and how it uses Redux
```
import React from 'react';
import CartIcon from "./CartIcon";
import CartDropdown from "./CartDropdown";
import {connect} from "react-redux";
import { Typography } from '@material-ui/core';

const Header = ({hidden, currentUser}) => (
    <div className="header-outer">
    <div className="header">
    <Typography> 
            {currentUser == null ? "Not logged in." : "Welcome, you are logged in as: " + currentUser}
          </Typography>
    </div>
    
      <div className="icon-outer">
          <CartIcon/>
          {hidden ? null : <CartDropdown /> }
      </div>
      </div>
);

const mapStateToProps = state => ({
  hidden: state.cart.hidden,
  currentUser: state.user.currentUser
});

export default connect(mapStateToProps)(Header);
```
This component uses the cart and user state information. Let's focus on the user. So at this point we assume:
* in the State there is a field called user, and within the user is contains information, one field being currentUser which stores the current user's email
* if the user hasn't logged in, the user state fields are initially set to null

This is because this is what we have defined in our user reducer.

# Using information from state
to do this we need a few things:
1.import {connect} from 'react-redux';
2.write the mapStateToProps function
3.use connect to connect mapStateToProps and the Component itself
4.destructure the field we want to use in the state as a prop






