11주차 정리  

1. 설정분리  
    -configMap: 설정과 이름(파이선의 딕셔너리처럼)  
    -secret: 비밀번호, 토큰, 키 등을 담지만 암호화는 안 됨.  
    --base64로 디코딩됨.  
    --그래도 get문에선 안 보임.  
    -stateless: 설정은 configMap과 secret에, 데이터는 DB(Redis)에 있고 pod은 delete해도 새로 생겨남.  

2. 명령어(base64 관련):  
    kubectl get secret guestbook-secret -o jsonpath='{.data.REDIS_PASSWORD}' | base64 -d; echo  
                                        '{}' 칸만 꺼내기                    파이프(|: 뒤 명령으로 앞 명령을 출력시킴)  
                                                                                base64를 원래 글자로.  
                                                                                        세미콜론(성공여부 무관, 다음 실행)  
                                                                                            줄바꿈(프롬프트 붙는 거 방지)  

3. 수정: kubectl edit configmap guestbook-config #I, esc, :wq, 엔터  
    -반영시 rollout restart  

4. 헬스체크: 앱은 살아있지만 응답을 못하는 등의 경우에 빠질 수 있기에 확인 필수.  
    -readyz(와 healthz): z는 관례적인 URL 경로(Redis가 안 되면 503)  
    -probe: 살아있는지(liveness) 확인 안 되면 컨테이너 죽이고 재시작, pod에서 요청 받을 준비(readiness) 안 돼있으면 트래픽을 끊음.  