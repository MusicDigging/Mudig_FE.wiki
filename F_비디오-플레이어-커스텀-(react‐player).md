## 적용 이유

사용자가 재생을 직접 제어하고 디자인에 따라 커스텀 된 비디오 플레이어 화면을 보여주기 위해 **react‐player** 라이브러리를 도입하였습니다.
- react-player는 영상 요소로 플레이어를 구현할 때 사용하는 라이브러리 중 하나로, 타입 정의 스크립트를 제공한다고 하여 <br/>이후 TypeScript로의 마이그레이션을 고려해 react-player를 선택했습니다.
## 사용 방식
- **재생**, **일시정지**, **슬라이더**(ProgressBar)를 통해 사용자가 비디오 플레이어를 직접 제어할 수 있도록 구현했습니다.
- 플레이리스트 목록에서 해당 음악 선택 혹은 현재 음악 종료 시 자동으로 **다음** **곡** **재생** **기능**을 구현했습니다.
- `range` type의 `input` 태그를 활용하여 비디오의 재생 상태를 보여주고 재생 위치를 조절할 수 있는 **슬라이더**(ProgressBar)를 구현했습니다.

## 코드 
```jsx
export default function MusicPlayer(props) {
  const { pause, setPause, musicList, currMusic, setCurrMusic } = props;
  const playerRef = useRef(null);
  const [ready, setReady] = useState(false);
  const [played, setPlayed] = useState(0);
  const [duration, setDuration] = useState(0);

  const onEnded = () => {
    if (currMusic === musicList.length - 1) setReady(false);
    else setCurrMusic((prev) => prev + 1);
  };

  //  현재 재생 시간과 전체 비디오 시간 포맷 설정
  function formatTime(seconds) {
    const minutes = Math.floor(seconds / 60);
    seconds = Math.floor(seconds % 60);
    return `${minutes}:${seconds < 10 ? '0' : ''}${seconds}`;
  }

  return (
    <MusicPlayerWrap>
      <ReactPlayer
        url={musicList[currMusic]}
        ref={playerRef}
        className='player'
        playing={!pause} // 재생 상태, true = 재생중 / false = 일시 중지
        controls={false} // 유튜브 재생바 노출 여부
        width='100%'
        height='100%'
        onPlay={() => setPause(false)}
        onPause={() => setPause(true)}
        onEnded={onEnded} // 현재 영상 종료 시
        onReady={() => setReady(true)} // 영상이 로드되어 준비된 상태
        onDuration={setDuration} // 총 재생 시간
        onProgress={({ played }) => !pause && setPlayed(played)} // 현재 재생 시간
      />
      {ready && (
        <ProgressBar>
          <time dateTime='P1S'>{formatTime(played * duration)}</time>
          <input
            type='range'
            min='0'
            max='0.999999'
            step='any'
            value={played}
            style={{ '--progress': `${played * 100}%` }}
            onChange={(e) => {
              setPlayed(parseFloat(e.target.value));
              playerRef.current.seekTo(parseFloat(e.target.value));
            }}
          />
          <time dateTime='P1S'>{formatTime(duration)}</time>
        </ProgressBar>
      )}
    </MusicPlayerWrap>
  );
}
```