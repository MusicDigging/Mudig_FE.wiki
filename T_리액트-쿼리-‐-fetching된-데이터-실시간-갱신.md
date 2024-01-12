## GET - `refetch()` 메서드를 통한 갱신
해당 쿼리에 해당하는 데이터를 서버로부터 다시 가져올 때 사용
- 검색 페이지 - 1번 검색 후 재검색 요청 시 재검색 된 keyword에 해당하는 데이터로 갱신되지 않는 오류 발생
```jsx
export const useSearch = (query) => {
  const { data, isLoading, refetch } = useQuery(
    'get-search',
    () => {
      return privateInstance.get(`/playlist/search/?query=${query}`);
    },
    { select: (response) => response.data },
  );
  return { data, isLoading, refetch };
};

export default function SearchResult() {
  const { keyword } = useParams();
  const { data, isLoading, refetch } = useSearch(keyword);
  useEffect(() => {
    refetch();
  }, [keyword]);

  //...
}
```
`useQuery` 훅에서 `refetch` 메서드를 반환한 후, 컴포넌트 내 `useEffect` 훅 내부에서 `refetch` 메서드를 호출하여 `keyword`값이 변경될 때마다 `'get-search'` 쿼리가 다시 실행되어 최신의 검색 결과를 가져오게 함.
<br/><br/>
## POST/PUT/DELETE - 쿼리를 무효화하는 명령어 `queryClient.invalidateQueries()`를 사용하여 갱신
프로젝트 진행 중, API를 통해 데이터를 POST하거나 DELETE할 때, 요청은 성공적으로 처리되었으나, 현재 화면에 변화된 데이터가 반영되지 않는 문제에 직면했습니다.<br/> 이는 페이지 컴포넌트 내의 각 요소 컴포넌트가 변경사항을 감지하고 업데이트하지 못하는 문제로 밝혀졌습니다.<br/>
이 문제를 해결하기 위해,`queryClient`의 `invalidateQueries` 기능을 활용해 GET 요청 때 생성한 쿼리 키에 해당하는 캐시된 데이터를 무효화하여,<br/> 쿼리가 실행될 때 캐시를 사용하지 않고 서버로부터 새로운 데이터를 가져와 데이터를 즉시 갱신하는 방법으로 해결하였습니다.
- 구현 과정: 버튼 클릭 시 `create mutation`을 실행하고, `onSuccess` 콜백 함수에서 `invalidateQueries()`를 호출하도록 설정했습니다.
- 결과: 이 방법을 적용한 결과, `invalidateQueries()`가 자동으로 최신 값으로 데이터를 다시 가져오는 작업을 수행하게 되었고, 이는 화면에 실시간으로 데이터가 업데이트되는 효과를 가져왔습니다.
```jsx
  const useFollowUser = () => {
    const queryClient = useQueryClient();

    const postFollow = useMutation(
      (userId) => privateInstance.post(`/user/${userId}/follow/`),
      {
        onSuccess: () => {
          // 팔로잉 목록 쿼리 갱신
          queryClient.invalidateQueries('get-following');
          queryClient.invalidateQueries('get-follower');
          queryClient.invalidateQueries('get-profile');
        },
      },
    );
```