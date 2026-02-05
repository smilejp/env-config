# env-config

개인 개발 환경 설정 파일 관리 저장소

## 구조

```
env-config/
├── ghostty/          # Ghostty 터미널 설정
│   └── config
├── zsh/              # Zsh 쉘 설정
│   ├── zshrc         # 메인 설정 (Oh My Zsh, aliases, 함수)
│   └── zprofile      # 로그인 쉘 설정
└── README.md
```

## 설치 방법

### Ghostty

```bash
ln -sf ~/Github/env-config/ghostty/config ~/.config/ghostty/config
```

### Zsh

```bash
ln -sf ~/Github/env-config/zsh/zshrc ~/.zshrc
ln -sf ~/Github/env-config/zsh/zprofile ~/.zprofile
```

### 필수 의존성

```bash
# Homebrew 패키지
brew install eza bat btop fd fzf zoxide starship delta duf procs

# Oh My Zsh
sh -c "$(curl -fsSL https://raw.github.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"

# Oh My Zsh 플러그인
git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions
git clone https://github.com/zsh-users/zsh-syntax-highlighting ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting
git clone https://github.com/zsh-users/zsh-history-substring-search ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-history-substring-search
git clone https://github.com/MichaelAquilina/zsh-you-should-use ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/you-should-use
```

## 새 머신에서 설정 복원

```bash
git clone https://github.com/smilejp/env-config.git ~/Github/env-config
# 각 설정별 심볼릭 링크 생성
```
