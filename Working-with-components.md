## Exporting:

<strong>index.tsx</strong>
```
import * as React 'react'
import styles from './styles'

class MyComponent extends React.Component {

  render(){
    return(
      <MyView />
    )
  }
}

export { MyComponent };
```

<strong>index.tsx</strong>
```
import * as React from 'react'
const MyStatelessFunctionalComponent = (props: IProps) =>{
  return(
     <MyView/>
  )
}

export { MyStatelessFunctionalComponent}
```

<strong>style.ts</strong>

import styled from 'styled-components-native'
export const MyView = styled.View``;


⚠️ If a component has a subcomponent, it should be inside of the own component folder
