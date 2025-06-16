# Nutrifit

## **📌 프로젝트 소개**

Nutrifit은 사용자의 개인 신체 정보와 섭취한 식단 데이터를 기반으로 부족한 영양소를 보충해주는 개인 맞춤형 식단 추천 서비스를 제공합니다.

FoodLens를 활용하여 음식 이미지를 인식하고, Harris-Benedict 식을 적용해 사용자별 기초대사량과 권장 섭취량을 산출합니다.

사용자가 섭취한 음식 데이터를 기반으로 부족한 영양소를 고려하여, 사용자 맞춤형 다음 식단을 추천합니다.

---

## **사용 환경 및 요구 환경**

| **구분** | **버전** |
| --- | --- |
| Android SDK | Min: 23, Target: 34 |
| FoodLens API | v2 |

---

## **FoonLens API**

Nutrifit은 사용자가 촬영하거나 업로드한 이미지에서 음식을 분석하기 위해 FoonLens API를 사용하고 있습니다.

FoodLens는 이미지에서 음식의 종류와 양을 분석해주는 API입니다.

FoodLens의 정확도는 음식의 종류를 판별할 때는 약 95%, 음식의 종류와 양까지 판별할 때는 약 90%입니다.

Nutrifit GitHub 문서의 프로젝트를 실행하기 위해서는 FoodLens API App/Company Token을 발급받아야 합니다.

FoodLens API App/Company Token 발급은 FoodLens 웹사이트를 참고하세요. https://www.doinglab.com/ko/product/foodlens

FoodLens의 요구 환경은 대부분 Nutrifit의 요구 환경과 동일하지만, 자세한 요구 환경은 FoodLens의 GitHub 문서를 참고하세요. https://github.com/doinglab/FoodLensSDK

---

## **FoonLens API App/Company Token 발급 후 적용**

FoonLens 웹사이트(https://www.doinglab.com/ko/product/foodlens) 를 통해 FoodLens API App/Company Token을 발급받았다면,

Nutrifit 프로젝트 내에 해당 Token 값을 넣어주어야 Nutrifit 프로젝트를 실행할 수 있습니다.

```
Nutrifit/
└─ android/
    └─ src/
        └─ main/
            └─ res/
                └─ values/
                    └─ string.xml
```

프로젝트의 해당 경로에 있는 string.xml 파일의 내용을 아래와 같은 형식으로 수정하세요.

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string name="app_name">Nutrifit</string>
    <string name="user_information">User Information</string>
    <string name="food_lens">Food Lens</string>
    <string name="foodlens_app_token">[App Token]</string>
    <string name="foodlens_company_token">[Company Token]</string>
</resources>
```

또한 FoonLens API App/Company Token을 발급받았을 때 설정한 프로젝트명으로 Nutrifit 프로젝트의 프로젝트명을 변경해야 합니다.

