## 필요 패키지 설치
pull으로 main 진행상황 모두 받아오고, requirements.txt 확인

- (가상환경 생성하지 않았을 경우) shell 실행후 가상환경 생성
```
python -m venv {venv name}
```
- 특정 버전 python으로 가상환경 생성
```
python3.12 -m venv {venv name}
```

- 가상환경 활성화
```
source {venv name}/bin/activate
```

- 패키지 다운로드
```
pip install -r requirements.txt
```

- 필요 패키지를 추가로 다운받은 경우, **@@슬랙에 얘기하고@@** requirements.txt 업데이트
```
pip freeze > requirements.txt
```
