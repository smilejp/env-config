# env-config

개인 개발 환경 설정 파일 관리 저장소

## 구조

```
env-config/
├── ghostty/          # Ghostty 터미널 설정
│   └── config
└── README.md
```

## 설치 방법

### Ghostty

```bash
# 심볼릭 링크로 연결
ln -sf ~/Github/env-config/ghostty/config ~/.config/ghostty/config
```

## 새 머신에서 설정 복원

```bash
git clone https://github.com/smilejp/env-config.git ~/Github/env-config
# 각 설정별 심볼릭 링크 생성
```
