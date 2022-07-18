# createSlice
기존에 redux에서 action과 reducer를 정의하고 생성하는 번거로움을 줄이고자 redux-toolkit에 createSlice를 사용하였습니다. 
<br/>
_createSlice를 이용하면 action과 reducer를 한번에 압축해서 생성할 수 있습니다_
``` javascript
const initialState = { counter: 0 };

const exampleCounterSlice = createSlice({
  name: 'counter',
  initialState,
  reducers: {
    increment(state) {
      state.counter = state.counter + 1;
    },
    decrement(state) {
      state.counter = state.counter - 1;
    },
    makeOne(state) {
      state.counter = 1;
    },
  },

  extraReducers: {
    // 여기서 action이 server store 이다
    [HYDRATE]: (state, action) => {
      console.log('state', current(state));
      console.log('action', action);
      if (!action.payload.exampleCounter.counter) {
        return state;
      }
      console.log('ssr에서 dispatch 반영', action);
      state.counter = action.payload.exampleCounter.counter;
    },
  },
});
```
- name : 해당 모듈의 이름을 작성합니다.
- initialState : 해당 모듈의 초기값을 세팅합니다.
- reducers : 리듀서를 작성합니다. 이때 해당 리듀서의 키값으로 액션함수가 자동으로 생성됩니다..
- extraReducers : 액션함수가 자동으로 생성되지 않는 별도의 액션함수가 존재하는 리듀서를 정의합니다. (선택 옵션 입니다.)

`extraReducers`는 `createSlice`가 생성한 액션 타입 외 다른 액션 타입에 응답할 수 있도록 합니다. 슬라이스 리듀서에 맵핑된 내부 액션 타입이 아니라, 외부의 액션을 참조하려는 의도를 가지고 있습니다.
추후에 비동기 액션을 생성하는 `createAsyncThunk` 함수와의 조화를 생각해 볼 수도 있다..

# store
configureStore로 Store를 만들고, next-redux-wrapper 라이브러리 설정으로 createWrapper를 사용

### configureStore
기존 redux createStore의 생성할 경우 미들웨어가 한개 이상이라면 `applyMiddleware` 를 통해 미들웨어를 합쳐야 하는 부분과 개발도구 확장 프로램인 `redux-devtools-extension` 을 사용하려면 사용하는 `composeWithDevTools` 를 통해 또다시 middleware 를 추가해야하는등 아래 예제 코드와 같은 번거로움을 줄이기 위해 `configureStore` 사용

### wrapper
SSR 에서도 store 사용을 위해 설정

```javascript
// store/index.ts
import { configureStore } from '@reduxjs/toolkit';
import { createWrapper } from 'next-redux-wrapper';
import exampleCounterReducer from './slice/exampleCounterSlice';

const makeStore = () =>
  configureStore({
    reducer: { exampleCounter: exampleCounterReducer },
    devTools: process.env.NODE_ENV !== 'production',
  });

const wrapper = createWrapper(makeStore);

export default wrapper;

export type Appstore = ReturnType<typeof makeStore>;
export type RootState = ReturnType<Appstore['getState']>;

```

```javascript 
// _app.tsx
import type { AppProps } from 'next/app';
import { ThemeProvider } from 'styled-components';
import theme from '@/styles/theme';
import GlobalStyle from '@/styles/global';
import wrapper from 'store';

function MyApp({ Component, pageProps }: AppProps) {
  return (
    <ThemeProvider theme={theme}>
      <GlobalStyle />
      <Component {...pageProps} />
    </ThemeProvider>
  );
}

export default wrapper.withRedux(MyApp);

```

# test페이지

```javascript
// pages/reduxtest.tsx
import { NextPage } from 'next';
import React from 'react';
import { useDispatch, useSelector } from 'react-redux';
import { increment, decrement, makeOne } from 'store/slice/exampleCounterSlice';
import type { RootState } from 'store';
import wrapper from 'store';

interface ReduxTestPageProps {
  counter: number;
}

const ReduxTestPage: NextPage<ReduxTestPageProps> = () => {
  const selectCount = useSelector(
    (state: RootState) => state.exampleCounter.counter,
  );
  const dispatch = useDispatch();

  return (
    <>
      <p>useSelector 카운트 {selectCount}</p>
      <button onClick={() => dispatch(increment())}>증가</button>
      <button onClick={() => dispatch(decrement())}>감소</button>
    </>
  );
};

export const getServerSideProps = wrapper.getServerSideProps(
  (store) =>
    async ({ req, res, ...ets }) => {
      store.dispatch(makeOne());
      const counter = store.getState().exampleCounter.counter;
      console.log(counter);
      return { props: {} };
    },
);

export default ReduxTestPage;

```
```javascript
  extraReducers: {
    // 여기서 action이 server store 이다
    [HYDRATE]: (state, action) => {
      console.log('state', current(state));
      console.log('action', action);
      if (!action.payload.exampleCounter.counter) {
        return state;
      }
      console.log('ssr에서 dispatch 반영', action);
      state.counter = action.payload.exampleCounter.counter;
    },
  },
```
SSG, SSR 코드가 존재하면, HYDRATE 액션이 실행이 된다. 

state에는 기존 client store가 유지되어 담겨있고, action에는 SSG SSR에서 실행된 server store 데이터가 담겨있다.

필요에 맞게 client와 server store를 잘 병합하여 사용!


