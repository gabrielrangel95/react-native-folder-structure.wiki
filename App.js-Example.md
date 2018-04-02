<strong>App.js</strong>
```
import React, {Component} from 'react';
import RootNavigator from './RootNavigator'
import { Provider, connect } from 'react-redux';
import { connect } from 'react-redux';

export default class App extends Component {
  render() {
    return (
      <Provider store={store}>
        <Root>
          <RootNavigator/>
        </Root>
      </Provider>

    );
  }
}
```