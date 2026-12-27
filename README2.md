# 네트워크 엔지니어를 준비하며 남긴 실습 기록

처음에는 MobaXterm에서 명령어를 하나씩 입력하고, 화면에 쭉 뜨는 정보를 읽어 보는 것 자체가 재미있었습니다. 약간은 옛날 DOS 게임을 하는 기분이랄까요? 

그러다 보면 가끔 ‘어라, 이건 왜 이렇게 나오지?’ 싶을 때가 있었습니다. 그럴 때 명령어를 하나 더 입력해 보고 로그도 살펴보면서, 결국 그 이유를 알아냈을 때가 가장 보람찼습니다.

클라우드·보안 교육 과정에서 평일에는 그날 실습한 내용을, 주말에는 한 주의 핵심 내용을 정리했습니다. 특히 제가 헷갈렸던 부분이나 직접 겪은 오류는 **오답노트를 쓰듯이** 기록해 뒀습니다.

## 📌 대표 프로젝트

팀원들과 함께 진행한 프로젝트 중 세 가지를 추렸습니다. 프로젝트명을 클릭하시면 당시 실습 기록을 보실 수 있습니다.

| 프로젝트 | 제가 맡은 부분 | 작업 후 확인한 내용 |
| --- | --- | --- |
| [캠퍼스 네트워크 VLAN 구성][vlan] | EVE-NG에서 스위치 10대에 VLAN 9개를 구성하고 단말 연결 포트에 PortFast를 적용했습니다. | 액세스 스위치 6대의 포트별 VLAN 배정 내역을 비교하고, ASW101에서 PortFast 적용 여부를 확인했습니다. |
| [FortiGate 보안 정책 설정 및 검증][fortigate] | DoS 방어 정책을 설정한 뒤 장비 로그를 분석하고, Wireshark로 서버에 도달한 패킷을 살펴봤습니다. | ICMP, TCP SYN, UDP 세 유형의 로그에서 `clear_session`을 확인했습니다. 시험 후 보낸 ping 요청 4건에도 모두 응답이 왔습니다. |
| [Linux 기반 학과별 웹 서비스 구축][apache] | Apache 서버 한 대에서 VirtualHost로 학과별 홈페이지를 분리하고, firewalld에서 TCP 8081~8083 포트를 열었습니다. | Windows 호스트에서 NAT 주소로 세 학과 홈페이지에 접속했습니다. 실습망 내부에서는 학과별 국문·영문 페이지가 열리는지 확인했습니다. |

## 🔎 실습하면서 기억에 남았던 일

### PortFast를 설정했는데 왜 경고 문구가 뜰까?

캠퍼스 네트워크를 구성하던 중 스위치에 PortFast를 설정했더니 다음과 같은 문구가 떴습니다.

```text
Warning: portfast should only be enabled on ports connected to a single host.
```

문구의 의미를 찾아보면서 스위치끼리 연결된 포트에 PortFast를 잘못 적용하면 일시적으로 루프가 생길 수 있다는 점을 배웠습니다.

제가 설정한 단말 연결 포트에 실제로 적용됐는지도 궁금했습니다. `show spanning-tree interface e0/2 detail`을 입력하고 출력 결과를 쭉 읽어 내려가다 보니, 제가 찾던 한 줄이 보였습니다.

```text
The port is in the portfast edge mode
```

처음에는 발표 자료를 설정 명령어 위주로 만들었는데, 나중에는 이 경고 문구와 적용 결과도 함께 넣었습니다.

### [똑같이 포트를 내렸는데 왜 HSRP 상태가 다를까?][hsrp]

GW1의 외부 회선과 내부 트렁크를 각각 내려 봤습니다. 두 경우 모두 GW2가 `Active`로 표시됐습니다. 그런데 정작 포트를 내린 GW1의 상태가 달랐습니다.

| GW1에서 내린 포트 | GW1 상태 | 상태가 달라진 이유 |
| --- | --- | --- |
| 외부 회선 `e0/0` | `Standby` | Tracking으로 GW1의 우선순위가 120에서 90으로 낮아져 GW2(100)가 Active 역할을 넘겨받았습니다. Hello 메시지는 계속 주고받을 수 있었습니다. |
| 내부 트렁크 `e0/1` | `Init` | VLAN 서브인터페이스까지 함께 내려가면서 HSRP Hello 메시지를 주고받을 수 없었습니다. |

두 결과를 나란히 놓고 보니, 장애를 감지하기 위해 추적하는 인터페이스와 HSRP가 실제로 동작하는 인터페이스가 어떻게 다른지 이해가 됐습니다.

### [NFS 파일시스템 변경 후 발생한 HTTP 500 오류][nfs]

