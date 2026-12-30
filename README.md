# PR 자동 리뷰어 지정 테스트용 커밋입니다

<div align="center">
  <h1>Sookmyung APPS Exhibition 2026</h1>
  <p><a href='https://github.com/APPS-sookmyung'>숙명여자대학교 소프트웨어학부 학회 APPS</a>   온라인 전시회</p>
  <img src="IMAGE_SOURCE" align="center" style="width: 600px" alt="APPS 소개" /> 
</div>

<br />

## 🗂 목차

1. [**웹 서비스 소개**](#1)
2. [**기술 스택**](#2)
3. [**데모 영상**](#3)
4. [**개발 팀 소개**](#4)
5. [**개발 기간**](#5)
6. [**Git Convention**](#6)

<br />

<div id="1"></div>

## 💡 웹 서비스 소개

숙명여자대학교 소프트웨어학부 학회 <U>2026 APPS 전시회</U>에 오신 것을 환영합니다!</br>
아래 링크에서 부원들의 열정과 노력이 담긴 다양한 프로젝트들을 만나보세요.

[**🔗 배포된 웹 사이트 바로가기 Click !**]() 👈 <br>
[**🔗 Linktree 바로가기 Click !**]() 👈 <br>

> 새 창 열기 방법 : CTRL+click (on Windows and Linux) | CMD+click (on MacOS)

<br />

<div id="2"></div>

## 🛠 기술 스택

### **Front-end**



### **Deployment**



### **Version Control**

<br />

<div id="3"></div>

## 🎥 데모 영상


<br />

<div id="4"></div>

## 💻 개발 팀 소개
<table align="center">
  <tr>
    <td align="center" width="260">
      <img src="https://github.com/chaeeah.png" width="120" alt="우채아" /><br />
      <b>우채아</b><br />
      <a href="https://github.com/chaeeah">@chaeeah</a>
    </td>
    <td align="center" width="260">
      <img src="https://github.com/soyoung456.png" width="120" alt="윤소영" /><br />
      <b>윤소영</b><br />
      <a href="https://github.com/soyoung456">@soyoung456</a>
    </td>
    <td align="center" width="260">
      <img src="https://github.com/uuzjin.png" width="120" alt="임유진" /><br />
      <b>임유진</b><br />
      <a href="https://github.com/uuzjin">@uuzjin</a>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="https://github.com/ooyoo80.png" width="120" alt="유채영" /><br />
      <b>유채영</b><br />
      <a href="https://github.com/ooyoo80">@ooyoo80</a>
    </td>
    <td align="center">
      <img src="https://github.com/seulgi25.png" width="120" alt="정슬기" /><br />
      <b>정슬기</b><br />
      <a href="https://github.com/seulgi25">@seulgi25</a>
    </td>
    <td align="center">
      <img src="https://github.com/nayun0083.png" width="120" alt="김나윤" /><br />
      <b>김나윤</b><br />
      <a href="https://github.com/nayun0083">@nayun0083</a>
    </td>
  </tr>
</table>

<br />

<div id="5"></div>

## 📅 개발 기간


<br>

<div id="6"></div>

## 📌 Git Convention

### 🔵 Commit Convention

- `feat` : 새로운 기능 추가
- `fix` : 버그, 오류 해결
- `build`: 빌드 시스템이나 외부 패키지 의존성에 변화를 준 경우
- `docs`: 문서 또는 주석만 바뀐 경우
- `perf`: **성능 향상**을 위한 코드 변경
- `refactor`: 버그 픽스나 새 기능 추가 또는 기존 기능 수정, 성능 향상 용도가 **아닌** 코드 변경 (기능 상의 변화가 없는 경우)
- `style`: UI 스타일 관련 변경
- `test`: 새 테스트 추가 또는 존재하는 테스트 수정
- `ci` : CI관련 설정 수정에 대한 커밋
- `chore` : 그 외 자잘한 수정에 대한 커밋

### 커밋 예시

ex)

```
fix: 시험 종료 기능 수정
```

<br>

### 🔵 Branch Convention

- `main` : 최종 배포 브랜치
- `feat` : 기능 단위 개발
- `fix` : 버그 및 오류 수정
- `style` : UI 스타일 관련 변경
- `docs` : 문서 및 주석 수정
- `chore` : 설정, 데이터 작업 등 기타 변경

### 브랜치 명 예시

- feat/기능 이름-이슈번호
  - ex) `feat/header-21`

<br>

### 🔵 Branch Strategy

- Git-flow 전략을 참고하여 브랜치 구조를 설계했습니다.
- 프로젝트 규모와 개발 인원을 고려하여 `main`과 `feat` 중심의 단순화된 브랜치 전략을 채택했습니다.
  - `main` 브랜치는 배포 단계에서만 사용하는 브랜치입니다.
  - `feat` 브랜치는 기능 단위로 분리하여 개발한 뒤,  
    작업 완료 후 `main` 브랜치에 병합하고 삭제하는 방식으로 관리했습니다.

<br>

### 🔵 Issue Convention

> Issue 타입은 커밋 컨벤션을 기준으로 하여 작업 성격을 명확히 구분했습니다.

- feat : 새로운 기능 추가
- fix : 버그, 오류 해결
- build: 빌드 시스템이나 외부 패키지 의존성에 변화를 준 경우
- docs: 문서 또는 주석만 바뀐 경우
- perf: **성능 향상**을 위한 코드 변경
- refactor: 버그 픽스나 새 기능 추가 또는 기존 기능 수정, 성능 향상 용도가 **아닌** 코드 변경 (기능 상의 변화가 없는 경우)
- style: UI 스타일 관련 변경
- test: 새 테스트 추가 또는 존재하는 테스트 수정
- ci : CI관련 설정 수정에 대한 커밋
- chore : 그 외 자잘한 수정에 대한 커밋

### 이슈 명 예시

- 이슈 항목: 개발 내용
  - ex) `feat: Header 구현`

<br>
