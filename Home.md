# 일상생활 중 건강모니터링을 위한 생체신호 딥러닝 분석 연구
⚠ 이 프로젝트는 한국저작권위원회에 저작권이 등록된 소스코드로, 재사용 및 배포가 어렵습니다. ⚠
( ⚠ This project is a source code copyrighted by the Korea Copyright Commission, and it is difficult to reuse and distribute yet. ⚠ )

- 신호분석
- 개발자 : 방소윤 (BangSoYoon) , 공정민(KongJeongMin)
- SW개발환경 (툴,언어) : MATLAB
- 사용 함수 : MEMD , IIR FILTER 관련 필터디자이너 함수

1. 개발
> * MATLAB
> > <h6>(1) BCG 생체신호 데이터 수집 및 배열 재배치<br/><br/>
> > (2) 재배치 배열에 MEMD 적용<br/><br/>
> > (3) MEMD를 통해 추출한 IMF 1~9 사용하여 IPD Data 추출<br/><br/>
> > (4) IIR Filter를 통한 데이터 (신호) 분석 <br/><br/>
> > 호흡 cutoff frequency : 0.2Hz, 0.48Hz
> > 심박 cutoff frequency : 1.05Hz, 2.5Hz
</h6>
<h6>호흡과 심박의 경우 참고 논문을 기반으로 수정하였다. 
[참고 논문]  김종화, 황민철, 김영주, 남기창 (2007). 
     호흡률 추출을 위한 PPG 신호처리 방법에 관한 연구. 대한인간공학회 학술대회논문집,             292-295
     Non-Invasive Detection of Respiration and Heart Rate with a Vehicle Seat Sensor, NCBI,        Grace Wusk* and Hampton Gabler, May 2018 
</h6>

2. 향후 개선점
> 호흡과 심박 추출에 있어 IIR Filter를 적용했지먄 향후 MEMD 기법을 사용하여 특정 주파수 대역을 뽑아내어 추측하는 방향이 있다. 


 