Kubernetes 프로젝트에서 NFS 파일시스템을 변경한 뒤 웹페이지가 열리지 않았습니다. 브라우저에는 `HTTP 500`이 떴는데, Pod 안에서 웹 파일을 확인해 보니 `Stale file handle`이라는 문구가 보였습니다. Nginx 로그에도 같은 문구가 남아 있었습니다.

기존 Pod가 변경 전 파일시스템을 계속 참조하고 있었습니다. Deployment를 순차적으로 재시작하니 웹 서비스 4개가 모두 정상적으로 열렸습니다.

마침 [바로 다음 날에도 NFS 공유 경로를 변경할 일][next]이 있었습니다. 이번에는 순서를 바꿨습니다. 먼저 Pod가 모두 종료된 것을 확인하고 공유 경로를 변경했습니다. 작업을 마친 뒤에는 각 NodePort에 `curl`로 요청을 보내 네 서비스의 정상 응답을 확인했습니다.

## 📖 그 밖의 실습 기록

- [Apache는 정상인데 외부에서 홈페이지가 열리지 않을 때][web] · 서버에서 게이트웨이까지 어떤 순서로 점검했는지 정리했습니다.
- [Terraform으로 AWS 인프라를 구축하고 EKS에 웹 서비스 배포하기][eks] · 노드와 Pod 상태를 살펴보고 ALB를 통해 `HTTP 200 OK` 응답을 확인했습니다.
- [AWS 리소스 보안 진단][ebs] · EBS 볼륨 6개에 암호화가 적용되지 않은 것을 확인하고 개선할 사항을 정리했습니다.

## 📚 과목별 학습 기록

- **네트워크와 서버**　[네트워크][d1] · [Linux][d2] · [보안][d8]
- **클라우드와 자동화**　[AWS][d3] · [Docker][d4] · [Kubernetes][d5] · [Ansible][d6] · [Terraform][d7]
- **전체 기록**　[트러블슈팅][d9] · [프로젝트][d10]

[vlan]: https://github.com/YGJ1203/Cloud-IaC-Study/blob/main/10-Projects📖/연습%20프로젝트/연습%20프로젝트1.md
[fortigate]: https://github.com/YGJ1203/Cloud-IaC-Study/blob/main/10-Projects📖/AWS%20보안%20프로젝트/11-25.md
[apache]: https://github.com/YGJ1203/Cloud-IaC-Study/blob/main/10-Projects📖/리눅스%20이관%20프로젝트/0904%20프로젝트.md
[hsrp]: https://github.com/YGJ1203/Cloud-IaC-Study/blob/main/09-Troubleshooting💀/01-Network/TroubleShooting5.md
[web]: https://github.com/YGJ1203/Cloud-IaC-Study/blob/main/10-Projects📖/리눅스%20이관%20프로젝트/이관%20프로젝트%20TroubleShooting.md
[nfs]: https://github.com/YGJ1203/Cloud-IaC-Study/blob/main/10-Projects📖/Docker%20%26%20K8s%20기반%20프라이빗%20클라우드%20환경%20구축%20프로젝트/09-28%20프로젝트.md
[next]: https://github.com/YGJ1203/Cloud-IaC-Study/blob/main/10-Projects📖/Docker%20%26%20K8s%20기반%20프라이빗%20클라우드%20환경%20구축%20프로젝트/09-29%20프로젝트.md
[eks]: https://github.com/YGJ1203/Cloud-IaC-Study/blob/main/10-Projects📖/AWS%20프로젝트/10-23.md
[ebs]: https://github.com/YGJ1203/Cloud-IaC-Study/blob/main/10-Projects📖/AWS%20보안%20프로젝트/11-17.md
[d1]: https://github.com/YGJ1203/Cloud-IaC-Study/tree/main/01-Network
[d2]: https://github.com/YGJ1203/Cloud-IaC-Study/tree/main/02-Linux
[d3]: https://github.com/YGJ1203/Cloud-IaC-Study/tree/main/03-AWS
[d4]: https://github.com/YGJ1203/Cloud-IaC-Study/tree/main/04-Docker
[d5]: https://github.com/YGJ1203/Cloud-IaC-Study/tree/main/05-Kubernetes
[d6]: https://github.com/YGJ1203/Cloud-IaC-Study/tree/main/06-Ansible
[d7]: https://github.com/YGJ1203/Cloud-IaC-Study/tree/main/07-Terraform
[d8]: https://github.com/YGJ1203/Cloud-IaC-Study/tree/main/08-Security
[d9]: https://github.com/YGJ1203/Cloud-IaC-Study/tree/main/09-Troubleshooting💀
[d10]: https://github.com/YGJ1203/Cloud-IaC-Study/tree/main/10-Projects📖
