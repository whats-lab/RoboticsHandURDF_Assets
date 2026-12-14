# RoboticsHandURDF_Assets

로봇 손(덱스터러스 핸드) URDF 모음. ROS 2 패키지(`dexhand_description`, ament_python)이자 Python 패키지로, 손별 URDF와 메시를 제공한다. 메시는 `dexhand-fetch`로 필요한 손만 받는다.

## 빌드·테스트·실행

```bash
uv build --wheel                    # Python 패키지 빌드 (CI와 동일)
python3 tools/check_readme.py .     # README의 손 목록이 robots/ 와 맞는지 검사 (CI와 동일)
pytest tests                        # dexhand-fetch 테스트
dexhand-fetch --list                # 받을 수 있는 손 목록
```

## 디렉터리 구조

- `robots/hands/<손>/`: 손별 URDF·메시·라이선스
- `dexhand_description/`: Python 패키지 (`hand_dir()`, `dexhand-fetch`)
- `tools/`: README 검사, 메시 목록 생성
- `tests/`: 테스트

## 하지 말 것

- main에 직접 push하지 않는다. 모든 변경은 PR로 올린다.
- 각 손 폴더의 원본 라이선스 파일을 지우거나 바꾸지 않는다.
- 손을 추가·삭제하면 README의 손 목록을 함께 고친다 (`tools/check_readme.py`가 검사).
