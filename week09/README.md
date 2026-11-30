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