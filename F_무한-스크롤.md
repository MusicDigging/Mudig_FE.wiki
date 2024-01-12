## 적용 이유
랜덤 뮤비 감상 시 무한 스크롤을 적용하여 스크롤 이벤트 발생 시 자연스럽게 새로운 뮤비들을 로드하여<br/>
사용자가 이탈하지 않고 계속해서 콘텐츠를 둘러볼 수 있도록 하기 위해 적용하였습니다.
## 사용 방식
**Intersection Observer API** 라이브러리를 이용하여 무한스크롤을 구현하였습니다.
- `useRef()`를 사용하여 `targetRef` 객체를 만들고 `IntersectionObserver`를 활용하여 사용자의 화면이 끝나갈떄를 감지하여 새로운 뮤비 정보 데이터를 추가로 호출합니다.
- `useEffect` 훅을 사용하여 컴포넌트가 렌더링될 때마다 무한 스크롤 이벤트를 감지합니다.
- 더이상 보여줄 데이터가 없다면 토스트 메시지를 통해 데이터 호출이 끝났음을 알려줍니다.

## 코드
**랜덤뮤비 코드중 일부**
```jsx
import { useRandomMv } from '../../hooks/queries/useRandomMv';
export default function RandomMusic() {
  const { mutate: getRandomMv } = useRandomMv();
  const [id, setId] = useState([]);
  const selectId = id.join(',');
  const targetRef = useRef(null);

  useEffect(() => {
    const fetchRandomMv = async () => {
      const data = { selectId, page };

      getRandomMv(data, {
        onSuccess: (newVideoData) => {
          if (newVideoData.length === 0) {
            setIsEnd(true);
            return;
          }
          //받아온 뮤비들의 id값 갱신하여 [id, setId] 에 저장
          const dataId = newVideoData.map((video) => video.id);
          setId((prevId) => [...prevId, ...dataId]);
          setPage((prevPage) => prevPage + 1);
          //기존 비디오랑 새로 받아오는 비디오
          setAllVideos((prevVideos) => [...prevVideos, ...newVideoData]);
        },
        onError: (error) => {
          console.error('랜덤뮤비 불러오기 실패', error);
        },
      });
    };

    const observerCallback = async ([entry]) => {
      if (entry.isIntersecting) {
        await fetchRandomMv();
      }
    };

    const observerOptions = {
      threshold: 1,
    };

    const observer = new IntersectionObserver(
      observerCallback,
      observerOptions,
    );

    if (targetRef.current) {
      observer.observe(targetRef.current);
    } else if (!isEnd) {
      // 더 이상 데이터가 없는 경우
      InfoToast.fire({
        icon: 'info',
        title: '더 이상 보여줄 뮤비 정보가 없습니다!',
      });
    }

    return () => {
      observer.disconnect();
    };
  }, [page]);
  return (
    <>
      {toast && (
        <Toast setToast={setToast} text={toast.content} type={toast.type} />
      )}
      <MainHeader />

      <PlayerWrap>
        {allVideos &&
          allVideos.map((video, index) => (
            <PlayerBox id={video.id} key={index}>
              <VideoPlayer url={video.information} />
              <VideoInfo
                title={video.song}
                views={video.singer}
                onAddButtonClick={() => handleAddButtonClick(video.id)}
              />
            </PlayerBox>
          ))}

        <div ref={targetRef} />
        {modalOpen && <AddModal videoId={videoId} />}
        <MoveToTopButton></MoveToTopButton>
      </PlayerWrap>
    </>
  );
}
```