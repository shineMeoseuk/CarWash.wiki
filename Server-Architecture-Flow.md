## 배포 아키텍처.

> 목표 : Github 에 Push 하면 분산 서버에 무중단 배포.<br>
> 무중단 배포 아키텍처는 블루-그린 배포를 적용.<br>
> "LoadBalancing" 은 "Round-Robin" 알고리즘을 적용.<br>

총 6대의 서버 인스턴스를 사용.
- WAS1
- WAS2
- Nginx
- Jenkins
- Redis-Cache, Redis-Session
- MySQL-Master, MySQL-Slave

### 동작 시나리오.
- Github로 Push -> Jenkins서버로 Webhook 전송.
- Jenkins 서버에서 CI(테스트 및 빌드).
- 빌드한 jar 파일 및 배포 스크립트 실행.
- 배포 스크립트를 통해 분산 서버에 무중단 배포 적용.

![구성도]()
