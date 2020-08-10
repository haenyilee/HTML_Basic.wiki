# MarkUP Lang
  - XML , WML , HDML : 사용자 정의
  - HTML : 사용자 정의가 없다.

# 태그의 종류
- <> : 여는 태그 
  - <div>
- </> : 닫는 태그
  - </div>
- </> : 단독 태그
  - <img src=""/>
  - 태그와 속성
  - 닫는 태그가 없음

# 지원하는 태그
1. 문자관련
  1. 제목을 출력하는 태그
    - <h1> ~ <h6>
  2. 강조체
    - <strong>글자가 오는 자리</strong> , <em>
  3. 글자
    - <font>

2. 목록출력
  - <dl> data list => <dt> data table <dd> datadata
  - <table> => <tr> ROW <td> 실제 데이터
  - 대소문자 구분
  - 에러가 없다
  - <img src="이미지 주소">

```
<dl>
  <dt>감독</dt>
  <dd>감독명></dd>
</dl>
```

```
<table>
  <tr> => ROW
    <td> => 실제 데이터
    </td>
  </tr>
</table>
```