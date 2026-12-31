<p align="center">
  <img src="https://raw.githubusercontent.com/ailab-kr/.github/main/profile/assets/banner.png" alt="ailab-kr. 내 PC에서 AI를 실행하고 학습시키고 검증합니다. Magma, Hexa, WISDOM이 삼각형을 이루고 가운데에 Memo가 있습니다." width="100%">
</p>

<p align="center">
  <a href="https://github.com/ailab-kr">English</a> · <strong>한국어</strong> · <a href="#핵심-프로젝트">프로젝트</a> · <a href="#적용-분야와-2027-로드맵">2027 로드맵</a>
</p>

<p align="center">
  <a href="https://github.com/ggml-org/llama.cpp/pull/33544"><img alt="llama.cpp: merged pull request #33544" src="https://img.shields.io/badge/llama.cpp-merged%20%2333544-2ea44f"></a>
  <a href="https://github.com/unslothai/unsloth/pull/23149"><img alt="Unsloth: merged pull request #23149" src="https://img.shields.io/badge/Unsloth-merged%20%2323149-2ea44f"></a>
  <a href="https://github.com/unslothai/unsloth-zoo/pull/3378"><img alt="Unsloth Zoo: merged pull request #3378" src="https://img.shields.io/badge/Unsloth%20Zoo-merged%20%233378-2ea44f"></a>
  <a href="https://github.com/llvm/llvm-project/pull/246644"><img alt="LLVM: merged pull request #246644" src="https://img.shields.io/badge/LLVM-merged%20%23246644-2ea44f"></a>
</p>

**AI Lab은 공개 AI 모델을 누구나 가질 수 있는 PC에서 쓸모 있게 만드는 한국의 연구소입니다.**

16 GB 소비자용 GPU 한두 장, PC 밖으로 나가지 않는 데이터, 다시 재현할 수 있는 결과를 조건으로 연구합니다. 네 프로젝트가 하나의 순환을 이룹니다. 모델을 학습시키고, 실행하고, 독립적으로 시험하고, 실패까지 포함해 기록합니다.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ailab-kr/.github/main/profile/assets/loop-ko-dark.svg">
    <img src="https://raw.githubusercontent.com/ailab-kr/.github/main/profile/assets/loop-ko-light.svg" alt="공개 모델을 Magma가 학습시키고 Hexa가 실행하고 WISDOM이 검증합니다. 통과한 것은 실제 업무에 쓰고, 모든 결과는 Memo에 기록되어 다음 가설로 Magma에 돌아갑니다." width="100%">
  </picture>
</p>

## 핵심 프로젝트

