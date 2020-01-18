`<></>`로 공백의 태그 생성시 div 태그가 생성 되지 않는다.
무작정 `<></>`를 사용하게 되면, <div> 태그가 생성 되고, 이로 인하여 <React.Fragement>를 사용하는 줄 알았지만 오해였다.

검색해보니,  `<></>` 태그 생성시 별다른 태그가 생성되지 않고 묶이는 것으로 알게 되었다. [(React 단축 문법)](https://ko.reactjs.org/docs/fragments.html#short-syntax)

Fragement와 <></> 차이는 key를 입력이다.

```
function Glossary(props) {
  return (
    <dl>
      {props.items.map(item => (
        // React는 `key`가 없으면 key warning을 발생합니다.
        <React.Fragment key={item.id}>
          <dt>{item.term}</dt>
          <dd>{item.description}</dd>
        </React.Fragment>
      ))}
    </dl>
  );
}
```

위 항목에서 `React.Fragment` 대신 <></> 를 사용하게 될 때, 해당 컴포넌트에 key값을 넣어줄 수 없기 때문에 React에서는 경고를 출력 할 것이므로 key입력이 필요할 때는 React.Fragement를 사용하면 되고, 그 외 상황에서는 <></> 공백 태그를 사용하는게 좋을 것 같다.