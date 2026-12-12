## 뮤테이션이란 ?
- 서버의 데이터를 바꾸는 요청이다. 작성, 수정, 삭제가 여기에 든다
- 데이터를 읽기만 하는 쿼리(Query)와 짝을 이루는 말이다
- React Query에서는 `useMutation` 으로 보내고, 요청이 끝나면 관련 쿼리를 무효화해 화면을 최신으로 맞춘다. 아래 예의 `onSettled` 는 성공과 실패 모두에서 실행된다

### 뮤테이션 (Mutation)
사전적 의미는 변화, 변경이다. 생물학에서는 돌연변이를 뜻한다. 라틴어 mutatio(바꿈)에서 왔고, 이 말은 mutare(바꾸다)에서 나왔다. 영어에는 14세기 후반 고대 프랑스어를 거쳐 들어왔고, 유전학의 돌연변이 뜻은 1894년부터 쓰였다(Online Etymology Dictionary mutation). [불변](../../프로그래밍%20기초(Programming%20Basics)/불변(Immutable)/README.md)의 mutable과 같은 뿌리다.

공학적으로는 데이터를 바꾸는 작업을 말한다. 데이터를 묻기만 하는 쿼리와 달리, 서버 쪽에 흔적을 남긴다.

도서관에 비유하면, 책을 찾아 읽는 것은 쿼리이고 책을 기증하거나 빌려 가는 것은 뮤테이션이다. 뮤테이션 뒤에는 도서 목록을 다시 확인해야 한다.

<br/>

## 어떻게 동작할까
React Query의 쿼리는 컴포넌트가 마운트되면 알아서 실행되지만, 뮤테이션은 버튼을 누를 때처럼 `mutate` 를 직접 불러야 나간다.

```ts
const queryClient = useQueryClient()

const addTodo = useMutation({
  mutationFn: (text: string) => axios.post('/api/todos', { text }),
  onSettled: () => queryClient.invalidateQueries({ queryKey: ['todos'] }),
})

addTodo.mutate('장보기')
```

위 코드는 TanStack Query 문서의 예를 줄인 것으로, 실행해 보지는 않았다. 뮤테이션이 성공하든 실패하든 끝나면 `invalidateQueries` 로 `['todos']` 쿼리를 오래된 것으로 표시한다. 그 쿼리를 쓰는 화면이 있으면 목록을 다시 가져와 새 항목이 보인다(TanStack Query 문서 Query Invalidation).

<br/>

## 읽는 법
mutation은 뮤테이션으로 읽는다. 강세는 "테이"에 둔다(사전 원문 대조는 확인 필요). mutate는 뮤테이트다.

<br/>

## 이 용어가 나오는 노트
- [React Query 요청 위치](../../../NextJS/React%20Query%20요청%20위치(Where%20to%20Fetch%20with%20React%20Query)/README.md)는 데이터를 바꾸는 요청과 그 뒤의 다시 가져오기를 클라이언트에서 처리하는 기준을 다룬다
- [React Query](../../../Libraries/ReactQuery/README.md)의 TODO에 `useMutation` 과 `invalidateQueries` 정리가 남아 있다

[용어집 목차](../../README.md)
