10주차 정리  

1. 차이: 9주차(deployment와 pod 관련 명령어들: kubectl의 create, get, delete 등)와 달리, 이번엔 파일을 만들어 선언해 실행할 것.(kubectl apply -f filename.yaml)  

2. Deployment 3계층:  
    -Deployment: 앱을 어떤 모습으로 배치할지(버전, 개수, 교체방법 등) 선언  
    -ReplicaSet: 복제 pod의 집합  
    -Pod  

3. YAML:  
    -읽기: apiVersion(확인: kubectl api-resources), kind(만드는 것: Deployment, Service, CongiMap, Secret)  
    -template: pod 설계도로서, , metadata(name)와 spec(원하는 상태)이 여기에 속함.  
    -IP, 이름 모를 때 label로 pod을 찾아낼 수도 있음. selector의 matchLabel과 같아야 함.  
    -차이: 여러 nginx 컨테이너를 직접 추가하고 conf도 써야 했던 compose와 달리, k8s에선 파일 하나에 selector랑 ports 몇 줄로 설정하면 됨. 또한 해당 label의 pod를 자동으로 추적함.  

4. 서비스 응답 확인 명령해석:
    kubectl run lb-check --rm -i --restart=Never --image=busybox:1.37 -- sh -c '....'  
            pod run시킴.    interactive(내 터미널로 출력)   (리눅스 기본명령이 든)이미지  
                        끝나고 rm   (restart 없이)끝내기                컨테이너 실행명령  
                                                                        '....' shell 실행  