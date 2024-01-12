## 버그/에러 내용
useMutation으로 데이터를 삭제하는 Delete 요청 후 다른 데이터를 불러올 때 발생한 오류 <br/>
ex) 플레이리스트 상세 페이지의 데이터를 삭제한 후 다른 플레이리스트 상세 페이지로 이동 시 에러 발생
## 원인
삭제한 데이터가 리액트 쿼리 데이터에 남아있어 발생하는 오류
## 해결 방법
useMutation Delete 요청 성공 시 쿼리 데이터를 제거하는 `queryClient.removeQueries()` 적용

![image](https://github.com/MusicDigging/Mudig_FE/assets/105140201/82f7f2ae-9224-4cf4-a6fd-f243bed5e4ac)

