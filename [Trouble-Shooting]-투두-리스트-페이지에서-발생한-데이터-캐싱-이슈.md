
## 🚨 Trouble

서버 컴포넌트에서 fetch한 데이터를 props로 받아 사용하는 과정에서 데이터 업데이트가 반영되지 않는 문제 발생



## 🛠 Attempt

Next.js의 SSG(Static Site Generation) 방식으로 인해, 빌드 타임에 캐싱된 데이터가 이후에도 그대로 유지되면서 발생했기 때문에 다양한 렌더링 옵션을 검토.

처음에는 SSR(Server-Side Rendering)을 고려했지만, 비교적 단순한 todo 리스트 데이터를 다루고 있어 CSR(Client-Side Rendering) 선택.



## 🔓 Solution

CSR 방식을 사용하여 데이터를 fetch하고, 페이지 로드 후 실시간으로 업데이트할 수 있도록 구현.

이를 통해 사용자에게 항상 최신의 todo 리스트를 제공할 수 있었고, 성능과 사용자 경험 모두에서 긍정적인 결과 도출.