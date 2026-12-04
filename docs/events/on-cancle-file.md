# onCancelFile ***(event)***

<!-- synonyms: 파일 선택 취소, 파일 업로드 취소, 파일 선택창 닫기, on-cancel-file, cancel file, file upload cancel -->

> `Type:File` 셀에서 파일 업로드 할 때, 파일 선택 창의 파일 선택 취소 혹은 닫기 후 발생합니다.  
> [loadExcel](/docs/funcs/excel/load-excel), [loadText](/docs/funcs/excel/load-text), [importData](/docs/funcs/core/import-data) 함수의 파일 선택 창에서 취소하거나 닫아도 발생합니다. 이때는 `row`, `col`이 전달되지 않습니다.

### Syntax
```
    onCancelFile  : function(paramObject) {

    }
or
    sheet.bind("onCancelFile " , function(paramObject) {});
```

### Parameters
| Name | Type | Description |
|----------|-----|------------|
|sheet|`object`|시트 객체|
|row|`object`|	셀이 위치한 데이터 로우 객체<br/>`Type:File` 셀에서 취소한 경우에만 전달됩니다.|
|col|`string`|셀의 열이름<br/>`Type:File` 셀에서 취소한 경우에만 전달됩니다.|


### Return
***none***

### Example
```javascript
options.Events = {
  // 파일 업로드 창에서 취소하는 시점에 취소 alert 띄우기
  onCancelFile: function(evtParam) {
    if (evtParam.row) {
      // Type:File 셀에서 취소
      alert(evtParam.col + ' 열 파일 선택 취소');
    } else {
      // loadExcel, loadText, importData 에서 취소
      alert('업로드 파일 선택 취소');
    }
  }
}
```

### Read More
- [loadExcel method](/docs/funcs/excel/load-excel)
- [loadText method](/docs/funcs/excel/load-text)
- [importData method](/docs/funcs/core/import-data)
- [엑셀 업로드 이벤트 발생 순서](/docs/events/13-excel-up-event-flow)

### Since

|product|version|desc|
|---|---|---|
|core|8.1.0.86|기능 추가|
|core|8.3.0.9|`importData` 파일 선택 창에서 취소 시 발생|
|excel|1.1.19|`loadExcel`, `loadText` 파일 선택 창에서 취소 시 발생|
