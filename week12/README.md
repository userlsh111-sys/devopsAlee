12주차 정리  

1. Continuous..:  
    -CI(Integration): 주로 작은 변경을 자동으로 검사해 문제를 일찍 발견해 자주 통합하고 빌드함.  
    -CD  
        -Delivery: 언제든 배포 가능한 상태로서 중간중간에 승인 요망.  
        -Deployment: 검증을 통과한 변경을 운영까지 자동으로 반영시킴.  

2. 주요 용어들  
    -workflow: ".github/workflows/*.yml" 파일 하나면 workflow 하나다.  
    -trigger: 언제 돌릴지(push, pull_request, schedule, 수동)  
    -job: 작업 단위로, 각 job은 새 서버에서 시작된다.(needs로 실행순서도 정할 수도)  
    -steps: job 도중 한 단계  
    -runner: 실제로 돌아가는 서버  
        -runs-on: ubuntu-latest는 깃허브 쪽  
        -깃허브 액션은 run 줄을 실행시 0인지만 봄.  

3. 깃헙의 보호 기능들  
    -Branch Protection의 "Require status checks": 검사를 실패한 pr이 main에 merge되는 것을 막음.(통과 전까진 merge 비활성화.)  
    -Actions 로그: 맨 아래에서부터 위로 올라가니, 첫 번째 오류 줄을 찾을 것.  