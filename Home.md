<div align="center">

![iMac 24 inch](https://github.com/user-attachments/assets/3d637f13-344d-4e9c-837c-3f930acb7bab)

# JSIX - Vanilla Project

### "오늘의 메뉴 추천 룰렛"

</div>

<br />

## 💻 프로젝트 개요

- **오늘의 메뉴 추천 룰렛**은 메뉴 선택을 쉽고 재미있게 도와주는 웹 애플리케이션입니다.
- 사용자가 직접 메뉴를 입력하거나, **카테고리** 기반 /  **상황** 기반 / **날씨** 기반 추천을 통해 메뉴를 고를 수 있으며, 선택된 메뉴로 **맛집 검색** 또는 **레시피 보기** 기능을 이용할 수 있습니다. 

<br />

## 📊 프로젝트 플로우차트

![image](https://github.com/user-attachments/assets/188884c8-7c4d-499f-9b6a-48c5f013ffd9)

<br />

## 🗂 프로젝트 구조

```
JS-06-JSIX/
├──📁 public/
│ └──📁 assets/
│ ├── 📁 icon/
│ └── 📁 img/

├── src/ # 소스 코드
│ ├── 📁 components/
│ │ ├── ButtonManager.ts   # 버튼별 이벤트 연결, 날씨 추천 인스턴스 생성 컴포넌트
│ │ ├── LinkShare.ts   # 링크 복사, 카카오톡 공유 컴포넌트
│ │ ├── MenuHistory.ts   # 최근 추천 메뉴 기록/표시 컴포넌트
│ │ ├── MenuManager.ts   # 메뉴 필터링, 룰렛 데이터 처리, UI 렌더링 컴포넌트
│ │ ├── Modal.ts    # 추천 결과 모달 생성 및 각종 부가 기능
│ │ ├── RouletteWheel.ts   # 룰렛 그리고 돌리는 컴포넌트
│ │ └── WeatherFoodRecommender.ts   # 위치/날씨 기반 메뉴 추천, 관련 모달 표시

│ ├── 📁 data/
│ │ └── menuList.ts   # 메뉴 리스트

│ ├── 📁 styles/
│ │ ├── custom.css
│ │ ├── global.css
│ │ ├── homePage.css
│ │ └── reset.css

│ └── main.ts   # 앱 초기화, 카카오 API, 이벤트 바인딩, 아이콘 생성

├── README.md
├── index.html   # 앱의 HTML 진입점
├── .env
├── .gitignore
├── vite.config.js
├── tsconfig.json
├── package.json
├── package-lock.json
└── 기타 설정 파일들 (.prettier, .eslintrc 등)
```

<br />

## 💡 주요기능 

### 1. 카테고리별 메뉴 불러오기 🍱

- **종류**: 한식, 중식, 일식 등 미리 정의된 음식 종류에서 선택할 수 있습니다.
- **상황**: 혼밥, 데이트, 회식 등 다양한 식사 상황에 맞춰 메뉴를 필터링할 수 있습니다.
- 선택된 종류와 상황 조합에 따라 해당 카테고리에서 무작위로 8개의 메뉴를 자동으로 추천합니다.
- 사용자가 원하는 메뉴를 임의로 정할 수도 있습니다.

<details>
<summary><b>카테고리, 상황별 필터 UI</b></summary>
<table>
  <tr>
    <td align="center"><img src="https://github.com/user-attachments/assets/f6088430-bb74-4e43-bd32-f266a949be7f"/></td>
    <td align="center"><img src="https://github.com/user-attachments/assets/8c8c97d9-1679-40d7-8d75-dcd9c82e8e46"/></td>
  </tr>
</table>
</details>

### 2. 룰렛 돌리기 🎯

- **룰렛 돌리기** 버튼을 누르면 미리정해진 리스트 중 메뉴 하나를 선택합니다.
- 선택된 메뉴는 모달로 결과와 함께 이미지로 출력
- **맛집찾기**, **레시피보기** 버튼으로 음식 메뉴에 대한 맛집과 레시피를 검색할 수 있습니다.

<details>
<summary><b>룰렛돌리기, 모달 UI </b></summary>
<table>
  <tr>
    <td align="center"> <img src="https://github.com/user-attachments/assets/4a184f24-5519-461a-b2e8-8f6c7461eb5e"/></td>
    <td align="center"> <img src="https://github.com/user-attachments/assets/6a1da46f-0082-4ce4-ac49-770d317150e5"/></td>
  </tr>
</table>

</details>

### 3. 메뉴 섞기 / 메뉴 추가 / 초기화 🔄➕🧹

- 메뉴 섞기 버튼을 누르면 메뉴리스트가 랜덤으로 새롭게 짜여집니다 .
- 메뉴 추가로 최대 20개의 메뉴추가 가능.
- 초기화 버튼으로 현재 메뉴의 입력값을 비울 수 있습니다.

<details>
<summary><b>메뉴 섞기, 추가, 초기화 UI</b></summary>
<table>
  <tr>
    <td align="center"><img src="https://github.com/user-attachments/assets/d8260e63-dd92-4861-8637-d9e49a5bab35"></td>
    <td align="center"> <img src="https://github.com/user-attachments/assets/690d9197-de36-4e76-b4b1-29a73b125794"/></td>
  </tr>
</table>

</details>

### 4. 날씨 기반 추천 🌦️

- **위치 기반 날씨 데이터**를 받아, 현재 지역의 날씨와 맞는 음식메뉴를 추천합니다.
- **맛집찾기**, **레시피보기** 버튼으로 음식 메뉴에 대한 맛집과 레시피를 검색할 수 있습니다.

<details>
<summary><b>날씨 기반 추천 UI</b></summary>
    <img src="https://github.com/user-attachments/assets/bd0942d0-04e9-4ec6-8098-4ef9f11de0ee"/>
</details>

### 5. 최근 뽑힌 메뉴 기록 🕘

- **최근 선택된 메뉴** 5개를 저장 및 표시합니다.
- **최근 선택한 메뉴**를 **로컬스토리지** 기반으로 저장하여, 새로고침하여도 기록이 유지됩니다.

<details>
<summary><b>최근 뽑힌 메뉴 기록 UI</b></summary>
  <img src="https://github.com/user-attachments/assets/a835ebfd-3aa1-4f2a-b336-e5bbfefd9946"/>
</details>

<br />

## 💡 추가기능  

### 1. 맛집 찾기 🍽️

- **맛집 찾기** 버튼을 누르면 추천 메뉴를 파는 주변 식당들을 네이버 지도에서 볼 수 있습니다.
<details>
<summary><b>맛집 찾기</b></summary>
  <img src="https://github.com/user-attachments/assets/761c4195-d9a9-4466-a84e-14c108be26d3"/>
</details>

### 2. 레시피 보기 🍳

- **레시피 보기** 버튼을 누르면 만개의 레시피 사이트에서 추천 메뉴를 만드는 법을 볼 수 있습니다.
<details>
<summary><b>레시피 보기</b></summary>
  <img src="https://github.com/user-attachments/assets/868dad3c-526d-45e1-8be6-0794e1942c0d"/>
</details>

### 3. 공유 기능 🌐
- **클립보드 복사**로 뽑힌 메뉴의 모달창 링크를 복사할 수 있습니다.
- **카카오톡 API**를 연동하여 이미지와 함께 룰렛 링크를 전달할 수 있습니다.
<details>
<summary><b>카카오톡 공유</b></summary>
<table>
  <tr>
    <td align="center"><img src="https://github.com/user-attachments/assets/29fad4d7-a688-453f-a857-3d30bd1c3e93"></td>
    <td align="center"> <img src="https://github.com/user-attachments/assets/6721ac64-2ff7-4ad8-ac7f-b07685349c7f"/></td>
    <td align="center"> <img src="![katalk](https://github.com/user-attachments/assets/af4a94da-46ba-4d92-bd24-a104239bbaf5)"/></td>
  </tr>
</table>
</details>

<br />

## 📖 미리보기

<table>
  <tr>
    <td align="center"><strong>룰렛 돌리기</strong></td>
    <td align="center"><strong>날씨 기반 메뉴 추천</strong></td>
  </tr>
  <tr>
    <td align="center"><img src="https://cdn.discordapp.com/attachments/736940410055950358/1374979878914490418/KakaoTalk_20250522_141817416_01.gif?ex=6830054d&is=682eb3cd&hm=96bc7fe18d01315533b0ebd77946c5d3c3438fca605cf19f13e82f22309faa73&"/></td>
    <td align="center"><img src="https://cdn.discordapp.com/attachments/736940410055950358/1374983137020612728/Screen_Recording_20250522_142649_KakaoTalk_1.gif?ex=68300855&is=682eb6d5&hm=299e6d8453333777779ac16076fbded0424d19293ee53e6d342d35a245626fe7&"/></td>
  </tr>
</table>

<br />

## ⚙️ 기술 스택 & 협업 도구 & 활용 API

  <table>
    <tr>
      <th>분류</th>
      <th>툴</th>
    </tr>
    <tr>
      <td><strong>언어 / 스타일</strong></td>
      <td>
        <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white"/>
        <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white"/>
        <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black"/>
        <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white"/>
      </td>
    </tr>
    <tr>
      <td><strong>개발 환경</strong></td>
      <td>
        <img src="https://img.shields.io/badge/VISUAL%20STUDIO%20CODE-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white"/>
        <img src="https://img.shields.io/badge/VITE-646CFF?style=for-the-badge&logo=vite&logoColor=white"/>
        <img src="https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white"/>
      </td>
    </tr>
    <tr>
      <td><strong>API</strong></td>
      <td>
        <img src="https://img.shields.io/badge/kakaoMap%20API-FFCD00?style=for-the-badge&logo=kakao&logoColor=black"/>
        <img src="https://img.shields.io/badge/OpenWeather%20API-0096C7?style=for-the-badge&logo=OpenWeather&logoColor=white"/>
      </td>
    </tr>
    <tr>
      <td><strong>협업 / 배포</strong></td>
      <td>
        <img src="https://img.shields.io/badge/GIT-F05032?style=for-the-badge&logo=git&logoColor=white"/>
        <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
        <img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white"/>
        <img src="https://img.shields.io/badge/Notion-000000?style=for-the-badge&logo=notion&logoColor=white"/>
        <img src="https://img.shields.io/badge/Netlify-00C7B7?style=for-the-badge&logo=netlify&logoColor=white"/>
      </td>
    </tr>
  </table>

<br />

## 🎨 UI/UX

### 1. 디자인 시안

<table>
  <tr>
    <td align="center"><strong>메인페이지 1</strong></td>
    <td align="center"><strong>메인페이지(외식)</strong></td>
    <td align="center"><strong>메인페이지(날씨)</strong></td>
  </tr>
  <tr>
    <td align="center"><img src= "https://github.com/user-attachments/assets/c87237f7-7b3f-4b9c-8448-0e8a079df446"></td>
    <td align="center"><img src= "https://github.com/user-attachments/assets/b4b4845d-02c9-459f-a6f5-ba84fbfa10dc"></td>
    <td align="center"><img src= "https://github.com/user-attachments/assets/82865e1d-5d02-419c-a4d9-c792864a5ff0"></td>
  </tr>
</table>

### 2. 컬러

- 식사의 이미지와 잘 어울리며 편안한 느낌을 주는 주황색을 메인 컬러로 사용

     ![Frame 1427](https://github.com/user-attachments/assets/11fc7899-6120-433b-b717-51d00fc72dc7)

### 3. 버튼

- 용도별로 다른 디자인의 버튼 사용

  ![Frame 1432](https://github.com/user-attachments/assets/0d21df23-2a74-4faf-8dc6-626d6d3b7e58)

### 4. 아이콘

- 아이콘 라이브러리를 통한 심플한 라인 아이콘 사용

  ![Frame 1431](https://github.com/user-attachments/assets/c1d48a1d-c2c1-45ee-86b6-28f3435cdbbb)

<br />

## 🌟 향후 고도화 방안 

### 1. 메뉴 추가 및 필터 고도화
- 카테고리, 상황별 메뉴 다양하게 추가
- 채식, 다이어트, 가격대 등의 필터 추가

### 2. 맛집 & 레시피 보기 기능 고도화
- 네이버 지역 검색 API를 활용해 평점이 높은 식당 추천
- 식품의약품안전처 레시피 API 활용해 레시피를 추천 모달 내에서 구현

<br />

## 👨‍💻 JSIX 구성원

<table>
  <tr>
    <td align="center"><img src="https://github.com/user-attachments/assets/d41459cf-4a11-4c3d-8a8f-0992bcba9847" width="200"></td>
    <td align="center"><img src="https://github.com/user-attachments/assets/7f87642c-9fad-4be8-9d08-8adc753bbfe7" width="200"></td>
    <td align="center"><img src="https://github.com/user-attachments/assets/9f085713-1e01-45c0-9d1a-4447f3335f17" width="200"></td>
    <td align="center"><img src="https://github.com/user-attachments/assets/1c68787e-d658-4fd1-9f1c-68fbbe8dbb97" width="200"></td>
  </tr>
  <tr>
    <td align="center"><strong>팀장</strong></td>
    <td align="center"><strong>팀원</strong></td>
    <td align="center"><strong>팀원</strong></td>
    <td align="center"><strong>팀원</strong></td>
  </tr>
  <tr>
    <td align="center">배희정</td>
    <td align="center">엄현욱</td>
    <td align="center">조한솔</td>
    <td align="center">차형주</td>
  </tr>
  <tr>
    <td align="center">
      <a href="https://github.com/hjb0304"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"></a>
    </td>
    <td align="center">
      <a href="https://github.com/noognoog"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"></a>
    </td>
    <td align="center">
      <a href="https://github.com/hansol65"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"></a>
    </td>
    <td align="center">
       <a href="https://github.com/HyungJuCha"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"></a>
    </td>
  </tr>
</table>

<br />

## 💭 프로젝트 소감

  <table>
    <tr>
      <td width="60" align="center">희정</td>
      <td>프로젝트 조장을 맡아 잘 이끌어나갈 수 있을지 걱정도 되었지만, 실력 좋은 팀원 분들을 만나 무사히 프로젝트를 마칠 수 있었습니다. 수업 시간에 배웠던 것들을 실전에서 활용해보면서 좀 더 확실하게 익힐 수 있었던 것 같아 뿌듯합니다. 앞으로 더 열심히 공부해 보다 완성도 있는 프로젝트를 만들어보고 싶습니다! 다들 고생 많으셨습니다 😎</td>
    </tr>
    <tr>
      <td>현욱</td>
      <td>좋은 팀원분들과 함께 수업때 배운 JS/TS 활용해서 재밌는 프로젝트 무사히 끝마칠 수 있어서 좋았습니다. 확실히 프로젝트로 결과물을 만들어보니 공부한 내용 이해가 더 잘됐던 것 같습니다. 모두 고생하셨습니다! 부트캠프 기간 동안 앞으로 뭐 먹을지 고민될 땐 저희 팀 룰렛을 찾아주세요!</td>
    </tr>
    <tr>
      <td>한솔</td>
      <td>프로젝트가 너무 매끄럽게 진행되어서 신기할 따름이었습니다. 저번 프로젝트가 끝나고 다음 프로젝트가 기대되었는데 기대이상으로 만족스러운 결과가 나와서 좋았습니다. 좋은 팀원분들 만나서 잘 마무리할 수 있었고 너무 고생많으셨습니다!</td>
    </tr>
    <tr>
      <td>형주</td>
      <td>좋은 팀원분들 덕에 성공적인 프로젝트가 될 수 있었습니다. 배운 내용을 직접 써보니 더 깊게 익힐 수 있었고 모르는 부분 또한 스스로 찾아나가며 오랜만에 공부하는 기분을 다시 느낄 수 있었습니다. 부족한 저를 잘 이끌어주시고 챙겨주셔서 정말 감사하고 다들 고생많으셨습니다.</td>
    </tr>
  </table>