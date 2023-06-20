## 🤖 ChatBot(Komoran + OpenAPI)
- 한국어 형태소 분석기 코모란(Komoran) 사용 <br>
- Weather API를 활용한 챗봇 구현
- 공공데이터 포탈의 Bus API를 활용한 챗봇 구현


![20230620_183544_1](https://github.com/Jgu0822/project3/assets/116870666/2fd09b02-2077-4d17-931a-1e97ea82265a)


```
1. 날씨를 알고 싶은 지역을 입력
2. 날씨 API를 사용해서 입력된 지역의 날씨를 DB에 저장
3. '지역명'+'날씨' 입력시 1차로 날씨가 있으면 2차로 지역검색
4. 지역이 DB에 저장되어 있으면 문의한 지역의 날씨를 출력
```
![날씨 ChatBot 구조](https://github.com/Jgu0822/project3/assets/116870666/638bea8b-0067-4351-9be5-53a73f0d05b9)
#### 날씨 챗봇 시연 <a href="https://drive.google.com/file/d/1Hl2spc64Xdv7ZAmgwdhROk0WrYie0ylR/view?usp=drive_link">동영상 - 링크 이동</a><br>

```
⚠️ 구현시 오류로 인해서 DB에 저장을 하지 않고 바로 출력으로 변경
1. 버스노선을 알고 싶은 버스를 입력
2. 버스 API를 사용해서 입력된 버스의 노선을 DB에 저장
3. '버스번호'+'버스' 입력시 1차로 버스가 있으면 2차로 버스번호검색
4. 버스번호가 DB에 저장되어 있으면 문의한 버스의 노선을 출력
```
![20230620_184438_1](https://github.com/Jgu0822/project3/assets/116870666/26af2caf-de36-480c-b93b-54953c8a6139)
![20230620_184438_2](https://github.com/Jgu0822/project3/assets/116870666/36701a81-462c-431e-a8a7-f0cf83615aa0)
#### 버스 챗봇 시연 <a href="https://drive.google.com/file/d/1u_ZJn6To3-jhnj2KW9-BIWV0hX6aXhw4/view?usp=drive_link">동영상 - 링크 이동</a><br>
