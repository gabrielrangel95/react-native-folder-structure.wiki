RootNavigator.js is a file that controls the navigation inside the app, using StackNavigator from react-navigation package.

Example:

<strong>RootNavigator.js</strong>
```
import React from 'react';
import { StackNavigator } from 'react-navigation';
import {MyScreen} from './screens'

const RootNavigator = StackNavigator(
  {
    MyScreen: {
      screen: MyScreen,
    }
  }
)
export default RootNavigator;
```