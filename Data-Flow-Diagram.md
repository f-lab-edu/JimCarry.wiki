JimCarry 프로젝트의 Data Flow Diagram 입니다.

# 매칭 관련 동작 흐름

### 1. **사용자측에서 견적 요청 이벤트 발행** (Producer)

- 사용자 견적 요청 후, 해당 정보를 Kafka 토픽에 이벤트로 발행 후 견적 요청 정보를 DB에 저장

### 2.기사님측에서 견적 요청 이벤트 구독 (Consumer)

- 사용자 견적 요청에서 발행한 이벤트를 수신 하고, 해당 견적 요청 정보를 DB에서 조회

### 3.기사님측에서 견적 확정 이벤트 발행 (Producer)

- 기사님의 원하는 사용자의 견적요청 정보를 확정을 하고 Kafka 토픽에 이벤트로 발행 후 확정 정보를 DB에 저장

### 4.사용자 측에서 견적 확정 이벤트 구독 (Consumer)

- 사용자 측에서 기사님의 견적 확정 이벤트를 수신 하고, DB에서 견적 확정 정보 리스트를 조회

### 5.사용자 측에서 견적 채택

- 사용자 측에서 견적 확정 정보 리스트 중 원하는 견적 건을 채택 후 이사 정보 DB에 저장




![JimCarry DFD drawio](https://github.com/user-attachments/assets/7afaf4bf-b569-486c-828c-94a863f15ca3)

1. 엔티티(사각형) - 데이터가 발생 하는 시작과 종료를 표현

![image](https://github.com/user-attachments/assets/40e2ab14-cc66-4230-814b-98e5f4693856)

2. 프로세스(타원형) - 데이터를 처리하는 프로세스를 표현

![image](https://github.com/user-attachments/assets/9926a90e-4834-4205-9af3-991e160119ee)

3. 데이터 흐름(화살표) - 데이터의 흐름을 표현

![image](https://github.com/user-attachments/assets/c592022f-7b64-4b57-bb7d-6ea0fbad838f)
