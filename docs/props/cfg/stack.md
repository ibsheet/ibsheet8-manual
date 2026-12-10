# Stack ***(cfg)***

<!-- synonyms: 행 고정, 스택 고정, 체크 행 고정, 상하단 고정, 스틱키 행, stack, pin row, sticky row, freeze row, checkbox stack -->

> [Type](/docs/appx/type)이 `Bool` 인 열에서 체크를 통해 화면의 상/하단에 행을 고정시키는 기능 입니다. 
>
> 해당 속성을 설정하면 클릭을 통해 행을 고정 / 고정 해제 할 수 있습니다.
>




### Type
`string`

### Options
|Value|Description|
|-----|-----|
|`string`|고정 기능 사용할 컬럼의 Name 설정|

### Example
```javascript
options.Cfg = {
  SearchMode: 0,
  // 체크된 행을 고정하는 Bool 타입 컬럼의 Name을 설정
  Stack : 'StackColumn'
};
options.Cols = [
    ...
    { Type: "Bool", Header: "고정행", Name: "StackColumn", ... },
    ...
];
```

### Read More
- [StackMax](/docs/props/cfg/stack-max)

### Since

|product|version|desc|
|---|---|---|
|core|8.4.1.4|기능 추가|
