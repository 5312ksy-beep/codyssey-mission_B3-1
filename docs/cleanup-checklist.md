# 리소스 정리 체크리스트

`ap-northeast-2`의 `codyssey-web`과 `codyssey-vpc`가 실습 대상이다. [외부 접속 증빙](evidence/01-external-home.png)을 저장했다. 실제 삭제가 확인되면 확인 시각과 콘솔 상태를 기록한다.

| 완료 | 리소스 | 콘솔 확인 기준 | 확인 결과 |
|---|---|---|---|
| ☐ | EC2 | `codyssey-web`이 `종료됨(terminated)` 상태이거나 인스턴스 목록에서 사라짐 | 대기 |
| ☐ | EBS | 종료 전에 확인한 루트 볼륨 ID가 **EC2 → 볼륨** 목록에서 사라짐 | 대기 |
| ☐ | Elastic IP | EC2의 탄력적 IP 열에서 연결된 EIP가 없는 것을 확인했다. **EC2 → 탄력적 IP**에서 해당 실습용 할당 여부를 최종 검토한다. | 자동 공인 IPv4 사용 · 할당 목록 확인 대기 |
| ☐ | Internet Gateway | VPC 삭제 후 **인터넷 게이트웨이** 목록에서 `codyssey-igw`가 사라짐 | 대기 |
| ☐ | VPC | **VPC → 내 VPC**에서 `codyssey-vpc`가 사라짐 | 대기 |
| ☐ | Subnet · Route Table · Security Group | 실습 서브넷, 연결된 라우팅 테이블, `codyssey-web-sg`가 목록에서 사라짐 | 대기 |
| ☐ | EC2 키 페어 | 실습 전용 `codyssey-key-3`을 더 사용하지 않는 경우 키 페어 삭제 확인 | 대기 |
| ☐ | Billing | EC2, EBS, 공인 IPv4 사용량을 확인 | 대기 |

1. **EC2 → 인스턴스 → `codyssey-web` → 스토리지**에서 루트 볼륨 ID를 기록한다. 인스턴스 상태 메뉴에서 **인스턴스 종료**를 선택한다.
2. EC2가 종료된 뒤 **볼륨**에서 루트 볼륨 ID로 검색한다. 실습 볼륨이 `available`로 남아 있다면 기록한 ID와 대조한 뒤 삭제한다. **탄력적 IP** 화면에서 실습용 EIP를 별도로 할당했는지도 확인한다. [EBS 종료 시 동작](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/preserving-volumes-on-termination.html)
3. **VPC → 내 VPC → `codyssey-vpc` → 작업 → VPC 삭제**로 이동한다. 함께 삭제될 목록에서 실습 서브넷, 라우팅 테이블, 보안 그룹, IGW를 확인한다. EC2 종료 뒤 콘솔에서 VPC를 삭제하면 연결된 기본 네트워크 구성 요소도 함께 정리할 수 있다. [AWS VPC 삭제 안내](https://docs.aws.amazon.com/vpc/latest/userguide/delete-vpc.html)
4. 콘솔 목록을 각각 새로고침해 삭제를 확인하고 체크리스트를 채운다. 필요하면 Billing 화면이나 삭제 확인 화면을 추가한다.
