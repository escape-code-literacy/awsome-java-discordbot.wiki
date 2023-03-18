# 소개
디스코드 봇을 만드는 프로젝트입니다

# Branch Convention
아래의 branch를 바탕으로 진행하고자 합니다

(참고 : https://gmlwjd9405.github.io/2018/05/11/types-of-git-branch.html)

+ master
  + 릴리즈 branch를 최종 병합하는 main branch입니다
+ develop
  + 신규 기능들을 개발 및 통합하는 branch입니다
+ feature
  + (develop branch 분기) 특정 기능을 개발한 branch 입니다 (ex)feature/login)
+ release
  + (develop branch 분기) 배포될 정도의 기능 개발이 구현된 시점에 기능 동작 점검 및 추가 수정을 더한 후 최종 병합할 branch 입니다 (ex) release-1.0)
+ hotfix
  + (master branch 분기) 긴급 수정할 버그 발생 시 개선하여 병합할 용도의 branch 입니다 (ex) hotfix/login_error)

