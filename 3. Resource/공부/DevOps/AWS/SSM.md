---
노트 생성 시각: "2026년 12월 04일 11시 55분"
tags:
  - DevOps
---

*AWS System Manager*

SSM Agent가 설치되어 있는 EC2 등에 대하여 연결하고 중앙에서 관리하는 서비스 쯤으로 생각하시면 됩니다

여러 기능이 많은데
대표적으로 Session Manager를 통해 [[IAM|IAM]] 인증 및 권한으로 EC2 세션에 연결하여 EC2의 console(shell 등)을 여는데 사용할 수 있습니다

# SSM Agent
경량화된 소프트웨어구요

EC2 같은 데에서 업데이트 등을 원격으로 수행할 수 있도록 하는 것입니다