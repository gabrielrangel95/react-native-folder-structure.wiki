<strong>App.tsx</strong>
```
import * as React from 'react';
import { AppNavigator } from './router'
import { Provider, connect } from 'react-redux';
import { connect } from 'react-redux';
import { store } from '@redux'

export default class App extends Component {
  render() {
    return (
      <Provider store={store}>
        <AppNavigator/>
      </Provider>

    );
  }
}
```