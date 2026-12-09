# Software-2026
## 다른 PC(Surface 등) 연동

GitHub 저장소를 원본으로 두고, 각 PC와 Claude 클라우드 세션이 push/pull로 동기화합니다.

### Surface(Windows) 최초 설정 (PowerShell)

```powershell
winget install --id Git.Git -e
git config --global user.name "이름"
git config --global user.email "GitHub 이메일"
git config --global core.autocrlf false
cd $HOME\Documents
git clone https://github.com/mrgon2/Software-2026.git
cd Software-2026
```

### 매번 작업할 때

```powershell
git pull                      # 시작 전 항상 최신화
# ... 작업 ...
git add -A
git commit -m "작업 내용"
git push
```

줄바꿈은 `.gitattributes`에서 LF로 통일합니다(`.bat/.cmd/.ps1`만 CRLF).
