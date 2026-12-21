<div align="center">

![지구의 운동 가상 실험실 Banner](./docs/assets/banner.svg)

# 지구의 운동 가상 실험실

**초등 6학년 과학 「지구의 운동」 지구 자전·공전 · 달의 위상 변화 3D/2D 천체 가상 실험실**  
*3D & 2D Celestial Virtual Lab for Earth Rotation, Revolution & Moon Phases*

![React](https://img.shields.io/badge/React-Vite_SPA-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Three.js](https://img.shields.io/badge/Three.js-3D_2D_Orbit-2563EB?style=flat-square&logo=threedotjs&logoColor=white) ![Grade](https://img.shields.io/badge/Grade-초등_6학년_과학-4F46E5?style=flat-square) [![License: MIT](https://img.shields.io/badge/License-MIT-2563EB?style=flat-square)](./LICENSE) [![Deploy](https://github.com/ll7098ll/earth-spin-orbit/actions/workflows/deploy-pages.yml/badge.svg)](https://github.com/ll7098ll/earth-spin-orbit/actions/workflows/deploy-pages.yml) [![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-2563EB?style=flat-square&logo=githubpages&logoColor=white)](https://ll7098ll.github.io/earth-spin-orbit/)

[🌐 라이브 데모](https://ll7098ll.github.io/earth-spin-orbit/) · [✨ 핵심 기능](#-핵심-기능) · [🔄 아키텍처](#-아키텍처-및-워크플로) · [🚀 빠른 시작](#-시작하기-및-실행-방법-getting-started) · [📁 프로젝트 구조](#-프로젝트-파일-구조-directory-structure)

</div>

---

## ✨ 핵심 기능

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="./docs/assets/icons/f1.svg" width="32" align="left" hspace="10" alt="우주 시점(3D) × 지구 관측 시점(2D) 연동" />
      <strong>우주 시점(3D) × 지구 관측 시점(2D) 연동</strong><br/><br/>
      우주 밖에서 본 지구 자전·공전 모형과 지구 위 관측자가 하늘을 올려다본 천체 움직임을 실시간 동기화합니다.
    </td>
    <td width="50%" valign="top">
      <img src="./docs/assets/icons/f2.svg" width="32" align="left" hspace="10" alt="낮과 밤 · 태양의 일주 운동 시뮬레이션" />
      <strong>낮과 밤 · 태양의 일주 운동 시뮬레이션</strong><br/><br/>
      서에서 동으로 자전하는 지구 위 관측자의 위치에 따라 태양이 동쪽에서 떠서 서쪽으로 지는 원리를 직관화합니다.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="./docs/assets/icons/f3.svg" width="32" align="left" hspace="10" alt="지구 공전과 계절별 대표 별자리 탐구" />
      <strong>지구 공전과 계절별 대표 별자리 탐구</strong><br/><br/>
      공전 궤도 위치(봄·여름·가을·겨울)에 따라 한밤중 남쪽 하늘에서 보이는 별자리가 달라지는 이유를 실험합니다.
    </td>
    <td width="50%" valign="top">
      <img src="./docs/assets/icons/f4.svg" width="32" align="left" hspace="10" alt="핵심 도식 이론 카드 &amp; 교과서 기반 퀴즈" />
      <strong>핵심 도식 이론 카드 & 교과서 기반 퀴즈</strong><br/><br/>
      실험 관찰 직후 핵심 개념 도식을 복습하고 심화 퀴즈로 오개념을 즉시 점검할 수 있습니다.
    </td>
  </tr>
</table>

---

## 🔄 아키텍처 및 워크플로

<div align="center">

![지구의 운동 가상 실험실 Architecture & Workflow](./docs/assets/architecture.svg)

</div>

---

## 📅 교육과정 및 교과서 연계 분석 (Curriculum Alignment)

본 플랫폼은 대한민국 국가 교육과정 초등 과학 6학년 1학기 단원 지침을 준수하며, 교과서의 각 활동 및 쪽수와 직접 연계됩니다.

| 실험 구분 | 교과서 연계 단원 | 핵심 탐구 주제 및 요점 | 수록 쪽수 |
| :--- | :--- | :--- | :--- |
| **실험 01** | 하루 동안 태양과 별의 위치 변화 | - 태양과 별이 동쪽에서 떠서 남쪽을 지나 서쪽으로 움직이는 규칙성 관찰<br/>- 하루 동안 천체의 위치 변화 기록(스티커 활동)<br/>- 낮에 별이 보이지 않는 원인(대기 산란) 규명 | 88~91쪽 |
| **실험 02** | 지구의 자전과 천체의 운동 | - 지구 자전의 정의(자전축 기준 하루 1회 서 ➔ 동 회전)<br/>- 북극 상공 관점의 회전 방향(시계 반대 방향 ↺) 이해<br/>- 지구 자전으로 인한 천체의 겉보기 일주운동(동 ➔ 서 겉보기 이동)의 인과 관계 파악 | 92~93쪽 |
| **실험 03** | 낮과 밤이 생기는 까닭 | - 지구의 형태(둥근 공 모양)와 자전 운동이 만드는 명암 경계선 관찰<br/>- 서울 관측자 핀(Seoul Pin) 카메라와 연동된 실시간 밤낮 전경 시뮬레이션<br/>- 경도에 따른 해돋이 시각 차이(동쪽일수록 빠름) 학습 | 94~95쪽 |
| **실험 04** | 지구의 공전과 계절별 별자리 | - 지구 공전의 정의(태양 중심 일 년 1회 서 ➔ 동 회전)<br/>- 한밤중(오후 9시 무렵 남쪽 하늘)에 바라보는 우주 공간 방향의 변화 분석<br/>- 계절별 대표 별자리 매핑 및 계절에 따라 특정 별자리가 보이지 않는 까닭(태양 방향 위치) 이해 | 96~103쪽 |

---

## 🧩 기술 구현 상세 (Technical Implementation)

본 프로그램은 외부 플러그인 설치 없이 크롬북을 비롯한 저사양 교육용 기기에서 구동되도록 경량화된 웹 표준 기술로 개발되었습니다.

* **프레임워크**: React 19.2.6 (컴포넌트 기반 상태 관리 및 SPA 라우팅)
* **그래픽 엔진**: Three.js r128 (WebGL 기반 3D 천체 시뮬레이션 환경 구성)
* **그래픽 컨텍스트**: HTML5 Canvas 2D API (천체 궤적 및 관측자 시야 드로잉)
* **애니메이션 루프**: `requestAnimationFrame`을 활용한 부드러운 60fps 렌더링 프레임 보장
* **인터페이스 스타일링**: Vanilla CSS (우주 테마의 네온 Glow 및 투명 글래스모피즘 디자인 적용)
* **컴포넌트 의존성**:
  - `lucide-react`: 직관적인 조작기용 모노톤 라인 아이콘 팩
  - `canvas-confetti`: 퀴즈 완점 달성 시 성취감을 극대화하는 꽃가루 파티클 효과

---

## 📐 수학적 좌표 및 동기화 원리 (Mathematical Synchronization)

시뮬레이션의 핵심은 **3D 우주 관점(지구의 실제 운동)**과 **2D 관측자 관점(천체의 겉보기 운동)** 간의 수학적 동기화입니다.

### 1. 관측자 핀(Pin)의 3D 표면 좌표 매핑
지구본 3D 모델(구형 geometry) 위에 대한민국 서울의 위치를 표시하기 위해 구면 좌표계(Spherical Coordinates)를 직각 좌표계(Cartesian Coordinates)로 변환하여 핀의 위치를 계산합니다.
지구의 반지름을 $R$, 위도를 $\phi$ (서울: 약 북위 $37.56^\circ$), 경도를 $\theta$ (서울: 약 동경 $126.97^\circ$)라고 할 때, 3D 공간 상의 좌표 $(x, y, z)$는 다음과 같이 결정됩니다.

$$x = R \cdot \cos(\phi) \cdot \sin(\theta)$$
$$y = R \cdot \sin(\phi)$$
$$z = R \cdot \cos(\phi) \cdot \cos(\theta)$$

텍스처 매핑과의 정밀한 시각적 동기화를 위해, 3D 상의 빨간색 핀 좌표는 지구본 이미지 텍스처의 한반도 픽셀 위치(가로 세로 비율 매핑)와 수학적으로 완벽히 일치하도록 보정되었습니다.

### 2. 3D 자전각과 2D 남중 시야의 위상차($\pi$ offset) 보정
Three.js의 `SphereGeometry`에서 자전각(Y축 회전각) $\theta_{earth}$가 변화할 때, 지구 표면의 관측자가 바라보는 남쪽(정면) 하늘에 특정 천체(태양 또는 별)가 도달하는 시점을 동기화해야 합니다.
컴퓨터 그래픽스의 텍스처 좌표계 $U$축 매핑과 Three.js의 XZ 평면 회전 기준선 사이에는 $180^\circ$ ($\pi$ 라디안)의 수학적 위상차(Phase Shift)가 존재합니다. 따라서 관측자가 남쪽을 정면으로 바라볼 때 천체가 정확히 화면 중앙(자오선)에 위치하도록 다음과 같은 회전 보정 공식을 적용합니다.

$$\theta_{observer} = \theta_{earth} - \pi$$

이 위상차 보정을 통해 지구본 위의 빨간색 핀이 태양 또는 별과 일직선으로 마주 보는 시점(정오 또는 자정)에, 우측의 2D 관측자 시야 캔버스에서 해당 천체가 남쪽(가운데) 정중앙에 정확히 남중하도록 동기화가 이루어집니다.

---

## 💻 크롬북(Chromebook) 최적화 디자인

학교 교실 현장에서 널리 사용되는 크롬북의 하드웨어 및 화면 제약을 극복하기 위해 다음과 같은 UX 디자인 패턴을 설계했습니다.

1. **Flex-Fit 단일 화면 레이아웃**:
   - 세로 해상도가 낮은 크롬북 특성(`max-height: 740px`)을 고려하여 브라우저 스크롤바가 발생하지 않는 화면 맞춤 디자인을 적용했습니다.
   - 좌측에 인터랙티브 캔버스 뷰포트를 배치하고, 우측에 3탭 사이드바를 배치하여 시선의 분산을 방지하고 조작과 관찰이 동시에 가능하도록 설계했습니다.
2. **WebGL 리소스 최적화 및 가비지 컬렉션**:
   - 각 실험실 컴포넌트가 언마운트(Unmount)될 때 Three.js의 `WebGLRenderer`, `Geometry`, `Material`, `Texture`가 메모리에서 명시적으로 해제(`dispose()`)되도록 라이프사이클을 관리합니다. 이를 통해 메모리가 제한된 크롬북에서 장시간 구동해도 브라우저가 느려지거나 튕기는 현상을 원천 방지합니다.
3. **고대비 가독성 테마**:
   - 어두운 교실 환경이나 밝은 창가에서도 텍스트를 명확히 판독할 수 있도록 우주 감성의 어두운 배경 위에 대비가 명확한 네온 컬러 계열의 하이라이트 텍스트(Glow 효과)를 적용했습니다.

---

## 📂 프로젝트 파일 구조 (Directory Structure)

```bash
지구의 운동/
├── dist/                   # 빌드 최적화 완료된 프로덕션 에셋 (배포 대상)
├── public/                 # 파비콘 및 공통 정적 에셋 (favicon.svg 등)
├── earth-motion-lab/       # Netlify 배포용 격리 폴더
├── 지구의_운동_github/        # GitHub 업로드용 격리 폴더
├── src/
│   ├── assets/             # 3D 지구본 고해상도 텍스처 이미지 등 정적 리소스
│   ├── components/
│   │   ├── Dashboard.jsx   # 메인 실험실 선택 대시보드
│   │   ├── ExperimentLayout.jsx # 공통 프레임워크 (좌측 시뮬레이터 + 우측 3탭 패널)
│   │   ├── Experiment1.jsx # [실험 1] 하루 동안 태양과 별의 위치 변화 (2D 돔 하늘)
│   │   ├── Experiment2.jsx # [실험 2] 지구의 자전과 천체의 운동 (3D 지구 + 2D 일주운동)
│   │   ├── Experiment3.jsx # [실험 3] 낮과 밤이 생기는 까닭 (3D 지구빛 + 2D 폰 카메라 연동)
│   │   └── Experiment4.jsx # [실험 4] 지구의 공전과 계절별 별자리 (3D 공전 궤도 + 2D 별자리)
│   ├── App.jsx             # 메인 앱 엔트리, 라우팅 및 전역 상태 관리
│   ├── index.css           # 전역 스타일시트 (글래스모피즘, 반응형 레이아웃 토큰 정의)
│   └── main.jsx            # React 렌더링 시작 스크립트
├── package.json            # 프로젝트 메타데이터 및 스크립트 선언
├── vite.config.js          # Vite 빌드 및 HMR 설정
└── netlify.toml            # Netlify 리디렉션 및 빌드 설정 파일
```

---

## 🚀 시작하기 및 실행 방법 (Getting Started)

### 1. 개발 환경 설치
로컬 컴퓨터에 [Node.js (v18 이상 권장)](https://nodejs.org/)가 설치되어 있어야 합니다. 프로젝트 루트 폴더에서 다음 명령어를 실행하여 필요한 종속성 라이브러리를 설치합니다.
```bash
npm install
```

### 2. 로컬 개발 서버 구동
코드 수정 사항을 실시간(HMR)으로 확인하며 개발 및 테스트를 진행합니다.
```bash
npm run dev
```
구동 후 브라우저에서 `http://localhost:5173`으로 접속합니다.

### 3. 배포용 파일 빌드
웹 서버 및 Netlify 호스팅 서비스에 배포할 수 있는 고도로 압축/최적화된 정적 빌드 파일을 생성합니다.
```bash
npm run build
```
빌드가 완료되면 프로젝트 루트에 `dist/` 폴더가 생성되며, 이 폴더의 내부 파일들이 최종 배포용 에셋입니다.

---

## ☁️ 배포 안내 (Deployment)

본 프로젝트는 Netlify 플랫폼과의 연동 및 드래그 앤 드롭 업로드 배포를 정식 지원합니다.

* **빌드 명령어(Build command)**: `npm run build`
* **배포 폴더(Publish directory)**: `dist`
* **단일 페이지 앱(SPA) 라우팅 지원**: 루트에 탑재된 `netlify.toml` 설정을 통해 새로고침 시 발생하는 404 오류가 자동으로 방지됩니다.

---

## 📄 라이선스 (License)

이 프로젝트는 MIT 라이선스에 따라 자유롭게 사용, 수정 및 배포할 수 있습니다.
