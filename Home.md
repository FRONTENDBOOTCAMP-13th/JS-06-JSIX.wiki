<div align="center">

# JSIX - 룰렛돌리기

### "오늘의 메뉴추천 룰렛"

</div>

## 💻프로젝트 개요💻

- **오늘의 메뉴 추천 룰렛**은 점심 메뉴 선택을 쉽고 재미있게 도와주는 웹 애플리케이션입니다.
- **카테고리**별과 **상황**별로 다양한 메뉴를 룰렛으로 돌려 추천받을 수 있으며, **날씨와 계절**에 따라 어울리는 음식도 추천해줍니다.

## 📊프로젝트 플로우차트📊

![image](https://github.com/user-attachments/assets/188884c8-7c4d-499f-9b6a-48c5f013ffd9)


## 프로젝트 구조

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

## 주요기능 미리보기

### 1. 카테고리별 메뉴 불러오기 🍱

- **종류**: 한식, 중식, 일식 등 미리 정의된 음식 종류에서 선택할 수 있습니다.
- **상황**: 혼밥, 데이트, 회식 등 다양한 식사 상황에 맞춰 메뉴를 필터링할 수 있습니다.
- 선택된 종류와 상황 조합에 따라 해당 카테고리에서 무작위로 8개의 메뉴를 자동으로 추천합니다.
- 사용자가 원하는 메뉴를 임의로 정할 수도 있습니다.

<details>
<summary><b>카테고리, 상황별 필터 UI</b></summary>

  <img src="https://github.com/user-attachments/assets/f6088430-bb74-4e43-bd32-f266a949be7f"/>
  <img src="https://github.com/user-attachments/assets/ed6cd881-86e7-44c5-ac7d-cff8561368ae"/>

</details>

### 2. 룰렛 돌리기 🎯

- **룰렛 돌리기** 버튼을 누르면 미리정해진 리스트 중 메뉴 하나를 선택합니다.
- 선택된 메뉴는 모달로 결과와 함께 이미지로 출력
- **맛집찾기**, **레시피보기** 버튼으로 음식 메뉴에 대한 맛집과 레시피를 검색할 수 있습니다.

<details>
<summary><b>룰렛돌리기, 모달 UI </b></summary>
  <img src="https://github.com/user-attachments/assets/4a184f24-5519-461a-b2e8-8f6c7461eb5e"/>
  <img src="https://github.com/user-attachments/assets/6a1da46f-0082-4ce4-ac49-770d317150e5"/>
</details>

### 3. 메뉴 섞기 / 메뉴 추가 / 초기화 🔄➕🧹

- 메뉴 섞기 버튼을 누르면 메뉴리스트가 랜덤으로 새롭게 짜여집니다 .
- 메뉴 추가로 최대 20개의 메뉴추가 가능.
- 초기화 버튼으로 현재 메뉴의 입력값을 비울 수 있습니다.

<details>
<summary><b>메뉴 섞기, 추가, 초기화 UI</b></summary>
  <img src="https://github.com/user-attachments/assets/d8260e63-dd92-4861-8637-d9e49a5bab35">
  <img src="https://github.com/user-attachments/assets/690d9197-de36-4e76-b4b1-29a73b125794"/>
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
<details>
<summary><b>최근 뽑힌 메뉴 기록 UI</b></summary>
  <img src="https://github.com/user-attachments/assets/a835ebfd-3aa1-4f2a-b336-e5bbfefd9946"/>
</details>

## 사용 기술 및 협업 도구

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

## JSIX 구성원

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

## 💭 프로젝트 소감

  <table>
    <tr>
      <th>팀원</th>
      <th>소감</th>
    </tr>
    <tr>
      <td>희정</td>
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

---

<div align="center">

### 🍽️ 오늘의 메뉴 추천 룰렛

**© 2025. 맛집의사자처럼 프로젝트 팀 JSIX**

[📂 GitHub 저장소 바로가기](https://github.com/FRONTENDBOOTCAMP-13th/JS-06-JSIX)

[📌 Notion 팀 페이지 바로가기](https://www.notion.so/6-JSIX-1ed73873401a80f88945f0381bb42bd6)

[🌐 배포 사이트 바로가기](https://menuroulett6.netlify.app/)
<br/>

**즐거운 식사시간 되세요!**  
**Happy Coding & Happy Lunch 🍽️**

---

</div>




<p align="center"> 
  <strong> JSIX </strong>
</p>


<h3 align="center">💻 프로젝트 명 💻</h3>

<p align="center">"<strong>오늘의 메뉴 추천 룰렛</strong>"</p>


<h3 align="center">💻 프로젝트 소개 💻</h3>
<p>오늘의 메뉴 추천 룰렛은 점심 메뉴 선택을 쉽고 재미있게 도와주는 웹 애플리케이션입니다.<br/>
카테고리별와 상황별로 다양한 메뉴를 룰렛으로 돌려 추천받을 수 있으며, 날씨와 계절에 따라 어울리는 음식도 추천해줍니다.</p>
<br/>

<h3 align="center">✨ 주요기능 ✨</h3>
<p>
<h4>🎡 카테고리별&상황별 메뉴 룰렛</h4>
한식, 중식, 일식, 양식, 분식, 디저트 등의 카테고리와 혼밥, 데이트, 회식, 파티, 건강식, 야식 등의 상황별 메뉴를 추천받을 수 있습니다.

<img src="https://github.com/user-attachments/assets/d533140e-0a0d-4e2c-a2e8-89c3944603a2" alt="이미지 설명" width="1000">
</p>
<p>
  <h4>🪄 메뉴 커스터마이징</h4>
  메뉴를 직접 추가, 삭제, 수정할 수 있어 원하는 메뉴로 룰렛을 구성할 수 있습니다.
</p>
<div style="text-align:center;">

  <img src="https://github.com/user-attachments/assets/8ffcecd0-373b-4ef5-8b72-3352b1edd32c" height="400">
</div>
<p>
<h4>🌤️ 날씨 기반 음식 추천</h4>
현재 위치의 날씨와 계절 정보를 바탕으로 어울리는 음식을 추천해줍니다.
</p>
<div style="text-align:center;">
  <img src="https://github.com/user-attachments/assets/a4f2b885-e0be-4366-8b92-621c3bdd7317" alt="날씨 기반 음식 추천 이미지" height="300">
</div>


<p>
<h4>😋 맛집/레시피 바로가기</h4>
</p>
추천받은 메뉴에 대해 네이버 지도 맛집 검색, 만개의 레시피 검색을 바로 할 수 있습니다.
<div style="text-align:center;">
  <img src="https://github.com/user-attachments/assets/d2518b79-66f5-4861-8734-8597ff4208df" alt="날씨 기반 음식 추천 이미지" height="300">
</div>

<h2 align= "center">
  ⚙️ 사용 기술 및 협업 도구 ⚙️
</h2>

  <div align="center">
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
  </div>
  
<hr>

<h3 align="center">JSIX 구성원</h3>

<div align="center">

<table>
  <tr>
    <td align="center"><img src="https://cdn.discordapp.com/attachments/1370063049607610520/1371400370726764604/919be7c08fcba250c9c30617e9b4d690.jpg?ex=6822ff9f&is=6821ae1f&hm=69edf418deb47d1ae0a478d33acfec64c74964fbe920bfd0ee782e36c9de6749&" width="200"></td>
    <td align="center"><img src="https://cdn.discordapp.com/attachments/1370063049607610520/1371401337262047272/IMG_8943.png?ex=68230086&is=6821af06&hm=9a15d005306e7f09cc94b5792b863dbd51417b29b66277d113355d58705f2365&" width="200"></td>
    <td align="center"><img src="https://cdn.discordapp.com/attachments/736940410055950358/1371400751393275904/cf96d713d451d6ebbeb2bb130f18bbaa1668cbe24ab15350d08291ddf729156b.mp4.gif?ex=6822fffa&is=6821ae7a&hm=6caf0607db45059bf6b61d0d57ca3f9877fa11642fdb1c890d15683735ef5ff2&" width="200"></td>
<td align="center"><img src="https://media.discordapp.net/attachments/1335264763453771857/1371703727316275260/image.png?ex=68241a25&is=6822c8a5&hm=4206c69ab9734af9b6b24671f52045b755b58d1f367b3428200db36358f18f41&=&format=webp&quality=lossless" width="200"></td>
  </tr>

  <tr>
    <td align="center"><strong>조장</strong></td>
    <td align="center"><strong>조원</strong></td>
    <td align="center"><strong>조원</strong></td>
    <td align="center"><strong>조원</strong></td>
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

</div>
