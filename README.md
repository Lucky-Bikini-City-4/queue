# 📌 다예약 (Dayeyak) - 대기열 서비스
<img width="880" height="349" alt="image" src="https://github.com/user-attachments/assets/645f2d98-4a91-46b6-8acd-5b597256736e" />
</br>
</br>

## 🗂️ Project Overview
- **프로젝트 이름**: 다예약  
- **진행 기간**: 2025.09.01 ~ 2025.10.02  
- **프로젝트 설명**:  Micro Service Architecture 기반 **통합 예약 서비스**
- **배포 주소** : http://54.180.116.224:10700/alarms/
- **팀 노션** : [🔗](https://www.notion.so/teamsparta/4-2612dc3ef51480679e40c1af55c69c0d)

</br>

## ⚙️ Tech Stack
- <img src="https://img.shields.io/badge/SpringBoot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white"/>  
- <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white"/>
- <img src="https://img.shields.io/badge/Apache%20Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white"/>
- <img src="https://img.shields.io/badge/Resilience4j-4C8BF5?style=for-the-badge&logoColor=white"/>
- <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white"/>  
- <img src="https://img.shields.io/badge/Notion-000000?style=for-the-badge&logo=notion&logoColor=white"/>



</br>

## 🏗️ 프로젝트 구조
```bash
📦 queue
 ┣ 📂 auth           # 사용자 인증/인가 처리
 ┣ 📂 r4j            # Resilience4j 설정
 ┣ 📂 config         # 환경설정
 ┣ 📂 domain.queue   # 대기열 도메인 (Entity, Repository, Service, Controller)
 ┣ 📂 exception      # 예외 처리 핸들러
 ┣ 📂 kafka          # Kafka 설정
 ┣ 📂 redis          # Redis 설정
 ┣ 📂 token          # Token Provider

```
</br>

##  🔑 핵심 기능
### 1️⃣ Resilience4j를 활용한 Rate Limit 적용


### 2️⃣ 대기토큰과 활성 토큰 

### 3️⃣ Scheduler를 활용한 활성 토큰 자동 생성

### 4️⃣ Message Queue를 활용한 예매와의 통신

</br>

## 🎯 알람 플로우 차트

![대기열_토큰_로직](https://github.com/user-attachments/assets/5d7f12c5-d8cb-4051-a5ef-eebad3b52d33)

</br>
</br>

## 📡 대기열 시연 영상
.

```

```

</br>




https://github.com/user-attachments/assets/e0230480-5478-4446-9a5f-8fec18dde95a



</br>

