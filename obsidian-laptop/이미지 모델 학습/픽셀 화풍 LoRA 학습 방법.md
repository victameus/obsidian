---
tags:
  - AI
  - LoRA
  - 픽셀아트
created: 2026-12-26
---

# 픽셀 화풍 LoRA 학습 방법

FLUX.2 klein 4B Base에 원하는 픽셀 화풍을 추가하는 방법이다.

**순서:** 그림 준비 → 캡션 작성 → 설정 → 512px 시험 학습 → 결과 비교 → 1024px 최종 학습

> [!success] 2026-12-26 시험 학습 완료
> 512px, 1,000스텝으로 정상 동작을 확인했다. 결과는 아래 [[#시험 학습 기록]] 참고. 1024px 학습은 아직 해 보지 않았다.

## 환경

| 항목       | 내용                                                    |
| -------- | ----------------------------------------------------- |
| GPU      | RTX 5070 Ti 16GB                                      |
| RAM      | 32GB                                                  |
| 학습 도구    | AI Toolkit, `C:\ai-toolkit`                           |
| 모델       | `black-forest-labs/FLUX.2-klein-base-4B` (Apache 2.0) |
| 모델 저장 위치 | `C:\Users\mg0320\.cache\huggingface`                  |

## LoRA란?

원래 모델은 그대로 두고, 원하는 특징만 담은 작은 추가 파일을 학습하는 방식이다. 그림을 저장하는 것이 아니라 "이런 캡션에는 이런 그림"이라는 경향을 배운다. 그래서 **그림과 캡션의 품질이 가장 중요하다.**

## 1단계: 그림 준비

20~50장으로 시작한다.

- **화풍은 통일하고 나머지는 다양하게:** 그림체는 같아야 하고 인물, 머리, 옷, 표정, 구도는 달라야 한다. 한 인물이 많으면 그 얼굴만 나온다.
- **정수배 확대:** 128px 그림은 nearest-neighbor로 8배 키워 1024px로 만든다. 일반 확대는 픽셀 경계를 흐리게 한다.
- **제외할 그림:** 흐린 그림, 글자나 워터마크가 있는 그림, 거의 같은 그림
- **권리:** 직접 그렸거나 학습이 허용된 그림만 쓴다.

Windows의 경로 길이 제한을 피하려면 `C:\train\style`처럼 짧은 경로에 넣는다.

## 2단계: 캡션 작성

그림마다 이름이 같은 `.txt` 파일을 만든다.

- 그림: `001.png`
- 캡션: `001.txt`

```text
mypixel style, pixel art portrait of a woman with short brown hair and a blue jacket, smiling, plain background
```

- `mypixel style`은 화풍을 불러내는 **호출어**다. 모든 캡션에 똑같이 넣는다.
- 머리, 옷, 표정처럼 **나중에 바꾸고 싶은 것은 적는다.**
- 두꺼운 외곽선이나 색감처럼 **항상 나와야 하는 화풍의 특징은 적지 않는다.** 그래야 호출어에 묶인다.

## 3단계: 설정 파일

`C:\train\style.yaml`로 저장한다.

```yaml
job: extension
config:
  name: mypixel_v1
  process:
    - type: sd_trainer
      training_folder: C:/train/output
      device: cuda:0
      network: {type: lora, linear: 16, linear_alpha: 16}
      save: {dtype: float16, save_every: 250, max_step_saves_to_keep: 8}
      datasets:
        - folder_path: C:/train/style
          caption_ext: txt
          caption_dropout_rate: 0
          cache_latents_to_disk: true
          resolution: [512]
      train:
        batch_size: 1
        steps: 1500
        lr: 0.0001
        optimizer: adamw8bit
        noise_scheduler: flowmatch
        train_unet: true
        train_text_encoder: false
        gradient_checkpointing: true
        cache_text_embeddings: true
        dtype: bf16
      model:
        name_or_path: black-forest-labs/FLUX.2-klein-base-4B
        arch: flux2_klein_4b
        quantize: true
        qtype: qfloat8
        quantize_te: true
        qtype_te: qfloat8
        low_vram: true
      sample:
        sampler: flowmatch
        sample_every: 250
        width: 512
        height: 512
        guidance_scale: 4
        sample_steps: 20
        seed: 42
        samples:
          - prompt: "mypixel style, pixel art portrait of an old man with a white beard, green robe"
          - prompt: "mypixel style, pixel art portrait of a woman with red hair, angry"
```

| 항목 | 의미 | 조절 방법 |
|---|---|---|
| `steps` | 총 학습 횟수 | 화풍 1,500~2,500. 40장에 1,500이면 한 장을 약 37번 봄 |
| `lr` | 한 번에 배우는 양 | 결과가 깨지면 0.00005 |
| `linear` | LoRA 용량(rank) | 화풍이 덜 배이면 32 |
| `resolution` | 학습 해상도 | 512로 시험한 뒤 1024 |
| `save_every` | 중간 저장 간격 | 가장 좋은 시점을 고르는 데 필요 |

## 4단계: 실행

게임과 브라우저를 닫고 Ollama 모델도 내린 뒤, 아래 명령을 실행한다.

```powershell
C:\train\train.bat C:\train\style.yaml
```

> [!warning] `run.py`를 직접 실행하지 말 것
> AI Toolkit 06b9f3f는 캡션을 미리 처리할 때 메모리를 30GB 가까이 써서 16GB GPU에서 멈춘다. `train.bat`은 이 문제를 피해 학습을 시작하는 스크립트다.

- **중단:** `Ctrl+C`를 누른다.
- **재개:** 같은 이름으로 다시 실행하면 마지막 저장 지점부터 이어진다.
- **메모리 부족 오류:** 해상도가 512인지, 다른 프로그램이 GPU를 쓰는지부터 확인한다.

## 5단계: 결과 판단

`C:\train\output\mypixel_v1`에 250스텝마다 LoRA 파일과 샘플 그림이 저장된다. **손실(loss) 수치보다 샘플을 보고 판단한다.**

| 증상 | 원인 | 해결 |
|---|---|---|
| 기본 모델과 비슷함 | 학습 부족 | 스텝이나 rank를 늘림 |
| 화풍이 맞고 설명도 잘 따름 | 적절함 | 이 시점의 파일을 사용 |
| 다 같은 얼굴, 설명을 무시함 | 과적합 | 더 이른 저장본 사용, 그림 다양화 |
| 색이 타거나 형태가 깨짐 | 학습률이 높음 | `lr`을 절반으로 |

마지막 파일이 항상 가장 좋은 것은 아니다. 좋은 설정을 찾으면 `resolution: [1024]`로 바꾸고 이름도 새로 지어 최종 학습한다.

## 시험 학습 기록

| 항목 | 값 |
|---|---|
| 데이터 | 같은 그림체의 캐릭터 14명, 56장 |
| 설정 | 512px, 1,000스텝, rank 16, 학습률 1e-4 |
| 학습 시간 | 약 15분 (초당 1.1스텝) |
| 준비와 샘플 생성 포함 | 약 20분 |
| GPU 메모리 | 학습 초반 확인값 6.7GB |
| LoRA 파일 | 개당 46MB |

![[시험 학습 결과.png]]

왼쪽부터 0, 250, 500, 750, 1,000스텝이다.

- **500스텝부터** 얇은 선, 옆으로 살짝 돌린 얼굴 등 학습 그림의 특징이 뚜렷해졌다.
- 학습 데이터에 없던 노인과 여우 귀 캐릭터도 같은 화풍으로 나왔다.
- 호출어가 없는 보물상자 사진은 사진 화풍을 유지했다.
- **도트 느낌은 기본 모델보다 약해졌다.** 학습 그림이 일반 그림을 픽셀풍으로 바꾼 것이기 때문이다. 실제로 쓰려면 진짜 도트 그림이 필요하다.
- 노인의 미소가 사라지는 등 표정 지시를 덜 따르는 경우가 있다.

## 2차 학습 기록: 진짜 도트 그림

| 항목 | 값 |
|---|---|
| 데이터 | pebonius의 64px 애니메 초상화 19장 |
| 설정 | 512px, 1,000스텝, rank 16, 학습률 1e-4 |
| 학습 시간 | 약 15분 |
| 호출어 | `pebpixel style` |

![[2차 학습 결과.png]]

왼쪽부터 0, 250, 500, 750, 1,000스텝이다.

- 굵은 외곽선, 큰 픽셀, 차분한 색감이 뚜렷해졌다. **진짜 도트로 학습하니 1차와 달리 도트 느낌이 강해졌다.**
- **500스텝을 기본으로 골랐다.** 화풍과 설명 반영의 균형이 가장 좋다.
- 1,000스텝은 화풍이 더 강하지만 색이 탁해지고 세부가 단순해진다.
- 출처: [64px portraits](https://opengameart.org/content/64px-portraits), pebonius, CC BY 4.0. 결과물을 공개할 때 표시한다.

## 표정 편집을 학습할 때

변경 전후 그림이 쌍으로 필요하다.

- `folder_path`: 변경 **후** 그림과 캡션 폴더
- `control_path`: 변경 **전** 그림 폴더
- 두 폴더의 파일 이름을 똑같이 맞춘다.
- 캡션은 지시문으로 쓴다.

```text
Change the expression to a gentle closed-mouth smile. Keep the same character, hair, clothing, pose, background, and pixel art style.
```

기본 모델이 이미 표정을 잘 바꾸므로 화풍부터 학습하는 편이 낫다.

## 체크리스트

- [ ] 같은 화풍의 그림 20~50장 모으기
- [ ] 정수배로 확대해 `C:\train\style`에 넣기
- [ ] 모든 그림에 호출어가 들어간 캡션 만들기
- [ ] `C:\train\style.yaml` 저장
- [ ] 512px로 1,500스텝 시험 학습
- [ ] 250스텝 간격 샘플을 비교해 가장 좋은 시점 고르기
- [ ] 1024px로 최종 학습
- [x] `gen.bat`에 LoRA 적용 기능 추가 (`--style pebpixel`)
