13주차 정리  

1. 단어  
    -Sync: 동기화(둘을 같게 맞추기)  
    -Drift: 표류(실제상태가 선언에서 조금씩 벗어남)  
        -원인: 누군가 kubectl edit, cluster 설정 직접 변경해 git 선언과 달라짐.  
    -Prune: 가지치기(리소스가 git에서 지워지면 cluster에서도 지워짐)  
    -Self-heal: 자가치유(git 기준으로 되돌리기)  
    -Metric: 시간에 따른 측정값  
    -Grafana(=Graph+kibana): metric을 그래프와 대시보드로 보여주는 시각화 도구  

2. 푸쉬: gitHub Actions -> kubectl apply -> [k8s cluster]  
    -CI에 권한(cluster 접속) 필요.  
    -배포기록: 파이프라인 로그(따로 관리해야)  
3. 풀: [Git 저장소] <--감시-- [Argo CD] --적용--> [k8s cluster]  
                            (cluster 안)  
    -외부에 권한 안 줌.  
    -배포기록: git 히스토리  

4. 선언형: git은 원하는 상태, cluster는 현 상태, Argo CD는 감시자  

5. Argo CD 설치시 명령문: 
    -kubectl create namespace argocd: Argo CD가 있을 namespace 생성  
    -kubectl apply -n argocd --server-side --force-conflicts -f (URL)  
                            서버에서 대용량 설정 적용.              (URL)의 YAML을 적용.  
                                            충돌시 새 설정으로.  