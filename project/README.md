# 기말 프로젝트

[발표 자료](DevOps_202344033.pptx)

## PowerShell ParserError

- 증상: 붙여넣은 명령 실행 안 됨.
- 확인: `bash <<'EOF'` 줄에 `ParserError` 뜸.
- 원인: Bash용 `<<` 문법을 PowerShell에 입력함.
- 조치: 도움받아 `wsl bash -lc` 방식으로 다시 실행.
- 결과: minikube 시작됨.

## port-forward 끊김

- 증상: Argo CD 화면 안 나옴.
- 확인: `kubectl -n week10 get pods`에서 방명록 Pod는 `Running`. 접속용 터미널에 `^C` 기록 있었음.
- 원인: `Ctrl+C`로 port-forward가 끊김.
- 조치: `wsl kubectl -n argocd port-forward svc/argocd-server 8443:443` 다시 실행.
- 결과: Argo CD 화면 다시 나옴.
