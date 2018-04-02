## Exporting:

<strong>MyComponent.js</strong>
```
import React, {Component } from 'react'
import styles from './MyComponent'

class MyComponent extends Component{

  render(){
    return(
      
    )
  }
}

export { MyComponent };
```

<strong>MyStatelessFunctionalComponent.js</strong>
```
import React from 'react'
const MyStatelessFunctionalComponent = (props) =>{
  return(

  )
}

export { MyStatelessFunctionalComponent}
```

<strong>MyComponentStyle.js</strong>
```
import { StyleSheet } from 'react-native'
export default StyleSheet.create({
  logoNavBar:{
    width: 190,
    height: 20
  }
})
```