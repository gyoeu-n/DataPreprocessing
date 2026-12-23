# 큰 카테고리 묶음 (5개 그룹)
1. 식별자 및 시간 (식별·추적용)<br>
```Flow ID, Source IP, Source Port, Destination IP, Destination Port, Protocol, Timestamp```
- 역할: 5-tuple 룰 헤더 구성, 로그 대조, 공격 시간대 필터링

2. 볼륨 및 방향성 (트래픽 규모·비대칭성)<br>
```Total Fwd Packets, Total Backward Packets, act_data_pkt_fwd, Flow Duration```
- 역할: 요청 대비 응답 비율 확인, 편방향 공격(DoS/스캔)과 정상 세션 분리

3. 속도 및 임계치 (DDoS · 포트 스캔 · 무차별 대입 폭주 탐지)<br>
```Flow Packets/s, Fwd Packets/s```
- 역할: detection_filter / threshold의 초당 발생 횟수 튜닝 참고(DDoS 트래픽 폭증, 포트 스캔 속도, 로그인 무차별 대입 시도 빈도 감지에 활용; 정상 피크 트래픽과 구분하려면 1번·5번 그룹과 함께 확인)

4. 패킷 크기 (페이로드 길이 특성)<br>
```Fwd Packet Length Max, Bwd Packet Length Max```
- 역할: dsize 기반 룰 설계나 비정상 크기 패킷 필터링 기준
6. TCP 플래그 및 라벨 (상태·정답/룰 메타데이터)<br>
```Fwd PSH Flags, FIN Flag Count, SYN Flag Count, RST Flag Count, PSH Flag Count, ACK Flag Count, Label```
- 역할: flags 조건 도출 및 룰의 msg·평가 정답 라벨링