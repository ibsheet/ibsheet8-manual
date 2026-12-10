# TreeStack ***(cfg)***

<!-- synonyms: VS Code sticky scroll, 트리 스티키, 트리 행고정, 트리 Level 행고정 -->

> 트리 시트에서 VS Code 의 `sticky scroll` 과 유사한 기능을 사용할 수 있도록 설정합니다. <br/>
> 스크롤 위치에 맞춰 현재 항목의 상위 계층을 상단에 고정 표시하거나, 고정된 상위 노드 클릭 시 해당 위치로 스크롤 이동 기느을 제공합니다.


### Type
`boolean`

### Options
|Value|Description|
|-----|-----|
|`0`|기능 사용하지 않음(`default`)|
|`1`|기능 사용|

### Example
```javascript
options.Cfg = {
  SearchMode: 0,
  MainCol : 'Cls',
  // TreeStack 기능 사용
  TreeStack : 1
};
options.Cols = [
      {
        Header: '생산자물가지수',
        Type: 'Text',
        Name: 'Cls',
        MinWidth: '200',
        Align: 'Left',
        RelWidth: 1,
        CanEdit: 1
      },
      ...
];
```

### Read More
- [TreeStackMax](/docs/props/cfg/tree-stack-max)
- [TreeStackClick](/docs/props/cfg/tree-stack-click)

### Since

|product|version|desc|
|---|---|---|
|core|8.4.1.4|기능 추가|
