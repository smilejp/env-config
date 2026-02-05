# Agent Setup Guide

Claude Code가 새 머신에서 개발 환경을 설정할 때 따라야 할 절차.

## 사전 조건

- macOS
- Homebrew 설치됨 (`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`)
- 이 repo가 `~/Github/env-config`에 clone됨

## 설치 순서

### 1. Homebrew 패키지 설치

```bash
# CLI 도구
brew install eza bat btop fd fzf zoxide starship delta duf procs fastfetch

# 개발 도구
brew install neovim lazygit gh mise

# 폰트
brew install --cask font-d2coding font-hack-nerd-font
```

### 2. Oh My Zsh 설치

```bash
# Oh My Zsh 설치 (기존 .zshrc 백업됨)
sh -c "$(curl -fsSL https://raw.github.com/ohmyzsh/ohmyzsh/master/tools/install.sh)" "" --unattended

# 커스텀 플러그인 설치
git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions
git clone https://github.com/zsh-users/zsh-syntax-highlighting ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting
git clone https://github.com/zsh-users/zsh-history-substring-search ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-history-substring-search
git clone https://github.com/MichaelAquilina/zsh-you-should-use ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/you-should-use
```

### 3. 심볼릭 링크 생성

```bash
# 기존 설정 백업
[ -f ~/.zshrc ] && mv ~/.zshrc ~/.zshrc.backup
[ -f ~/.zprofile ] && mv ~/.zprofile ~/.zprofile.backup
[ -f ~/.config/ghostty/config ] && mv ~/.config/ghostty/config ~/.config/ghostty/config.backup

# 설정 디렉토리 생성
mkdir -p ~/.config/ghostty

# 심볼릭 링크 생성
ln -sf ~/Github/env-config/zsh/zshrc ~/.zshrc
ln -sf ~/Github/env-config/zsh/zprofile ~/.zprofile
ln -sf ~/Github/env-config/ghostty/config ~/.config/ghostty/config
```

### 4. fzf 키바인딩 설치

```bash
$(brew --prefix)/opt/fzf/install --key-bindings --completion --no-update-rc
```

### 5. 쉘 재시작

```bash
exec zsh
```

## 검증

설치 완료 후 확인사항:

```bash
# Starship 프롬프트 동작 확인
starship --version

# fzf 키바인딩 확인 (Ctrl+R로 히스토리 검색)
# eza 동작 확인
ls

# bat 동작 확인
cat ~/.zshrc
```

## 문제 해결

### Homebrew PATH 문제
```bash
eval "$(/opt/homebrew/bin/brew shellenv)"
```

### Oh My Zsh 플러그인 로드 실패
플러그인 디렉토리 확인:
```bash
ls ~/.oh-my-zsh/custom/plugins/
```

### 폰트가 터미널에서 보이지 않음
Ghostty 재시작 또는 `ghostty +list-fonts`로 폰트 설치 확인
