```import { Types } from '@redux/types';```
```import { AnyAction } from 'redux';```
```import {```
  ```IStateToProps,```
  ```ITryLoginSuccess,```
```} from '@interfaces/user';```
```import { IGenericErrorAction } from '@interfaces/action';```

```const initialState: IStateToProps = {```
  ```userData: undefined,```
  ```loading: false,```
  ```errorOnLogin: undefined,```
  ```loginSuccess: undefined```
```};```

```export default function user(state: IStateToProps = initialState, action: AnyAction){```
  ```switch(action.type) {```
    ```case Types.USER_TRY_LOGIN_REQUEST:```
      ```return {```
        ```...state,```
       ```loading: true,```
       ```loginSuccess: undefined,```
       ```errorOnLogin: undefined ```
    ```};```
    ```case Types.USER_TRY_LOGIN_SUCCESS:```
      ```return {```
        ```...state,```
        ```userData: (action as ITryLoginSuccess).payload.user,```
        ```errorOnLogin: undefined,```
        ```loading: false,```
        ```loginSuccess: true,```
        ```token:(action as ITryLoginSuccess).payload.token```
      ```};```
    ```case Types.USER_TRY_LOGIN_FAILURE:```
      ```return {```
        ```...state,```
        ```userData: undefined,```
        ```errorOnLogin: (action as IGenericErrorAction).payload.message,```
        ```loginSuccess: false,```
        ```loading: false,```
      ```};```
    ```case Types.USER_LOG_OUT:```
      ```return {```
        ```...initialState```
      ```}```
    ```default:```
      ```return state;```
  ```}```
```}```
