# Marine Fish Video Annotation

## 프로젝트 개요
- **목표**: 해양/수산 영상에서 어류(Fish) 객체를 분류·태깅하여 AI 학습용 데이터셋 구축
- **기간**: 단기 실습
- **주요 작업**:
  - Label Studio를 이용한 이미지 분류(Classification) 태깅 실습
  - CVAT을 이용한 영상 프레임 단위 Bounding Box + Tracking 라벨링

## 사용 툴
- **Label Studio**
  - 이미지 업로드 -> Fish / Not Fish 분류 태깅
  - 태깅 결과 Export (CSV/JSON)
- **CVAT**
  - Docker 기반 설치 및 실행
  - 625프레임 영상에 대해 Bounding Box Tracking 라벨링
  - 결과를 COCO 1.0 JSON으로 Export

## 결과물
- **Label Studio**
  - 소규모 어류 이미지 데이터셋 분류 태깅
  - 라벨링 가이드라인 설계 및 태깅 경험
- **CVAT**
  - 625 프레임 어류 영상에 대해 Bounding Box Tracking 완료
  - Fish 클래스 COCO 1.0 데이터셋 생성 (annotations.json)

## 활용 가능성
- 해양/수산 영상 데이터의 체계적 분류·태깅 프로세스 이해
- 실제 AI 모델 학습(YOLO, Faster R-CNN 등)용 데이터셋으로 확장 가능
- 영상 기반 데이터셋 구축 및 관리 워크플로우 경험

## 키워드
`Label Studio` `CVAT` `COCO Dataset` `Bounding Box` `Tracking` `Image Classification`  
