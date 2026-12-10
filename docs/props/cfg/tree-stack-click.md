# TreeStackClick ***(cfg)***

<!-- synonyms: VS Code sticky scroll, 트리 스티키, 트리 행고정, 트리 Level 행고정 -->

> [TreeStack](/docs/props/cfg/tree-stack) 사용할 때 상단에 고정된 행 클릭을 통해 해당 행으로 스크롤을 이동할지 여부를 설정합니다.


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
  TreeStack : 1,
  // 고정된 행 클릭시 스크롤 이동시키지 않음
  TreeStackClick: 0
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
- [TreeStackMax](/docs/props/cfg/search-mode)
- [TreeStackClick](/docs/appx/type)

### Since

|product|version|desc|
|---|---|---|
|core|8.4.1.4|기능 추가|
