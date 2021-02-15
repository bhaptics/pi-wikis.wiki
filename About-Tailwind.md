![Screen Shot 2021-02-15 at 3 38 54 PM](https://user-images.githubusercontent.com/16329817/107913661-2cb04000-6fa4-11eb-8979-990c3ca8b771.png)

## 호버시 투명도 .75 효과, x 패딩: 16px, y패딩: 8px, 그외 보더 관련버튼을 만들때

 - 테일윈드
```
<button className={'border px-4 py-2 rounded hover:opacity-75'}>Click me</button>
```
- 전통적인 방식에 약간의 라이브러리조합
```
<button
        css={css`
          border: 1px solid black;
          border-radius: .25rem;
          &:hover {
            opacity: .75;
          }
          padding: 8px 4px;
        `}
        >
        Click me
      </button>
```
 ## 여기에 더해서 만약 반응형을 고려해서 1024px 미만에서 호버시 투명도 .5 효과, x 패딩: 8px, y패딩: 4px 를 주고싶은 경우  
- 테일윈드
```
<button className={'border px-2 py-1 lg:px-4 lg:py-2 rounded hover:opacity-50 lg:hover:opacity-75'}>Click me</button>
```
- 전통적인 방식에 약간의 라이브러리조합
```
<button
        css={css`
          @media(max-width: 1023px) {
            border: 1px solid black;
            border-radius: .25rem;
            &:hover {
              opacity: .5;
            }
            padding: 4px 2px;
          }
          border: 1px solid black;
          border-radius: .25rem;
          &:hover {
            opacity: .75;
          }
          padding: 8px 4px;
        `}
        >
        Click me
      </button>
```
### 반응형 옵션이 더 들어가면 그만큼 복잡도(@media 옵션)와 유지하는데 어려움이 늘어납니다.

> 각자가 기존의 방식이 있기 때문에 처음부터 디자이너가 테일윈드에 다 맞추는 것은 디자인하는데 장애요소가 될 수 있습니다.  
따라서 가장 간단하면서도 많이 쓰이는 패딩, 마진 부분을 테일윈드에 맞게 디자인이 이뤄진다면 개발 시간및 유지 보수에 이점이 있을수 있습니다.  
문서가 px 단위가 아닌 rem/em 단위를 이용하기 때문에 프로그램단에서 자동으로 적용(px to rem 단위 변환)이 안된다면 필요시 [px-rem 단위 컨버터](https://nekocalc.com/px-to-rem-converter) 를 이용할 수 있습니다.

- 패딩 - [참조](https://tailwindcss.com/docs/padding)  
- 마진 - [참조](https://tailwindcss.com/docs/padding)

### 참조  
___ 
- 각 수치는 설정에서 변환가능합니다. 
    - 예 - 브레이크포인트(모바일, 데스크탑)
    ```
      sm: '640px',
      md: '768px',
      lg: '1024px',
      xl: '1280px',
      '2xl': '1536px',
    ```