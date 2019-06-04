# 오픈소스소프트웨어 활용 
## Convolutional Neural Network
## 프로젝트 목표
* 감정, 성별 인식률 높이기
* 상황에 맞는 음악 재생하기
* 상황에 맞는 글귀 가져오기
## 원본 저장소
* https://github.com/oarriaga/face_classification
## 참여자
* 김병진
* 박태원
* 한석준
## 개발환경
* window 10
* 파이썬 3.6
* tensorflow==1.7.0
* Keras==2.1.5
* numpy==1.14.2
* pandas==0.22.0
* opencv-python==3.4.0.12
* beautifulsoup4
* pygame
* matplotlib
## 라이센스
* [MIT](https://github.com/Kingwon2/7708_subject/wiki/%EB%9D%BC%EC%9D%B4%EC%84%BC%EC%8A%A4)
## 핵심파일
* image_emotion_gender_demo.py - main이 되는 파일, 최종 결과가 나온다.
* train_emotion_classifier.py - 감정 학습을 시키는 파일
* train_gender_classifier.py - 성별 학습을 시키는 파일
* crawling.py - 웹에서 정보를 불러오는 파일
* play_music.py - 상황에 맞는 음악을 재생시키는 파일
 
## 라벨
* 감정 {0 : angry}    {1 : disgust}    {2 : fear}    {3 : happy}    {4 : sad}    {5 : surprise}    {6 : neutral} 
* 성별 {0 : woman}    {1 : man}