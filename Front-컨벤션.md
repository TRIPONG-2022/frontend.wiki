Code Convention


# import 순서
1. 라이브러리 import는 외부 라이브러리에서 내부 라이브러리 순서로 진행한다. 
2. 비슷한 라이브러리가 붙어 있도록 정리한다.
3. 내부 라이브러리 중 path alias(절대경로)로 가져온 것을 상단에 배치한다.
4. Styled 파일 import는 최하단에 배치한다.

``` javascript
import React, { SetStateAction, useRef } from 'react';

import { POST_CATEGORIES } from '@/constants/post-category';
import { PostCategory } from '@/types/post';
import PostCategoryContent from './PostCategoryContent';
import useScrollUp from './useScrollUp';

import * as Styled from './PostCategoryTap.styled';
```

# Component와 page Props type 네이밍
Component와 page에 Props type 네이밍은 해당 Compoent이름에 접미사로 Props를 붙여준다

``` javascript
interface ReplyItemProps {
  ...
}

export default function ReplyItem({...}:ReplyItemProps) {
  ...
}

```

# Styled Component 태그 네이밍 컨벤션 

### 박스요소 
1. Component 최상단 박스요소는 해당 Component이름에 접미사로 Container로 붙여준다.
2. Container 내부에 박스요소는 깊어질수록 Wrapper > Area > Box > Body 순으로 사용한다.
3. 하지만 Wrapper 보다 더 깊어지는 경우에는 Component 분리를 고려해보도록 한다. 

```javascript
<[컴포넌트명]+Container>
  <[컴포넌트명]+Wrapper>
     ...
  </[컴포넌트명]+Wrapper>
</[컴포넌트명]+Container>
```

### 리스트요소
`ul = List` `li = Item` 으로 접미사를 붙여준다.

``` javascript
ex)
<UserList> : (ul)
<UserItem> : (li)
```

# 파일 네이밍 

### Component 파일 네이밍
- Component는 파스칼케이스로 작성을 한다.
- Component에 대한 Styled 파일은 해당 파일 네이밍에 `.styled`를 붙여준다

### hooks, Redux Slice 파일 네이밍
hooks, Redux Slice는 카멜케이스로 작성을 한다.
### 그 외 (page 파일, types 파일, util 파일 등등)
케밥케이스로 작성을 한다.








