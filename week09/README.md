9주차 정리

1. minikube 및 kubectl 설치:  
    -K8SVER=$(...): 괄호내용을 변수에 선언  
    -${}: 변수값 대입  
    -curl  
        --L: 주소가 옮겨졌으면 따라가기(Location)  
        --O: 받은 내용(Output)을 원래 파일 이름으로 저장  
        --s: 진행도 숨기기(silent)  
    -sudo install  
        --o root -g root: 파일을 복사하면서 주인 정하기 (owner랑 group)  
        --m 0755: 권한 rwxr-xr-x 누구나 실행(mode) 가능  
    -/usr/local/bin/: PATH에 들어 있는 폴더로, 어디서든 kubectl로 실행 가능  
    kubectl version --client: 로컬에 설치된 kubectl 버전 확인  

2. k8s(Kubernetes)  
    -배경: Docker compose(호스트 고장시 차선 노드 없음, 서버 1대에서만 작동, 트래픽 집중시 자동 증가 없음 등) 보완하고자 2015년 7월 출시.  
    -컨테이너화된 애플리케이션의 배포, 확장, 관리를 "자동으로" 처리해주는 "오픈 소스" 시스템.  
    -여담: 실무에선 AWS EKS 같은 관리형 클러스터를 쓰지만, 수업에서는 minikube 사용.  
        -kubectl 명령과 YAML은 동일하기에 kubectl과 YAML을 관리형 환경에서도 쓸 수 있음.  
    -차이: 작은 무대서 하나씩 명령하는 compose와 달리, k8s는 비교적 큰 무대서 최종목표를 선언하고 죽은 container도 자가치유한다.  
    -Pod: 하나 이상의 컨테이너(대부분 하나)를 묶은 k8s의 최소 배포 단위.  
    -Node: Pod가 실행되는 물리서버 또는 가상머신.  
    -Namespace: 한 Cluster(k8s 관리환경, Node 1개 이상)를 여러 구역으로 나눠 쓰는 칸막이.  
    
    3. kubectl(k8s 명령도구)  
        -구조: kubectl get pods mynginxname -o wide  
                도구    동  명  목(없어도 ㄱㅊ)  옵션  
        -동사: get(조회), describe(자세히 get), logs, exec(실행), run / create(만들기), delete  
        -옵션: -o wide(넓게 보기), -w(watch, 실시간), -A(모든), -n(특정), -l(label에 따라 고름)  
        -주의: pod는 delete해도 복구되지만 난수(get pod시 해시 다음으로 보임)가 달라짐. 즉, 데이터는 지워짐.  

4. 이미지 다운로드 실패시(9주차 교안 50쪽):  
    -minikube image load ghcr.io/내아이디/guestbook:v1  
    -minikube node에 직접 이미지를 복사한다.  