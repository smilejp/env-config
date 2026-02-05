# Agent Rules

이 repo에서 작업하는 Agent(Claude Code)가 따라야 할 규칙.

## 설정 추가 규칙

새로운 설정(config)을 추가할 때 반드시 다음을 수행:

### 1. 폴더 구조
```
env-config/
├── {tool-name}/      # 도구별 폴더 생성
│   └── config        # 설정 파일 (원본 파일명 또는 config)
```

### 2. README.md 업데이트
- 구조 섹션에 새 폴더 추가
- 설치 방법 섹션에 심볼릭 링크 명령어 추가

### 3. AGENT_README.md 업데이트 (필수)
새 설정 추가 시 **반드시** AGENT_README.md에 다음 내용 추가:

1. **Homebrew 패키지** (해당되는 경우)
   - 섹션 1에 필요한 brew 패키지 추가

2. **추가 설치 명령어** (해당되는 경우)
   - 별도 설치가 필요하면 새 섹션 추가

3. **심볼릭 링크**
   - 섹션 3에 백업 및 링크 명령어 추가
   - 형식:
     ```bash
     [ -f {원본경로} ] && mv {원본경로} {원본경로}.backup
     ln -sf ~/Github/env-config/{tool-name}/{config-file} {원본경로}
     ```

4. **검증 명령어**
   - 검증 섹션에 동작 확인 명령어 추가

## 설정 업데이트 규칙

기존 설정 파일 업데이트 시:
1. 현재 사용 중인 설정 파일(`~/.config/...`)을 repo로 복사
2. 변경 내용 확인 후 커밋

## 커밋 메시지 규칙

```
Add {tool-name} configuration
Update {tool-name} configuration
Remove {tool-name} configuration
```
