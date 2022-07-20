# useModal 
modal state를 전역으로 관리하지않고 커스텀 훅으로 빼놓아서 modal 사용을 원하는 page에서 useModal이 필요합니다
```javascript
import React, { useState } from 'react';

function useModal() {
  const [isModal, setIsModal] = useState(false);

  const open = () => {
    setIsModal(true);
  };
  const close = () => {
    setIsModal(false);
  };

  return [isModal, open, close];
}

export default useModal;
```

# Modal 컴포넌트
Modal 컴포넌트에 children으로 넣는 형식입니다.
```javascript
const Modal = ({ isModal, close, children }: ModalProps) => {
  return (
    <>
      {isModal && (
        <Container>
          <Styled.Background onClick={() => close()} />
          <Styled.ModalBox>
            <Styled.ExitButton onClick={() => close()}>
              <SVGIcon icon="DeleteIcon" />
            </Styled.ExitButton>
            {children}
          </Styled.ModalBox>
        </Container>
      )}
    </>
  );
};
```

# 컴파운드 컴포넌트
children에 자주 빈번하게 사용되는 구조는 Modal에 컴파운드 컴포넌트 형식으로 지정을 해두었습니다
```javascript
const Title = ({ children }: ChildrenProps) => {
  return (
    <>
      <Styled.TitleText>{children}</Styled.TitleText>
    </>
  );
};

const Description = ({ children }: ChildrenProps) => {
  return (
    <>
      <Styled.DescriptionText>{children}</Styled.DescriptionText>
    </>
  );
};

const BtnContainer = ({ children }: ChildrenProps) => {
  return <Styled.BtnContainer>{children}</Styled.BtnContainer>;
};

const TwoBtnContainer = ({ children }: ChildrenProps) => {
  return <Styled.TwoBtnContainer>{children}</Styled.TwoBtnContainer>;
};

Modal.Title = Title;
Modal.Description = Description;
Modal.BtnContainer = BtnContainer;
Modal.BtnContainers = TwoBtnContainer;
```

# Test
```javascript
import useModal from '@/hooks/useModal';
import ModalComponent from '@/components/shared/Modal';
import React, { useState } from 'react';
import { NextPage } from 'next';
import Button from '@/components/shared/Button';

const ModalPage: NextPage = () => {
  const { isModal, open, close } = useModal();

  const btnClick = () => {
    alert('클릭');
  };

  return (
    <div>
      <ModalComponent isModal={isModal} close={close}>
        <ModalComponent.Title>
          포스트 미리보기 이것도 보여줄게요
        </ModalComponent.Title>
        <ModalComponent.Description>상세 내용</ModalComponent.Description>
        <ModalComponent.BtnContainer>
          <Button
            size="lg"
            type="button"
            variant="outline"
            css={`
              width: 100%;
              margin-top: 2rem;
            `}
            onClick={() => close()}
          >
            닫기
          </Button>
        </ModalComponent.BtnContainer>
        <ModalComponent.BtnContainers>
          <Button
            size="lg"
            type="button"
            variant="outline"
            css={`
              width: 100%;
              margin-top: 2rem;
            `}
            onClick={() => close()}
          >
            닫기
          </Button>
          <Button
            size="lg"
            type="submit"
            css={`
              width: 100%;
              margin-top: 2rem;
            `}
            onClick={() => btnClick()}
          >
            로그인
          </Button>
        </ModalComponent.BtnContainers>
      </ModalComponent>

      {/* <ModalComponent 
        isModal={isModal} 
        close={close} 
        tit='' 
        sum='', 
        onClick={btnClick}
        closeText='닫'
        actionText='열'
        state={img}
        setState={setImg}
      /> */}

      <button onClick={() => open()}>클릭미</button>
      <button onClick={() => close()}>닫힌다</button>
    </div>
  );
};

export default ModalPage;
```