| 프로젝트 | 하는 일 | 공개 범위 |
|---|---|---|
| [**Hexa**](https://github.com/ailab-kr/hexa) | NVIDIA Blackwell GPU용 로컬 추론 엔진. 정확한 한국어 출력에 집중합니다. [Basalt](https://github.com/jesdga95/basalt)에서 갈라져 나왔습니다. | 오픈소스, MIT |
| [**Magma**](https://github.com/ailab-kr/magma-overview/blob/main/README.ko.md) | 16 GB GPU에서 전문가 혼합(MoE) 모델을 학습합니다. [Unsloth](https://github.com/unslothai/unsloth)를 바탕으로 합니다. | 설계와 결과 공개, 코드 비공개 |
| [**WISDOM**](https://github.com/ailab-kr/wisdom-overview/blob/main/README.ko.md) | 모델과 제품을 독립적으로 시험하고 채택, 제한, 중단을 결정합니다. | 방법 공개, 시험 문항 비공개 |
| [**Memo**](https://github.com/ailab-kr/memo-overview/blob/main/README.ko.md) | 모든 예측을 실행, 결과, 교훈과 연결해 Git에 남깁니다. | 형식과 통계 공개, 기록 비공개 |

## 지금까지 측정한 것

| 결과 | 조건 |
|---|---|
| **Hexa** 한국어 대화에서 초당 251토큰 생성, 화면에는 초당 148토큰 표시 | RTX 5070 Ti 16 GB 1장, Qwen4-35B-A3B, 짧은 대화 44건 · [방법과 요청별 데이터](https://github.com/ailab-kr/hexa/blob/main/docs/qwen4-ko-evidence/README.ko.md) |
| **Magma** 결과 재현용 Unsloth 대조 실행보다 2.63배 빠른 학습, 바이트까지 같은 어댑터 | RTX 5070 Ti 16 GB 2장, 같은 모델과 자료, 3,734회 갱신 · [조건과 다른 기준선](https://github.com/ailab-kr/magma-overview/blob/main/README.ko.md#측정-결과) |
| **Memo** 예측 941건, 실행 913건, 사고 100건 기록 | 2026년 11월 20일~12월 30일 · [숫자의 의미](https://github.com/ailab-kr/memo-overview/blob/main/README.ko.md#지금까지의-기록) |

**아직 풀지 못한 것:** 모델이 이미 아는 것을 잃지 않으면서 새 업무를 배우게 하는 일입니다. 2027년의 핵심 연구 질문입니다.

## 일하는 방식

1. **먼저 예측합니다.** 기대하는 결과와, 무엇이 나오면 결정을 바꿀지를 실행 전에 적습니다.
2. **얻은 것과 잃은 것을 따로 셉니다.** 새로 푼 문제로 원래 되던 일의 손실을 가리지 않습니다.
3. **기본 모델과 비교합니다.** 우리의 이전 버전을 이긴 것만으로는 충분하지 않습니다.
4. **실패를 남깁니다.** 바로잡은 결론은 이전 결론과 연결해 둡니다.

## 오픈소스 기여

팀원 [@unamedkr](https://github.com/unamedkr)의 병합된 작업입니다.

| 프로젝트 | 기여 내용 |
|---|---|
| [llama.cpp #33544](https://github.com/ggml-org/llama.cpp/pull/33544) | SYCL 외적 연산에서 메모리에 연속되지 않은 입력 지원 |
| [Unsloth #23149](https://github.com/unslothai/unsloth/pull/23149) | MoE 모델에서 LoRA 학습 대상을 고르는 방식 수정 |
| [Unsloth Zoo #3378](https://github.com/unslothai/unsloth-zoo/pull/3378) | 실제 메모리 사용량에 맞춘 디스크 오프로딩 계획 |
| [LLVM #246644](https://github.com/llvm/llvm-project/pull/246644) | SPIR-V용 CUDA/HIP 커널의 호출 규약 수정 |

## 함께 공개한 연구

| 프로젝트 | 하는 일 | 상태 |
|---|---|---|
| [**Scanning**](https://github.com/ailab-kr/scanning/blob/main/README.ko.md) | 정보가 있는 곳을 모델에 가르쳐 원문을 찾아 인용하게 합니다 | 연구 공개판 |
| [**OpenGPU**](https://github.com/ailab-kr/opengpu) | CUDA C++ 코드를 고치지 않고 다른 칩에서 실행하고, 얼마나 잘 되는지 측정합니다 | 연구 |
| [**R2D2OS**](https://github.com/ailab-kr/r2d2os/blob/main/README.ko.md) | 설치 없이 브라우저 탭에서 Linux, Python, LeRobot을 실행해 로봇팔을 움직입니다 · [체험하기](https://ailab-kr.github.io/r2d2os/) | 시제품, [실제 로봇팔 구동](https://github.com/ailab-kr/r2d2os/blob/main/README.ko.md#실제-로봇팔에서) |
| [**aiboot**](https://github.com/ailab-kr/aiboot/blob/main/README.ko.md) | USB로 PC를 켜면 바로 로컬 LLM 서버가 됩니다 | 연구, 가상 머신에서 시험 |
| **ZERO H** [RED](https://github.com/ailab-kr/zeroh-red) · [BLUE](https://github.com/ailab-kr/zeroh-blue) | AI 에이전트의 보안을 평가하고 방어합니다 | 시험판 |

## 적용 분야와 2027 로드맵

| 분야 | 하는 일 | 상태 |
|---|---|---|
| **2D CAD 도면과 야장 자동화** | 손글씨 점검 야장을 읽어 도면과 물량표로 정리 | 연구개발 진행 중 |
| **AI 에이전트 보안** | ZERO H RED와 BLUE를 이용한 공격 평가와 방어 | 시험판 공개 |
| **사무 문서** | 여러 파일에 걸친 숫자, 규정, 예외 확인 | 연구개발 진행 중 |

2027년에는 이 분야의 작은 특화 모델을 만들고, 새로 얻은 능력과 함께 지켜 낸 능력을 측정합니다. GPU 2장에서 검증한 학습 확인 방법도 더 큰 시스템으로 넓힐 계획입니다.

## 협력 기관

별개의 법인인 **(주)퀀텀아이**(QuantumAI Inc.)와 긴밀히 협력합니다. 퀀텀아이는 데스크톱 앱 QuantumAI에 Hexa와 WISDOM을 적용하고, 실제 업무에서 만난 문제를 연구소로 가져옵니다.

[**H3Lab**](https://h3lab.kr/)은 연구에 필요한 AI PC를 지원합니다. H3Lab은 AI PC와 로컬 AI 연결, 업무 서비스를 제공합니다.

**핵심 학습 레시피와 전체 실험 로그는 비공개 저장소에서 관리하며, 별도 협약을 맺은 컨소시엄 및 협업 기업에만 제한적으로 공개합니다.** 함께 연구하고 싶으시면 관심 있는 프로젝트에 이슈를 남겨 주세요.
