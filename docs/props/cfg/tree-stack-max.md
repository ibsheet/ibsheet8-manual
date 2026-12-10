# TreeStackMax ***(cfg)***

<!-- synonyms: VS Code sticky scroll, 트리 스티키, 트리 행고정, 트리 Level 행고정 -->

> [TreeStack](/docs/props/cfg/tree-stack) 사용할 때 상단에 고정되는 행 개수를 설정합니다.


### Type
`number`

### Options
|Value|Description|
|-----|-----|
|`number`|상단에 고정할 행 개수를 설정합니다 (`default`: 5)|

### Example
```javascript
options.Cfg = {
  SearchMode: 0,
  MainCol : 'Cls',
  // TreeStack 기능 사용
  TreeStack : 1,
  // 상단에 고정되는 행 개수를 3개로 설정
  TreeStackMax: 3,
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
- [TreeStack](/docs/props/cfg/tree-stack)
- [TreeStackClick](/docs/appx/type)

### Since

|product|version|desc|
|---|---|---|
|core|8.4.1.4|기능 추가|
