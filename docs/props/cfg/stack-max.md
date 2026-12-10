# StackMax ***(cfg)***

<!-- synonyms: 행 고정 개수 설정, 스택 고정 개수 설정, 고정 개수 -->

> [Stack](/docs/props/cfg/stack)을 사용할 때, 상단/하단에 고정되는 행의 최대 개수를 설정합니다. 



### Type
`number`

### Options
|Value|Description|
|-----|-----|
|`number`|최대로 고정할 행 개수를 설정(`default`: 10)|

### Example
```javascript
options.Cfg = {
  SearchMode: 0,
  // 체크된 행을 고정하는 Bool 타입 컬럼의 Name을 설정
  Stack : 'StackColumn',
  // 고정시킬 수 있는 행의 개수를 5개로 설정합니다.
  StackMax: 5
};
options.Cols = [
    ...
    { Type: "Bool", Header: "고정행", Name: "StackColumn", ... },
    ...
];
```

### Read More
- [Stack](/docs/props/cfg/stack)

### Since

|product|version|desc|
|---|---|---|
|core|8.4.1.4|기능 추가|
